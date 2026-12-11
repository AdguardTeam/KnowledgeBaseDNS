---
title: Syntaks for DNS-filtreringsregler
sidebar_position: 2
toc_min_heading_level: 2
toc_max_heading_level: 4
---

:::info

I denne artikel forklares, hvordan man skriver tilpassede filtreringsregler til brug i AdGuard-produkter

Hurtige links: [Download AdGuard Ad Blocker](https://agrd.io/download-kb-adblock), [Hent AdGuard Home](https://github.com/AdguardTeam/AdGuardHome#getting-started), [Prøv AdGuard DNS](https://agrd.io/download-dns)

:::

## Introduktion {#introduction}

AdGuard DNS-filtreringsregelsyntaks kan bruges til at gøre regler mere fleksible, så de kan blokere indhold iht. personlige præferencer. AdGuard DNS-filtreringsregelsyntaks kan bruges i forskellige AdGuard-produkter, såsom AdGuard Home, AdGuard DNS, AdGuard til Windows/Mac/Android.

Der er tre forskellige tilgange til at skrive værtsblokeringslister:

- [Adblock-stil syntaks][]: Den moderne tilgang til at skrive filtreringsregler baseret på brug af en delmænge af Adblock-stil regelsyntaksen. På denne måde er blokeringslister kompatible med browser-adblockere.

- [`/etc/hosts` syntaks](#etc-hosts-syntax): Den gamle, gennemprøvede tilgang, der bruger samme værtsfilsyntakser som operativsystemerne.

- [Syntaks kun til domæner](#domains-only-syntax): En simpel liste over domænenavne.

Såfrremt en sortliste oprettes, anbefales brug af [Adblock-stil syntaksen][]. Den har et par vigtige fordele ift. den gamle syntakstype:

- **Blokeringslistestørrelse.** Ved at bruge mønstertilpasning kan man have én enkelt regel i stedet for hundredvis af `/etc/hosts`-poster.

- **Kompatibilitet.** Blokeringslisten vil være kompatibel med browser-adblockere, og regler kan nemmere deles med en browser-filtreringsliste.

- **Udvidelsesmuligheder.** I det seneste årti har Adblock-syntakstypen udviklet sig meget, og vi ser ingen grund til ikke at udvide den yderligere og tilbyde flere funktioner til netværksniveau-blockere.

Vedligeholder man enten en sortliste af typen `/etc/hosts` eller flere filtreringslister (uanset type), tilbyder vi et værktøj til kompilering af sortlister. Vi har kaldt den [Hostlist-kompiler][] og bruger den selv til at oprette [AdGuard DNS-filtre][].

## Hvad filtreringsmotoren tjekker {#what-the-filtering-engine-checks}

Filtreringsmotoren tjekker både DNS-forespørgsler og DNS-svar. Den anvender regler på:

- forespørgselsdomænenavnet;
- målene for `CNAME`-poster i svaret;
- IP-adresserne i `A`- og `AAAA`-posterne i svaret.

En regel kan derfor blokere et svar, selv når forespørgselsnavnet ikke matcher reglen. F.eks. matcher reglen `||roblox.com.` CNAME-målet `clientsettingscdn.roblox.com.edgekey.net`. En forespørgsel på `clientsettingscdn.roblox.com` kan blive blokeret, selvom forespørgselsnavnet ikke matcher reglen.

Et mønster uden et slutanker (`^` eller et efterstillet `|`) kræver ikke, at værtsnavnet slutter ved mønsteret. Et efterstillet punktum forankrer ikke mønstret til slutningen af navnet. Et sådant mønster kan matche et længere navn, herunder et CNAME-mål. For at kræve, at værtsnavnet slutter ved mønsteret, tilføj `^`. F.eks. matcher `||roblox.com^` hhv. `roblox.com` og `sub.roblox.com`, men ikke `roblox.com.edgekey.net`.

## Basiseksempler {#basic-examples}

- `||example.org^`: Blokér domæneadgang for `example.org` inkl. underdomæner, f.eks. `www.example.org`.

- `||example.org^`: Afblokér domæneadgang til `example.org` inkl. underdomæner.

- `1.2.3.4 example.org`: (Bemærk, gammel `/etc/hosts`-syntakstype) i AdGuard Home, svar med `1.2.3.4` på forespørgsler for `example.org`-domænet, men **ikke** dets underdomæner. Blokér i Private AdGuard DNS adgangen til `example.org`. `www.example.org` forbliver tilladt.

  I AdGuard Home er brug af den uspecificerede IP-adresse (`0.0.0.0`) eller en lokal adresse (`127.0.0.1` o.lign.) for en vært essentielt det samme som at blokere denne vært.

  ```none
  # Returnerer IP-adressen 1.2.3.4 for example.org.
  1.2.3.4 example.org
  # Blokerer example.org ved at svare med 0.0.0.0.
  0.0.0.0 example.org
  ```

- `example.org`: En simpel domæneregel. Blokerer `example.org`-domænet, men **ikke** dets underdomæner. `www.example.org` forbliver tilladt.

- `! Her angives en kommentar` og `# Også en kommentar`: Kommentarer.

- `/REGEX/`: Blokér adgang til domæner matchende det angivne regulære udtryk.

## Adblock-syntakstype {#adblock-style-syntax}

Dette er en delmængde af den [traditionelle Adblock-syntakstype][] brugt af webbrowser-adblockere.

```none
     regel = ["@@"] mønster [ "$" modifikatorer ]
modifikatorer = [modifikator0, modifikator1[, ...[, modifikatorN]]]
```

- `mønster`: Værtsnavnsmasken. Alle værtsnavne matches mod denne maske. Mønsteret kan også indeholde specialtegn, som beskrevet nedenfor.

- `@@`: den markør, der bruges i undtagelsesreglerne. Ønskes filtrering for de matchende værtsnavne slået fra, start reglen med denne markør.

- `modifikatorer`: Parametre, som tydeliggør reglen. De kan begrænse reglens udstrækning eller endda helt ændre måden, den fungerer på.

### Specialtegn {#special-characters}

- `*`: jokertegnet. Det bruges til at repræsentere ethvert sæt af tegn. Dette kan også være en tom streng eller en streng af enhver længde.

- `||`: Matcher begyndelsen af et værtsnavn, inkl. ethvert underdomæne. F.eks. matcher `||example.org` `example.org` og `test.example.org`, men ikke `testexample.org`.

- `^`: separatortegnet. Ulig webbrowser-adblocking er der intet at adskille/opdele i et værtsnavn, så dette tegns eneste formål er at markere slutningen på værtsnavnet.

- `|`: En markør for begyndelsen eller slutningen på værtsnavnet. Værdien afhænger af tegnplaceringen i masken. F.eks. svarer reglen `ample.org|` til `example.org`, men ikke til `example.org.com`. `|example` modsvarer `example.org`, men ikke `test.example`.

### Regulære udtryk {#regular-expressions}

Ønskes endnu mere fleksibilitet ved regeludarbejdelse, kan [regulære udtryk][regexp] benyttes i stedet for standarden, den forenklede matchningssyntaks. Ønskes et regulært udtryk anvendt, skal mønsteret se således ud:

```none
mønster = "/" regexp "/"
```

**Eksempler:**

- `/example.*/` blokerer værter matchende `example.*`-regexp'et.

- `@@/example.*/$important` afblokerer værter matchende `example.*`-regexp'et. Bemærk, at denne regel også forudsætter `important`-modifikatoren.

### Kommentarer {#comments}

Enhver linje startende med et udråbs- eller et hash-tegn udgør en kommentar og ignoreres derfor af filtreringsmotoren. En kommentarer beskriver, hvad en regel gør, og den placeres normalt over reglen.

**Eksempel:**

```none
! Dette er en kommentar.
# Dette er også en kommentar.
```

### Regelmodifikatorer {#rule-modifiers}

Adfærden for en regel kan ændres ved at tilføje modifikatorer. Modifikatorer skal placeres i slutningen af reglen efter `$`-tegnet og adskilles med kommaer.

**Eksempler:**

- ```none ||example.org^$important
   ```

  `||example.org^` er det matchende mønster. `$` er afgrænsningstegnet, der signalerer, at resten af reglen er modifikatorer. "important" er modifikationen.

- Man ønsker måske at bruge flere modifikatorer i en regel. Adskil dem i så fald med kommaer:

  ```none
  ||example.org^$client=127.0.0.1,dnstype=A
  ```

  `||example.org^` er det matchende mønster. `$` er afgrænsningstegnet, der signalerer, at resten af reglen er modifikatorer. `client=127.0.0.1` er [`klient`][]-modifikatoren med dens værdi, `127.0.0.1`. `,` er afgrænseren mellem modifikatorer. Til sidst, er `dnstype=A` [`dnstype`][]-modifikatoren med sin værdi, `A`.

:::note

Indeholder en regel en modifikator, der ikke er angivet i dette dokument, skal hele regel **ignoreres**. På denne måde undgås falske positiver, når folk forsøger at bruge umodificerede webbrowser-adblockeres filterlister, såsom EasyList eller EasyPrivacy.

Denne regel gælder for filtreringsmotoren. Nogle compilere kan fjerne uunderstøttede modifikatorer, før motoren modtager listen. Fjernelse af en modifikator kan udvide en regels omfang, så gør kun dette, når det udvidede omfang er acceptabelt.

:::

#### `client` {#client-modifier}

:::note

Modifikatoren `client` kan kun anvendes i AdGuard Home og AdGuard DNS.

:::

Modifikatoren `client` muliggør at angive de klienter, for hvilke reglen anvendes. Der er to primære måder at identificere en klient på:

- Via deres IP-adresse eller CIDR-præfiks. Denne måde fungerer for alle slags klienter.

- Via deres navn. Denne måde fungerer kun for vedvarende klienter (i AdGuard Home) og enheder (i Private AdGuard DNS), som er blevet tilføjet manuelt.

  :::note

  AdGuard Home understøtter p.t. ikke ClientID'er, kun navne. Er der tilføjet en klient med navnet "Min Klient" og ClientID `min-klient`, så bogstavér modifikatoren `$client='Min Klient'` i modsætning til `$client=min-klient`.

  :::

Syntaksen er:

```none
$client=værdi1|værdi2|...
```

Klienter kan også undtages ved at tilføje tegnet `~` før værdien. I så tilfælde anvendes reglen ikke på denne klients DNS-forespørgsler.

```none
$client=~værdi1
```

Klientnavne indeholder normalt mellemrum eller andre specialtegn, hvorfor navnet bør sætte i anførselstegn. Både enkelte og dobbelte ASCII-anførselstegn understøttes. Brug omvendt skråstreg (`\`) til at escape anførselstegnene (`"` og `'`), kommaer (`,`) samt pipes (`|`).

:::note

Når en klient undtages, **skal** man placere `~` uden for anførselstegnene.

:::

**Eksempler:**

- `@@||*^$client=127.0.0.1`: Afblokér alt for localhost.

- `||example.org^$client='Frank\'s laptop'`: Blokér kun `example.org` for klienten med navnet `Frank's laptop`. Bemærk, at anførselstegnet (`'`) i navnet skal escapes.

- `||example.org^$client=~'Mary\'s\, John\'s\, and Boris\'s laptops'`: Blokér `example.org` for alle undtagen for klientnavnene `Mary's, John's og Boris's laptops`. Bemærk, at komma (`,`) også skal escapes.

- `||example.org^$client=~Mom|~Dad|Kids`: Blokér `example.org` for `Kids`, men ikke for `Mom` og `Dad`. Dette eksempel viser, hvordan der angives flere klienter i én regel.

- `||example.org^$client=192.168.0.0/24`: Blokér `example.org` for alle klienter med IP-adresser i området fra `192.168.0.0` til `192.168.0.255`.

#### `denyallow` {#denyallow-modifier}

Modifikatoren `denyallow` kan bruges til at undtage domæner fra blokeringsreglen. Benyt `|`-tegnet som separator, når flere domæner føjes til én regel.

Syntaksen er:

```none
$denyallow=domæne1|domæne2|...
```

Denne modifikator muliggør at undgå oprettelse af unødvendige undtagelsesregler, når vores blokeringsregel dækker for mange domæner. Man ønsker måske at blokere alt undtagen nogle få TLD-domæner. Så kan standardmetoden benyttes, dvs. regler såsom denne:

```none
! Blokér alt.
/.*/

! Afblokér et par TLD'er.
@@||com^
@@||net^
```

Problemet med denne tilgang er, at der på denne måde også afblokeres sporingsdomæner, som findes på disse TLD'er (f.eks. `google-analytics.com`). Sådan løses dette med `denyallow`:

```none
*$denyallow=com|net
```

**Eksempler:**

- `*$denyallow=com|net`: Blokér alt, undtagen `*.com` og `*.net`.

- `@@*$denyallow=com|net`: Afblokér alt, undtagen `*.com` og `*.net`.

- `||example.org^$denyallow=sub.eksempel.org`: Blokér `example.org` og `*. example.org`, men ikke `sub.example.org`.

#### `dnstype` {#dnstype-modifier}

Modifikatoren `dnstype` muliggør angivelse af DNS-forespørgslen eller -svartypen, for hvilken reglen udløses.

Syntaksen er:

```none
$dnstype=værdi1|værdi2|...
$dnstype=~værdi1|~værdi2|~...
```

Typenavnene er minuskel/majuskel ufølsomme, men valideres mod et sæt reelle DNS-ressourceposttyper (RR).

Kombinér ikke undtagelsesregler med inklusionsregler. Dette:

```none
$dnstype=~værdi1|~værdi2
```

modsvarer dette:

```none
$dnstype=værdi2
```

**Eksempler:**

- `||example.org^$dnstype=AAAA`: Blokér DNS-forespørgsler for IPv6-adresserne på `example.org`.

- `||example.org^$dnstype=~A|~CNAME`: Tillad kun `A` og `CNAME` DNS-forespørgsler for `example.org`, blokér resten.

:::note

Før version **v0.108.0,** anvendte AdGuard Home forespørgselstypen til at filtrere svarposterne, i modsætning til selve svarposttypen.  Det gav problemer, da det betød, at der ikke kunne skrives regler, som ville tillade visse `CNAME`-poster i svar i `A`- og `AAAA`-forespørgsler. I **v0.108.0** blev denne adfærd ændret, så den nu er:

:::

```none
||canon.eksempel.com^$dnstype=~CNAME
```

muliggør at undgå filtrering af det følgende svar:

```none
SVAR:
->  eksempel.com
    kanonisk navn = canon.eksempel.com.
    ttl = 60
->  canon.eksempel.com
    internetadresse = 1.2.3.4
    ttl = 60
```

#### `dnsrewrite` {#dnsrewrite-modifier}

Svarmodifikatoren `dnsrewrite` muliggør at erstatte indholdet af svaret på DNS-forespørgslen for de matchende værter. Bemærk, at denne modifikator i AdGuard Home fungerer i alle regler, men kun i tilpassede regler i Private AdGuard DNS.

:::note

Regler med svarmodifikatoren `dnsrewrite` har højere prioritet end øvrige regler i AdGuard Home og AdGuard DNS.

:::

Svar på alle forespørgsler for en vært matchende en `dnsrewrite`-regel erstattes. Svarsafsnittet i erstatningssvaret vil kun indeholde RR'er matchende forespørgslens forespørgselstype, og muligvis CNAME RR'er. Bemærk, at dette betyder, at svar på nogle forespørgsler kan blive tomme (`NODATA`), hvis værten matcher en `dnsrewrite`-regel.

Stenografisyntaksen er:

```none
$dnsrewrite=1.2.3.4
$dnsrewrite=abcd::1234
$dnsrewrite=eksempel.net
$dnsrewrite=REFUSED
```

Nøgleordene SKAL være majuskler (f.eks. `NOERROR`). Nøgleordsomskrivninger har forrang for de øvrige og vil resultere i et tomt svar med en passende svarkode.

Den fulde syntaksform er `RCODE;RRTYPE;VALUE`:

```none
$dnsrewrite=NOERROR;A;1.2.3.4
$dnsrewrite=NOERROR;AAAA;abcd::1234
$dnsrewrite=NOERROR;CNAME;eksempel.net
$dnsrewrite=REFUSED;;
```

Modifikatoren `$dnsrewrite` med `NOERROR`-svarkoden kan også have tomme `RRTYPE`- og `VALUE`-felter.

`CNAME` er speciel, idet AdGuard Home vil opløse værten og føje dens oplysninger til svaret. Dvs., hvis `example.net` har IP `1.2.3.4`, og brugeren har dette i sine filterregler:

```none
||eksempel.com^$dnsrewrite=eksempel.net
! Eller:
||eksempel.com^$dnsrewrite=FEJL;CNAME;eksempel.net
```

så vil svaret være noget i retning af:

```sh
nslookup eksempel.com my.adguard.local
```

```none
Server: my.adguard.local
Adresse: 127.0.0.1#53

Ikke-autoritativt svar:
eksempel.com kanonisk navn = eksempel.net.
Navn: eksempel.net
Adresse: 1.2.3.4
```

Dernæst `CNAME`-omskrivningen. Dernæst opsummeres alle øvrige posters værdier til ét svar, så dette:

```none
||eksempel.com^$dnsrewrite=NOERROR;A;1.2.3.4
||eksempel.dk^$dnsrewrite=NOERROR;A;1.2.3.5
```

vil resultere i et svar med to `A`-poster.

Aktuelt understøttede RR-typer med eksempler:

- `||4.3.2.1.in-addr.arpa^$dnsrewrite=NOERROR;PTR; example.net.` tilføjer en `PTR`-post for reverse DNS. Reverse DNS-forespørgsler for `1.2.3.4` til DNS-serveren vil resultere i `example.net`.

  :::note

  IP'en SKAL være i omvendt (reverse) rækkefølge. Se [RFC 1035][rfc1035].

  :::

- `||example.com^$dnsrewrite=NOERROR;A;1.2.3.4` tilføjer en `A`-post med værdien `1.2.3.4`.

- `||example.com^$dnsrewrite=NOERROR;AAAA;abcd::1234` tilføjer en `AAAA`-post med værdien `abcd::1234`.

- `||example.com^$dnsrewrite=NOERROR;CNAME;example.org` tilføjer en `CNAME`-post. Se forklaring ovenfor.

- `||example.com^$dnsrewrite=NOERROR;HTTPS;32 example.com alpn=h3` tilføjer en `HTTPS`-post. Kun et delmængde af parameterværdier understøttes: Værdier skal være `sammenhængende`, og hvor en `værdiliste` `forventes`, understøttes p.t. kun én værdi:

   ```none
   ipv4hint=127.0.0.1             // Supported.
   ipv4hint="127.0.0.1"           // Unsupported.
   ipv4hint=127.0.0.1,127.0.0.2   // Unsupported.
   ipv4hint="127.0.0.1,127.0.0.2" // Unsupported.
   ```

  This will be changed in the future.

- `||example.com^$dnsrewrite=NOERROR;MX;32 example.mail` adds an `MX` record with precedence value `32` and exchange value `example.mail`.

- `||example.com^$dnsrewrite=NOERROR;SVCB;32 example.com alpn=h3` adds a `SVCB` value. See the `HTTPS` example above.

- `||example.com^$dnsrewrite=NOERROR;TXT;hello_world` adds a `TXT` record with the value `hello_world`.

- `||_svctype._tcp.example.com^$dnsrewrite=NOERROR;SRV;10 60 8080 example.com` adds an `SRV` record with priority value `10`, weight value `60`, port`8080`, and target value `example.com`.

- `||example.com^$dnsrewrite=NXDOMAIN;;` responds with an `NXDOMAIN` code.

- `$dnstype=AAAA,denyallow=example.org,dnsrewrite=NOERROR;;` responds with an empty `NOERROR` answers for all `AAAA` requests except the ones for `example.org`.

Exception rules unblock one or all rules:

- `@@||example.com^$dnsrewrite` unblocks all DNS rewrite rules.

- `@@||example.com^$dnsrewrite=1.2.3.4` unblocks the DNS rewrite rule that adds an `A` record with the value `1.2.3.4`.

:::info

If you are maintaining a blocklist that is included in AdGuard DNS and AdGuard Home (i.e. included into [HostlistsRegistry][hostlistsregistry]), `$dnsrewrite` rules will be automatically filtered out. If these rules are required for your blocklist, please request permission by opening a new issue in the [HostlistsRegistry][hostlistsregistry] repo.

:::

#### `important` {#important-modifier}

The `important` modifier applied to a rule increases its priority over any other rule without the modifier. Even over basic exception rules.

**Eksempler:**

- In this example:

  ```none
  ||example.org^$important
  @@||example.org^
  ```

  `||example.org^$important` will block all requests to `*.example.org` despite the exception rule.

- In this example:

  ```none
  ||example.org^$important
  @@||example.org^$important
  ```

  the exception rule also has the `important` modifier, so it will work.

#### `badfilter` {#badfilter-modifier}

The rules with the `badfilter` modifier disable other basic rules to which they refer. It means that the text of the disabled rule should match the text of the `badfilter` rule (without the `badfilter` modifier).

**Eksempler:**

- `||example.com$badfilter` disables `||example.com`.

- `@@||example.org^$badfilter` disables `@@||example.org^`.

  :::note

  The `badfilter` modifier currently doesn’t work with `/etc/hosts`-style rules. `127.0.0.1 example.org$badfilter` will **not** disable the original `127.0.0.1 example.org` rule.

  :::

#### `ctag` {#ctag-modifier}

:::note

The `ctag` modifier can only be used in AdGuard Home.

:::

It allows to block domains only for specific types of DNS client tags. You can assign tags to clients in the AdGuard Home UI. In the future, we plan to assign tags automatically by analyzing the behavior of each client.

Syntaksen er:

```none
$ctag=værdi1|værdi2|...
```

If one of client’s tags matches the `ctag` values, this rule applies to the client. The syntax for exclusion is:

```none
$ctag=~value1|~value2|...
```

If one of client’s tags matches the exclusion `ctag` values, this rule doesn’t apply to the client.

**Eksempler:**

- `||example.org^$ctag=device_pc|device_phone`: block `example.org` for clients tagged as `device_pc` or `device_phone`.

- `||example.org^$ctag=~device_phone`: block `example.org` for all clients except those tagged as `device_phone`.

The list of allowed tags:

- By device type:

    - `device_audio`: audio devices.
    - `device_camera`: cameras.
    - `device_gameconsole`: game consoles.
    - `device_laptop`: laptops.
    - `device_nas`: NAS (Network-attached Storages).
    - `device_pc`: PCs.
    - `device_phone`: phones.
    - `device_printer`: printers.
    - `device_securityalarm`: Sikkerhedsalarmer.
    - `device_tablet`: Tablets.
    - `device_tv`: TV.
    - `device_other`: Øvrige enhedstyper.

- Efter styresystem:

    - `os_android`: Android.
    - `os_ios`: iOS.
    - `os_linux`: Linux.
    - `os_macos`: macOS.
    - `os_windows`: Windows.
    - `os_other`: Øvrige OS'er.

- Efter brugergruppe:

    - `user_admin`: Administratorer.
    - `user_regular`: Almindelige brugere.
    - `user_child`: Børn.

#### `respgeo` {#respgeo-modifier}

:::note

Modifikatoren `respgeo` kan kun bruges i AdGuard DNS.

:::

Modifikatoren `respgeo` muliggør anvendelse af regler baseret på landet eller ASN for den i DNS-svaret returnerede IP-adresse. Den tjekker **destinations**-IP-adressen — den IP-adresse, domænet opløses til. Den tjekker **ikke** IP-adressen, landet eller ASN for brugeren, enheden eller DNS-klienten.

##### Blokering efter svarland

The value of the modifier must be a two-letter country code in ISO 3166-1 alpha-2 format. You can also use `--` to match responses where the country could not be determined.

**Eksempler:**

- `||*^$respgeo=US`: block domains if the IP address in the DNS response is associated with the United States.
- `||*^$respgeo=FR|DE`: block domains if the IP address in the DNS response is associated with France or Germany.
- `||*^$respgeo=--`: block domains if the country of the IP address in the DNS response is unknown.
- `||*^$respgeo=~--`: block domains if the country of the IP address in the DNS response is known.
- `@@||whitehouse.gov^`: allow `whitehouse.gov`, even if it is blocked by a wildcard rule with the `respgeo` modifier.
- `@@||example.org^$respgeo=US`: allow `example.org` if the IP address in the DNS response is associated with the United States.
- `||whitehouse.gov^$respgeo=US`: blocks `whitehouse.gov` only if the IP address in the DNS response is associated with the United States.
- In this example:

  ```none
  ||whitehouse.gov^
  @@||whitehouse.gov^$respgeo=US
  ```

  `@@||whitehouse.gov^$respgeo=US` will **not** allow `whitehouse.gov`, because the first rule blocks the query by inspecting request data, while the second tries to allow it by inspecting the response.

You can use `~` to invert the condition:

- `||*^$respgeo=~DE`: block domains if the IP address in the DNS response is **not** associated with Germany.

**Limitations**

The `respgeo` modifier uses a single calculated IP address and country according to the current *Query log* logic. If a domain resolves to multiple IP addresses or countries, AdGuard DNS does not analyze all returned IP addresses.

Because many domains use CDNs, load balancing, or geographically distributed infrastructure, the detected country may change over time.

If the country cannot be determined, the GeoIP condition will not match. Use `respgeo=--` to match responses with an unknown country.

Rules with the `respgeo` modifier are displayed in the *Query log* as regular rules.

##### Blokering efter ASN

The `respgeo` modifier can also be used to apply rules based on the ASN of the IP address returned in the DNS response.

ASN stands for **Autonomous System Number**. It identifies an autonomous system — a network operated by an ISP, hosting provider, cloud provider, company, or other organization.

This modifier checks the **destination ASN** — the ASN associated with the IP address the domain resolves to. It does **not** check the ASN of the user, device, or DNS client.

The value of the modifier must be an ASN in the `AS<number>` format, for example `AS15169`.

**Eksempler:**

- `||*^$respgeo=AS15169`: block domains if the IP address in the DNS response belongs to ASN AS15169.
- `||*^$respgeo=AS15169|AS8075`: block domains if the IP address in the DNS response belongs to ASN AS15169 or AS8075.
- `||*^$respgeo=AS--`: block domains if the ASN of the IP address in the DNS response is unknown.
- `||*^$respgeo=~AS--`: block domains if the ASN of the IP address in the DNS response is known.
- `@@||google.com^$respgeo=AS15169`: allow `google.com` if the IP address in the DNS response belongs to ASN AS15169.
- `||google.com^$respgeo=AS15169`: block `google.com` only if the IP address in the DNS response belongs to ASN AS15169.
- In this example:

  ```none
  ||google.com^
  @@||google.com^$respgeo=AS15169
  ```

  `@@||google.com^$respgeo=AS15169` will **not** allow `google.com`, because the first rule blocks the query by inspecting request data, while the second tries to allow it by inspecting the response.

You can use `~` to invert the condition:

- `||*^$respgeo=~AS15169`: block domains if the IP address in the DNS response does **not** belong to ASN AS15169.

**Limitations**

The `respgeo` modifier uses a single calculated IP address and ASN according to the current *Query log* logic. If a domain resolves to multiple IP addresses or ASNs, AdGuard DNS does not analyze all returned ASNs.

Large CDN, cloud, or hosting ASNs may contain many unrelated websites. Blocking an ASN may therefore affect more domains than expected.

If the ASN cannot be determined, the ASN condition will not match. Use `respgeo=AS--` to match responses with an unknown ASN.

ASN does not always correspond to a specific company, product, or service. It only identifies the network associated with the resolved IP address.

Rules with the `respgeo` modifier are displayed in the *Query log* as regular rules.

## `/etc/hosts`-style syntax {#etc-hosts-syntax}

For each host a single line should be present with the following information:

```none
IP_adresse kanonisk_værtsnavn [aliases...]
```

Fields of the entries are separated by any number of space or tab characters. Text from the `#` character until the end of the line is a comment and is ignored.

Hostnames may contain only alphanumeric characters, hyphen-minus signs (`-`), and periods (`.`). They must begin with an alphabetic character and end with an alphanumeric character. Optional aliases provide for name changes, alternate spellings, shorter hostnames, or generic hostnames (for example, `localhost`).

**Eksempel:**

```none
# Dette er en kommentar
127.0.0.1 eksempel.org eksempel.info
127.0.0.1 eksempel.com
127.0.0.1 eksempel.net # dette er også en kommentar
```

In AdGuard Home, the IP addresses are used to respond to DNS queries for these domains. In Private AdGuard DNS, these addresses are simply blocked.

## Domains-only syntax {#domains-only-syntax}

A simple list of domain names, one name per line.

**Eksempel:**

```none
# Dette er en kommentar
eksempel.com
eksempel.org
eksempel.net # dette er også en kommentar
```

If a string is not a valid domain (e.g. `*.example.org`), AdGuard Home will consider it to be an [Adblock-style syntax][] rule.

## Hostlist compiler {#hostlist-compiler}

If you are maintaining a blocklist and use different sources in it, [Hostlist compiler][] may be useful to you. It is a simple tool that makes it easier to compile a hosts blocklist compatible with AdGuard Home, Private AdGuard DNS or any other AdGuard product with DNS filtering.

What it’s capable of:

1. Kompiler én enkelt blokeringsliste fra flere kilder.

2. Undtag de regler, man ikke behøver.

3. Oprense den resulterende liste: Fjerne dubletter og ugyldige regler, samt komprimere listen.

Unsupported modifiers are normally ignored by the filtering engine. The compiler can remove them with the opt-in `RemoveModifiers` transformation. This can widen a rule to the whole domain, so review the [transformation documentation][] before you enable it.

<!-- local links -->



<!-- external links -->

[hostlistsregistry]: https://github.com/AdguardTeam/HostlistsRegistry

[Adblock-stil syntaks]: #adblock-style-syntax

[Adblock-stil syntaksen]: #adblock-style-syntax

[Adblock-style syntax]: #adblock-style-syntax
[`klient`]: #client-modifier
[`dnstype`]: #dnstype-modifier

[AdGuard DNS-filtre]: https://github.com/AdguardTeam/AdGuardSDNSFilter
[Hostlist-kompiler]: https://github.com/AdguardTeam/HostlistCompiler
[Hostlist compiler]: https://github.com/AdguardTeam/HostlistCompiler
[regexp]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions
[rfc1035]: https://tools.ietf.org/html/rfc1035#section-3.5
[traditionelle Adblock-syntakstype]: https://adguard.com/kb/general/ad-filtering/create-own-filters/
[transformation documentation]: https://github.com/AdguardTeam/HostlistCompiler#remove-modifiers
