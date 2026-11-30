---
title: Syntaxe pravidel DNS filtrování
sidebar_position: 2
toc_min_heading_level: 2
toc_max_heading_level: 4
---

:::info

Zde vám ukážeme, jak psát vlastní pravidla DNS filtrování pro použití v produktech AdGuard

Rychlé odkazy: [Stáhnout Blokátor reklam AdGuard](https://agrd.io/download-kb-adblock), [Získat AdGuard Home](https://github.com/AdguardTeam/AdGuardHome#getting-started), [Vyzkoušet AdGuard DNS](https://agrd.io/download-dns)

:::

## Úvod {#introduction}

Syntaxi pravidel filtrování AdGuard DNS můžete použít k tomu, aby byla pravidla flexibilnější a mohla blokovat obsah podle vašich preferencí. Syntaxi pravidel filtrování AdGuard DNS lze použít v různých produktech AdGuard, například AdGuard Home, AdGuard DNS, AdGuard pro Windows/Mac/Android.

Existují tři různé přístupy k psaní hostitelských seznamů zakázaných:

- [Syntaxe ve stylu Adblock][]: moderní přístup k psaní pravidel filtrování založený na použití podmnožiny syntaxe pravidel ve stylu Adblock. Tímto způsobem jsou seznamy blokování kompatibilní s blokátory reklam v prohlížečích.

- [`/etc/hosts` syntaxe](#etc-hosts-syntax): starý a osvědčený přístup, který používá stejnou syntaxi, jakou používají operační systémy pro své funkce hostitelských souborů.

- [Syntaxe pouze pro domény](#domains-only-syntax): jednoduchý seznam doménových názvů.

Pokud vytváříte seznam zakázaných, doporučujeme použít [syntaxi ve stylu Adblock][]. Oproti staré syntaxi má několik důležitých výhod:

- **Velikost seznamu zakázaných.** Použití porovnávání vzorů umožňuje mít jediné pravidlo namísto stovek záznamů `/etc/hosts`.

- **Kompatibilita.** Váš seznam zakázaných bude kompatibilní s blokátory reklam v prohlížeči a bude snazší sdílet pravidla se seznamem filtrů prohlížeče.

- **Rozšiřitelnost.** Za posledních deset let se syntaxe ve stylu Adblock značně vyvinula a nevidíme důvod, proč bychom ji nemohli ještě více rozšířit a poskytnout další funkce pro blokátory napříč celou sítí.

Pokud udržujete seznam blokování ve stylu `/etc/hosts` nebo více seznamů filtrování (bez ohledu na typ), poskytujeme nástroj pro kompilaci seznamu zakázaných. Pojmenovali jsme ho [Hostlist kompilátor][] a sami ho používáme k vytváření [filtru AdGuard DNS][].

## Základní příklady {#basic-examples}

- `||example.org^`: blokuje přístup k doméně `example.org` a jejím subdoménám jako `www.example.org`.

- `@@||example.org^`: odblokuje přístup k doméně `example.org` a jejím subdoménám.

- `1.2.3.4 example.org`: (pozor, starý styl syntaxe `/etc/hosts`) v AdGuard Home, odezva s `1.2.3.4` do dotazu domény `example.org`, ale **ne** jejích subdomén. V soukromém AdGuard DNS blokuje přístup k `example.org`. Doména `www.example.org` zůstává povolena.

  V AdGuard Home je použití nespecifikované IP adresy (`0.0.0.0`) nebo místní adresy (`127.0.0.1` a pod.) pro hostitele v podstatě stejné jako zablokování tohoto hostitele.

  ```none
  # Vrátí IP adresu 1.2.3.4 pro example.org.
  1.2.3.4 example.org
  # Blokuje doménu example.org odpovědí 0.0.0.0.
  0.0.0.0 example.org
  ```

- `example.org`: jednoduché pravidlo domény. Blokuje doménu `example.org`, ale **ne** její subdomény. Doména `www.example.org` zůstává povolena.

- `! Zde je komentář` a `# Také komentář`: komentáře.

- `/REGEX/`: blokuje přístup doménám, které vyhovují regulárnímu výrazu.

## Syntaxe ve stylu Adblock {#adblock-style-syntax}

Toto je podmnožina [tradiční syntaxe ve stylu Adblock][], kterou používají blokátory reklam v prohlížečích.

```none
     rule = ["@@"] pattern [ "$" modifiers ]
modifiers = [modifier0, modifier1[, ...[, modifierN]]]
```

- `pattern`: maska názvu hostitele. Každý název hostitele se shoduje s touto maskou. Vzor může obsahovat také speciální znaky, které jsou popsány níže.

- `@@`: značka, která se používá v pravidlech pro výjimky. Pokud chcete vypnout filtrování odpovídajících názvů hostitele, začněte pravidlo touto značkou.

- `modifiers`: parametry, které toto pravidlo upřesňují. Mohou omezit oblast působnosti pravidla nebo dokonce zcela změnit jeho fungování.

### Speciální znaky {#special-characters}

- `*`: zástupný znak. Používá se k reprezentaci libovolné sady znaků. Může to být také prázdný řetězec nebo řetězec libovolné délky.

- `||`: odpovídá začátku názvu hostitele včetně subdomény. Např. `||example.org` odpovídá `example.org` a `test.example.org`, ale ne `testexample.org`.

- `^`: oddělovací znak. Na rozdíl od blokování reklam v prohlížeči není v názvu hostitele nic odděleno, takže jediný účel tohoto znaku je označit konec názvu hostitele.

- `|`: ukazatel na začátku nebo konci názvu hostitele. Hodnota závisí na umístění znaku v masce. Např. pravidlo `ample.org|` odpovídá `example.org`, ale ne `example.org.com`. `|example` odpovídá `example.org`, ale ne `test.example`.

### Regulární výrazy {#regular-expressions}

Pokud chcete ještě větší flexibilitu při vytváření pravidel, můžete použít [regulární výrazy][regexp] namísto výchozí zjednodušené syntaxe porovnávání. Pokud chcete použít regulární výraz, musí vzor vypadat takto:

```none
pattern = "/" regexp "/"
```

**Příklady:**

- `/example.*/` zablokuje hostitele odpovídající `example.*` regexp.

- `@@/example.*/$important` odblokuje hostitele odpivídající `example.*` regexp. Všimněte si, že toto pravidlo také zahrnuje modifikátor `important`.

### Komentáře {#comments}

Každý řádek, který začíná vykřičníkem nebo znakem hash, je komentář a filtrovací nástroj jej bude ignorovat. Komentáře se obvykle umísťují nad pravidla a slouží k popisu toho, co pravidlo dělá.

**Příklad:**

```none
! Toto je komentář.
# Toto je také komentář.
```

### Modifikátory pravidel {#rule-modifiers}

Chování pravidla můžete změnit přidáním modifikátorů. Modifikátory musí být umístěny na konci pravidla za znakem `$` a musí být odděleny čárkami.

**Příklady:**

- ```none ||example.org^$important
   ```

  `||example.org^` je odpovídající vzor. `$` je oddělovač, který signalizuje, že zbytek pravidla jsou modifikátory. `important` je modifikátor.

- V pravidle můžete použít více modifikátorů. V takovém případě je oddělte čárkami:

  ```none
  ||example.org^$client=127.0.0.1,dnstype=A
  ```

  `||example.org^` je odpovídající vzor. `$` je oddělovač, který signalizuje, že zbytek pravidla jsou modifikátory. `client=127.0.0.1` je modifikátor [`client`][] s jeho hodnotou, `127.0.0.1`. `,` je oddělovač mezi modifikátory. A na konec `dnstype=A` je [`dnstype`][] s jeho hodnotou `A`.

:::note

Pokud pravidlo obsahuje modifikátor, který není uveden v tomto dokumentu, musí být celé pravidlo **ignorováno**. Tímto způsobem se vyhneme falešně pozitivním výsledkům, když se lidé pokoušejí používat seznamy filtrů nemodifikovaných blokátorů reklam v prohlížečích, jako je EasyList nebo EasyPrivacy.

This rule applies to the filtering engine. Some compilers can remove unsupported modifiers before the engine receives the list. Removing a modifier can widen a rule’s scope, so do this only when the wider scope is acceptable.

:::

#### `client` {#client-modifier}

:::note

The `client` modifier can only be used in AdGuard Home and AdGuard DNS.

:::

The `client` modifier allows specifying clients this rule is applied to. There are two main ways to identify a client:

- Podle jejich IP adresy nebo prefixu CIDR. Tento způsob funguje pro všechny typy klientů.

- Podle jejich názvu. Tento způsob funguje pouze pro trvalé klienty (v AdGuard Home) a zařízení (v soukromý AdGuard DNS), které jste přidali ručně.

  :::note

  V AdGuard Home nejsou v současné době podporovány identifikátory klientů, ale pouze názvy. Pokud jste přidali klienta s názvem “My Client“ a identifikátor klienta `my-client`, zapište modifikátor jako `$client= 'My Client'` na rozdíl od `$client= my-client`.

  :::

The syntax is:

```none
$client=value1|value2|...
```

You can also exclude clients by adding a `~` character before the value. In this case, the rule is not be applied to this client’s DNS requests.

```none
$client=~value1
```

Client names usually contain spaces or other special characters, which is why you should enclose the name in quotes. Both single and double ASCII quotes are supported. Use the backslash (`\`) to escape quotes (`"` and `'`), commas (`,`), and pipes (`|`).

:::note

When excluding a client, you **must** place `~` outside the quotes.

:::

**Příklady:**

- `@@||*^$client=127.0.0.1`: odblokuje vše pro místního hostitele.

- `||example.org^$client='Frank\'s laptop'`: zablokuje doménu `example.org` pouze pro klienta s názvem `Frank's laptop`. Všimněte si, že uvozovka (`'`) v názvu musí být vynechána ze závorek.

- `||example.org^$client=~'Mary\'s\, John\'s\, and Boris\'s laptops'`: zablokuje doménu `example.org` pro všechny kromě klienta s názvem `Mary's, John's, and Boris's laptops`. Všimněte si, že čárka (`,`) v názvu musí být též vynechána ze závorek.

- `||example.org^$client=~Mom|~Dad|Kids`: zablokuje doménu `example.org` pro `Kids`, ale ne pro `Mom` and `Dad`. Tento příklad ukazuje, jak zadat více klientů v jednom pravidle.

- `||example.org^$client=192.168.0.0/24`: zablokuje doménu `example.org` pro všechny klienty s IP adresami v rozsahu od `192.168.0.0` do `192.168.0.255`.

#### `denyallow` {#denyallow-modifier}

You can use the `denyallow` modifier to exclude domains from the blocking rule. To add multiple domains to one rule, use the `|` character as a separator.

The syntax is:

```none
$denyallow=domain1|domain2|...
```

This modifier allows avoiding creating unnecessary exception rules when our blocking rule covers too many domains. You may want to block everything except for a couple of TLD domains. You could use the standard approach, i.e. rules like this:

```none
! Block everything.
/.*/

! Unblock a couple of TLDs.
@@||com^
@@||net^
```

The problem with this approach is that this way you will also unblock tracking domains that are located on those TLDs (i.e. `google-analytics.com`). Here’s how to solve this with `denyallow`:

```none
*$denyallow=com|net
```

**Příklady:**

- `*$denyallow=com|net`: zablokovat vše kromě `*.com` a `*.net`.

- `@@*$denyallow=com|net`: odblokovat vše kromě `*.com` a `*.net`.

- `||example.org^$denyallow=sub.example.org`: zablokuje `example.org` a `*.example.org`, ale ne `sub.example.org`.

#### `dnstype` {#dnstype-modifier}

The `dnstype` modifier allows specifying DNS request or response type on which this rule will be triggered.

The syntax is:

```none
$dnstype=value1|value2|...
$dnstype=~value1|~value2|~...
```

The names of the types are case-insensitive, but are validated against a set of actual DNS resource record (RR) types.

Do not combine exclusion rules with inclusion ones. This:

```none
$dnstype=~value1|value2
```

is equivalent to this:

```none
$dnstype=value2
```

**Příklady:**

- `||example.org^$dnstype=AAAA`: blokuje DNS dotazy pro adresy IPv6 domény `example.org`.

- `||example.org^$dnstype=~A|~CNAME`: povoluje pouze `A` a `CNAME` DNS dotazů pro `example.org` zablokuje zbytek.

:::note

Before version **v0.108.0,** AdGuard Home would use the type of the request to filter the response records, as opposed to the type of the response record itself.  That caused issues, since that meant that you could not write rules that would allow certain `CNAME` records in responses in `A` and `AAAA` requests. In **v0.108.0** that behaviour was changed, so now this:

:::

```none
||canon.example.com^$dnstype=~CNAME
```

allows you to avoid filtering of the following response:

```none
ANSWERS:
->  example.com
    canonical name = canon.example.com.
    ttl = 60
->  canon.example.com
    internet address = 1.2.3.4
    ttl = 60
```

#### `dnsrewrite` {#dnsrewrite-modifier}

The `dnsrewrite` response modifier allows replacing the content of the response to the DNS request for the matching hosts. Note that this modifier in AdGuard Home works in all rules, but in Private AdGuard DNS — only in custom ones.

:::note

Rules with the `dnsrewrite` response modifier have higher priority than other rules in AdGuard Home and AdGuard DNS.

:::

Responses to all requests for a host matching a `dnsrewrite` rule will be replaced. The answer section of the replacement response will only contain RRs that match the request’s query type and, possibly, CNAME RRs. Note that this means that responses to some requests may become empty (`NODATA`) if the host matches a `dnsrewrite` rule.

The shorthand syntax is:

```none
$dnsrewrite=1.2.3.4
$dnsrewrite=abcd::1234
$dnsrewrite=example.net
$dnsrewrite=REFUSED
```

The keywords MUST be in all caps (e.g. `NOERROR`). Keyword rewrites take precedence over the other and will result in an empty response with an appropriate response code.

The full syntax is of the form `RCODE;RRTYPE;VALUE`:

```none
$dnsrewrite=NOERROR;A;1.2.3.4
$dnsrewrite=NOERROR;AAAA;abcd::1234
$dnsrewrite=NOERROR;CNAME;example.net
$dnsrewrite=REFUSED;;
```

The `$dnsrewrite` modifier with the `NOERROR` response code may also has empty `RRTYPE` and `VALUE` fields.

The `CNAME` one is special because AdGuard Home will resolve the host and add its info to the response. That is, if `example.net` has IP `1.2.3.4`, and the user has this in their filter rules:

```none
||example.com^$dnsrewrite=example.net
! Nebo:
||example.com^$dnsrewrite=NOERROR;CNAME;example.net
```

then the response will be something like:

```sh
nslookup example.com my.adguard.local
```

```none
Server: my.adguard.local
Adresa: 127.0.0.1#53

Neautorizovaná odpověď:
example.com canonical name = example.net.
Název: example.net
Adresa: 1.2.3.4
```

Next, the `CNAME` rewrite. After that, all other records’ values are summed as one response, so this:

```none
||example.com^$dnsrewrite=NOERROR;A;1.2.3.4
||example.com^$dnsrewrite=NOERROR;A;1.2.3.5
```

will result in a response with two `A` records.

Currently supported RR types with examples:

- `||4.3.2.1.in-addr.arpa^$dnsrewrite=NOERROR;PTR;example.net.` přidá `PTR` záznam pro reverzní DNS. Výsledkem reverzních DNS požadavků na `1.2.3.4` na server DNS bude `example.net`.

  :::note

  IP adresa MUSÍ být v obráceném pořadí. Viz [RFC 1035][rfc1035].

  :::

- `||example.com^$dnsrewrite=NOERROR;A;1.2.3.4` přidá odezvu `A` s hodnotou `1.2.3.4`.

- `||example.com^$dnsrewrite=NOERROR;AAAA;abcd::1234` přidá záznam `AAAA` s hodnotou `abcd::1234`.

- `||example.com^$dnsrewrite=NOERROR;CNAME;example.org` přidá záznam `CNAME`. Viz vysvětlení výše.

- `||example.com^$dnsrewrite=NOERROR;HTTPS;32 example.com alpn=h3` přidá záznam `HTTPS`. Podporována je pouze podmnožina hodnot parametrů: hodnoty musí na sebe `navazovat` a tam, kde se `očekává` `seznam hodnot`, je v současné době podporována pouze jedna hodnota:

   ```none
   ipv4hint=127.0.0.1             // podporováno.
   ipv4hint="127.0.0.1"           // nepodporováno.
   ipv4hint=127.0.0.1,127.0.0.2   // nepodporováno.
   ipv4hint="127.0.0.1,127.0.0.2" // nepodporováno.
   ```

  To bude v budoucnu změněno.

- `||example.com^$dnsrewrite=NOERROR;MX;32 example.mail` přidá záznam `MX` s přednostní hodnotou `32` a změní hodnotu `example.mail`.

- `||example.com^$dnsrewrite=NOERROR;SVCB;32 example.com alpn=h3` přidá hodnotu `SVCB`. Viz výše uvedený příklad `HTTPS`.

- `||example.com^$dnsrewrite=NOERROR;TXT;hello_world` přidá záznam `TXT` s hodnotou `hello_world`.

- `||_svctype._tcp.example.com^$dnsrewrite=NOERROR;SRV;10 60 8080 example.com` přidá záznam `SRV` s přednostní hodnotou `10`, hodnota `60`, port `8080`, a cíl hodnoty `example.com`.

- `||example.com^$dnsrewrite=NXDOMAIN;;` odpoví s kódem `NXDOMAIN`.

- `$dnstype=AAAA,denyallow=example.org,dnsrewrite=NOERROR;;` odpoví s prázdnou odezvou `NOERROR` pro všechny požadavky `AAAA` mimo jeden pro `example.org`.

Exception rules unblock one or all rules:

- `@@||example.com^$dnsrewrite` odblokuje všechna pravidla pro přepis DNS.

- `@@||example.com^$dnsrewrite=1.2.3.4` odblokuje pravidlo pro přepis DNS, které přidá záznam `A` s hodnotou `1.2.3.4`.

:::info

If you are maintaining a blocklist that is included in AdGuard DNS and AdGuard Home (i.e. included into [HostlistsRegistry][hostlistsregistry]), `$dnsrewrite` rules will be automatically filtered out. If these rules are required for your blocklist, please request permission by opening a new issue in the [HostlistsRegistry][hostlistsregistry] repo.

:::

#### `important` {#important-modifier}

The `important` modifier applied to a rule increases its priority over any other rule without the modifier. Even over basic exception rules.

**Příklady:**

- V tomto příkladu:

  ```none
  ||example.org^$important
  @@||example.org^
  ```

  `||example.org^$important` zablokuje všechny požadavky na doménu `*.example.org` navzdory pravidlu výjimky.

- V tomto příkladu:

  ```none
  ||example.org^$important
  @@||example.org^$important
  ```

  pravidlo výjimky má také modifikátor `important`, takže bude fungovat.

#### `badfilter` {#badfilter-modifier}

The rules with the `badfilter` modifier disable other basic rules to which they refer. It means that the text of the disabled rule should match the text of the `badfilter` rule (without the `badfilter` modifier).

**Příklady:**

- `||example.com$badfilter` zakáže `||example.com`.

- `@@||example.org^$badfilter` zakáže `@@||example.org^`.

  :::note

  Modifikátor `badfilter` v současné době nefunguje s pravidly ve stylu `/etc/hosts`. `127.0.0.1 example.org$badfilter` nezakáže **** původní pravidlo `127.0.0.1 example.org`.

  :::

#### `ctag` {#ctag-modifier}

:::note

The `ctag` modifier can only be used in AdGuard Home.

:::

It allows to block domains only for specific types of DNS client tags. You can assign tags to clients in the AdGuard Home UI. In the future, we plan to assign tags automatically by analyzing the behavior of each client.

The syntax is:

```none
$ctag=value1|value2|...
```

If one of client’s tags matches the `ctag` values, this rule applies to the client. The syntax for exclusion is:

```none
$ctag=~value1|~value2|...
```

If one of client’s tags matches the exclusion `ctag` values, this rule doesn’t apply to the client.

**Příklady:**

- `||example.org^$ctag=device_pc|device_phone`: zablokuje `example.org` pro klienty označené jako `device_pc` nebo `device_phone`.

- `||example.org^$ctag=~device_phone`: zablokuje `example.org` pro všechny klienty kromě těch, kteří jsou označeni jako `device_phone`.

The list of allowed tags:

- Podle typu zařízení:

    - `device_audio`: audio zařízení.
    - `device_camera`: fotoaparáty.
    - `device_gameconsole`: herní konzole.
    - `device_laptop`: notebooky.
    - `device_nas`: NAS servery (Síťová úložiště).
    - `device_pc`: stolní počítače.
    - `device_phone`: telefony.
    - `device_printer`: tiskárny.
    - `device_securityalarm`: bezpečnostní alarmy.
    - `device_tablet`: tablety.
    - `device_tv`: televizory.
    - `device_other`: ostatní zařízení.

- Podle operačního systému:

    - `os_android`: Android.
    - `os_ios`: iOS.
    - `os_linux`: Linux.
    - `os_macos`: macOS.
    - `os_windows`: Windows.
    - `os_other`: ostatní operační systémy.

- Podle skupiny uživatelů:

    - `user_admin`: administrátoři.
    - `user_regular`: běžní uživatelé.
    - `user_child`: děti.

#### `respgeo` {#respgeo-modifier}

:::note

The `respgeo` modifier can only be used in AdGuard DNS.

:::

The `respgeo` modifier allows you to apply rules based on the country or ASN of the IP address returned in the DNS response. It checks the **destination** IP address — the IP address the domain resolves to. It does **not** check the IP address, country, or ASN of the user, device, or DNS client.

##### Blocking by response country

The value of the modifier must be a two-letter country code in ISO 3166-1 alpha-2 format. You can also use `--` to match responses where the country could not be determined.

**Příklady:**

- `||*^$respgeo=US`: block domains if the IP address in the DNS response is associated with the United States.
- `||*^$respgeo=FR|DE`: block domains if the IP address in the DNS response is associated with France or Germany.
- `||*^$respgeo=--`: block domains if the country of the IP address in the DNS response is unknown.
- `||*^$respgeo=~--`: block domains if the country of the IP address in the DNS response is known.
- `@@||whitehouse.gov^`: allow `whitehouse.gov`, even if it is blocked by a wildcard rule with the `respgeo` modifier.
- `@@||example.org^$respgeo=US`: allow `example.org` if the IP address in the DNS response is associated with the United States.
- `||whitehouse.gov^$respgeo=US`: blocks `whitehouse.gov` only if the IP address in the DNS response is associated with the United States.
- V tomto příkladu:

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

##### Blocking by ASN

The `respgeo` modifier can also be used to apply rules based on the ASN of the IP address returned in the DNS response.

ASN stands for **Autonomous System Number**. It identifies an autonomous system — a network operated by an ISP, hosting provider, cloud provider, company, or other organization.

This modifier checks the **destination ASN** — the ASN associated with the IP address the domain resolves to. It does **not** check the ASN of the user, device, or DNS client.

The value of the modifier must be an ASN in the `AS<number>` format, for example `AS15169`.

**Příklady:**

- `||*^$respgeo=AS15169`: block domains if the IP address in the DNS response belongs to ASN AS15169.
- `||*^$respgeo=AS15169|AS8075`: block domains if the IP address in the DNS response belongs to ASN AS15169 or AS8075.
- `||*^$respgeo=AS--`: block domains if the ASN of the IP address in the DNS response is unknown.
- `||*^$respgeo=~AS--`: block domains if the ASN of the IP address in the DNS response is known.
- `@@||google.com^$respgeo=AS15169`: allow `google.com` if the IP address in the DNS response belongs to ASN AS15169.
- `||google.com^$respgeo=AS15169`: block `google.com` only if the IP address in the DNS response belongs to ASN AS15169.
- V tomto příkladu:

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

## Syntaxe stylu `/etc/hosts` {#etc-hosts-syntax}

For each host a single line should be present with the following information:

```none
IP_address canonical_hostname [aliases...]
```

Fields of the entries are separated by any number of space or tab characters. Text from the `#` character until the end of the line is a comment and is ignored.

Hostnames may contain only alphanumeric characters, hyphen-minus signs (`-`), and periods (`.`). They must begin with an alphabetic character and end with an alphanumeric character. Optional aliases provide for name changes, alternate spellings, shorter hostnames, or generic hostnames (for example, `localhost`).

**Příklad:**

```none
# Toto je komentář
127.0.0.1 example.org example.info
127.0.0.1 example.com
127.0.0.1 example.net # toto je taky komentář
```

In AdGuard Home, the IP addresses are used to respond to DNS queries for these domains. In Private AdGuard DNS, these addresses are simply blocked.

## Syntaxe pouze pro domény {#domains-only-syntax}

A simple list of domain names, one name per line.

**Příklad:**

```none
# Toto je komentář
example.com
example.org
example.net # toto je také komentář
```

If a string is not a valid domain (e.g. `*.example.org`), AdGuard Home will consider it to be an [Adblock-style syntax][] rule.

## Překladač hostitelských seznamů {#hostlist-compiler}

If you are maintaining a blocklist and use different sources in it, [Hostlist compiler][] may be useful to you. It is a simple tool that makes it easier to compile a hosts blocklist compatible with AdGuard Home, Private AdGuard DNS or any other AdGuard product with DNS filtering.

What it’s capable of:

1. Sestavit jeden seznam blokování z více zdrojů.

2. Vyloučit pravidla, která nepotřebujete.

3. Vyčistit výsledný seznamu: deduplikace, odstranění neplatných pravidel a komprese seznamu.

Unsupported modifiers are normally ignored by the filtering engine. The compiler can remove them with the opt-in `RemoveModifiers` transformation. This can widen a rule to the whole domain, so review the [transformation documentation][] before you enable it.

<!-- local links -->



<!-- external links -->

[hostlistsregistry]: https://github.com/AdguardTeam/HostlistsRegistry

[Syntaxe ve stylu Adblock]: #adblock-style-syntax

[syntaxi ve stylu Adblock]: #adblock-style-syntax

[Adblock-style syntax]: #adblock-style-syntax
[`client`]: #client-modifier
[`dnstype`]: #dnstype-modifier

[filtru AdGuard DNS]: https://github.com/AdguardTeam/AdGuardSDNSFilter
[Hostlist kompilátor]: https://github.com/AdguardTeam/HostlistCompiler
[Hostlist compiler]: https://github.com/AdguardTeam/HostlistCompiler
[regexp]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions
[rfc1035]: https://tools.ietf.org/html/rfc1035#section-3.5
[tradiční syntaxe ve stylu Adblock]: https://adguard.com/kb/general/ad-filtering/create-own-filters/
[transformation documentation]: https://github.com/AdguardTeam/HostlistCompiler#remove-modifiers
