---
title: Sintassi delle regole di filtraggio DNS
sidebar_position: 2
toc_min_heading_level: 2
toc_max_heading_level: 4
---

:::info

Qui ti mostriamo come scrivere regole di filtro DNS personalizzate da utilizzare nei prodotti AdGuard

Collegamenti rapidi: [Scarica AdGuard Ad Blocker](https://agrd.io/download-kb-adblock), [Ottieni AdGuard Home](https://github.com/AdguardTeam/AdGuardHome#getting-started), [Prova AdGuard DNS](https://agrd.io/download-dns)

:::

## Introduzione {#introduction}

Puoi utilizzare la sintassi delle regole di filtraggio DNS di AdGuard per rendere più flessibili le regole, così che possano bloccare i contenuti a seconda delle tue preferenze. La sintassi delle regole di filtraggio DNS di AdGuard è utilizzabile in diversi prodotti di AdGuard come AdGuard Home, AdGuard DNS, AdGuard per Windows/Mac/Android.

Esistono tre approcci differenti alla scrittura delle liste di blocco degli host:

- [Sintassi in stile Adblock][]: l'approccio moderno alla scrittura di regole di filtraggio, basata sull'utilizzo di un sottoinsieme della sintassi delle regole, in stile Adblock. In questo modo le liste di blocco sono compatibili con i blocca-inserzioni del browser.

- [`/etc/hosts` sintassi](#etc-hosts-syntax): il vecchio approccio collaudato che utilizza la stessa sintassi che i sistemi operativi utilizzano per i file host.

- [Sintassi solo per i domini](#domains-only-syntax): un semplice elenco di nomi di dominio.

Se stai creando un elenco di blocco, consigliamo di utilizzare la [sintassi in stile adblock][]. Ha un paio di vantaggi importanti sulla sintassi in vecchio stile:

- **Dimensioni delle liste di blocco.** L'uso del pattern matching permette di avere una singola regola invece di centinaia di voci `/etc/hosts`.

- **Compatibilità.** La tua lista di blocco sarà compatibile con i blocchi pubblicitari del browser e sarà più facile condividere le regole con un elenco di filtri del browser.

- **Estensibilità.** Nell'ultimo decennio, la sintassi in stile Adblock si è notevolmente evoluta e non vediamo perché non sia possibile estenderla ulteriormente e offrire ulteriori funzionalità per i blocchi a livello della rete.

Se stai mantenendo una lista di blocco in stile `/etc/hosts` o più elenchi di filtraggio (indipendentemente dal tipo), forniamo uno strumento per la compilazione delle liste di blocco. Lo abbiamo denominato [Compilatore di elenchi di host][], e lo utilizziamo noi stessi per creare il [filtro di AdGuard DNS][].

## Esempi essenziali {#basic-examples}

- `||example.org^`: bloccare l'accesso al dominio `example.org` e a tutti i suoi sottodomini, come `www.example.org`.

- `@@||example.org^`: sbloccare l'accesso al dominio `example.org` e a tutti i suoi sottodomini.

- `1.2.3.4 example.org`: (attenzione, vecchia sintassi in stile `/etc/hosts`) in AdGuard Home, risponde con `1.2.3.4` alle richieste per il dominio `example.org`, ma **non** per i relativi sottodomini. In AdGuard DNS Privato, blocca l'accesso a `example.org`. `www.example.org` rimane consentito.

  In AdGuard Home, utilizzare l'indirizzo IP (`0.0.0.0`) non specificato o un indirizzo locale (`127.0.0.1` e simili) per un host è fondamentalmente uguale a bloccare quell'host.

  ```none
  # Restituisce l'indirizzo IP 1.2.3.4 per esempio.org.
  1.2.3.4 esempio.org
  # Blocca esempio.org rispondendo con 0.0.0.0.
  0.0.0.0 esempio.org
  ```

- `esempio.org`: una semplice regola di dominio. Blocca il dominio `esempio.org` ma **non** i suoi sottodomini. `www.esempio.org` rimane consentito.

- `! Ecco un commento` e `# Anche un commento`: commenti.

- `/REGEX/`: bloccare l'accesso ai domini in compatibilità con l'espressione regolare specificata.

## Sintassi in stile Adblock {#adblock-style-syntax}

Si tratta di un sottoinsieme della [sintassi tradizionale in stile Adblock][], usata dai blocca-inserzioni per browser.

```none
     regola = ["@@"] pattern [ "$" modificatori ]
modificatori = [modificatore0, modificatore1[, ...[, modificatoreN]]]
```

- `pattern`: la maschera del nome host. Ogni nome host è abbinato a questa maschera. Il pattern può anche contenere caratteri speciali, i quali sono descritti di seguito.

- `@@`: il marcatore che è utilizzato nelle regole d'eccezione. Inizia la regola con questo marcatore se vuoi disattivare il filtraggio per i nomi host corrispondenti.

- `modificatori`: parametri che chiariscono la regola. Possono limitare la portata della regola o addirittura cambiarne completamente il funzionamento.

### Caratteri speciali {#special-characters}

- `*`: il carattere universale. Viene utilizzato per rappresentare qualsiasi insieme di caratteri. Può anche essere una stringa vuota o una stringa di qualsiasi lunghezza.

- `||`: corrisponde all'inizio di un nome host, compresi eventuali sottodomini. Ad esempio, `||esempio.org` corrisponde a `esempio.org` e `test.esempio.org` ma non `testesempio.org`.

- `^`: il carattere separatore. A differenza del bloccaggio delle inserzioni del browser, non c'è nulla da separare in un nome host, quindi l'unico scopo di questo carattere è contrassegnare la fine del nome host.

- `|`: un puntatore dell'inizio o della fine del nome host. Il valore dipende dalla posizione del carattere nella maschera. Ad esempio, la regola `ample.org|` corrisponde a `esempio.org` ma non a `esempio.org.com`. `|esempio` corrisponde a `esempio.org` ma non a `test.esempio`.

### Espressioni regolari {#regular-expressions}

Se desideri disporre di una flessibilità persino maggiore per creare regole, puoi utilizzare le [espressioni regolari][regexp], invece della sintassi semplificata corrispondente. Se desideri usare un'espressione regolare, il modello deve somigliare al seguente:

```none
pattern = "/" regexp "/"
```

**Esempi:**

- `/example.*/` bloccherà gli host corrispondenti alla regexp `example.*`.

- `@@/example.*/$important` sbloccherà gli host corrrispondenti alla regexp `example.*`. Nota che questa regola implica anche il modificatore `important`.

### Commenti {#comments}

Qualsiasi riga inizi per un punto esclamativo o un simbolo del cancelletto, è un commento e sarà ignorato dal motore di filtraggio. I commenti sono solitamente posti sulle righe e utilizzati per descrivere cosa fa una regola.

**Esempio:**

```none
! Questo è un commento.
# Anche questo è un commento.
```

### Modificatori di regole {#rule-modifiers}

Puoi modificare il comportamento di una regola aggiungendo i modificatori. I modificatori devono essere posti al termine della regola dopo il carattere `$` e separati da virgole.

**Esempi:**

- ```none ||esempio.org^$important
   ```

  `||esempio.org^` è il modello corrispondente. `$` è il delimitatore, che segnala che il resto della regola sono i modificatori. `important` è il modificatore.

- Potresti voler utilizzare più modificatori in una regola. In tal caso, separali con delle virgole:

  ```none
  ||example.org^$client=127.0.0.1,dnstype=A
  ```

  `||esempio.org^` è il modello corrispondente. `<0>$` è il delimitatore, che segnala che il resto della regola sono i modificatori. `client=127.0.0.1` è il modificatore del [`client`][] con il proprio valore, `127.0.0.1`. `,` è il delimitatore tra i modificatori. E, infine, `dnstype=A` è il modificatore [`dnstype`][] avente il proprio valore: `A`.

:::note

Se una regola contiene un modificatore non elencato in questo documento, l'intera regola **dev'essere ignorata**. Così, evitiamo i falsi positivi quando le persone provano a usare liste filtri dei blocca-inserzioni del browser non modificate, come EasyList o EasyPrivacy.

This rule applies to the filtering engine. Some compilers can remove unsupported modifiers before the engine receives the list. Removing a modifier can widen a rule’s scope, so do this only when the wider scope is acceptable.

:::

#### `client` {#client-modifier}

:::note

The `client` modifier can only be used in AdGuard Home and AdGuard DNS.

:::

The `client` modifier allows specifying clients this rule is applied to. There are two main ways to identify a client:

- Secondo il suo indirizzo IP o secondo il prefisso CIDR. Questo metodo funziona per tutti i tipi di client.

- Secondo il loro nome. Questo metodo funziona soltanto per i client persistenti (in AdGuard Home) e dispositivi (nel DNS Privato di AdGuard), che hai aggiunto manualmente.

  :::note

  In AdGuard Home, i ClientID non sono attualmente supportati, solo i nomi lo sono. Se hai aggiunto un client con il nome "Il mio client" e ClientID `my-client`, scrivi il tuo modificatore come `$client='My Client'` invece di `$client=my-client`.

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

**Esempi:**

- `@@||*^$client=127.0.0.1`: sblocca tutto per localhost.

- `||example.org^$client='Frank\'s laptop'`: blocca `example.org`, soltanto per il client denominato `Frank's laptop`. Nota che la virgoletta (`'`) nel nome dev'essere evasa.

- `||example.org^$client=~'Mary\'s\, John\'s\, and Boris\'s laptops'`: blocca `example.org` per tutti, tranne che per il client denominato `Mary's, John's, and Boris's laptops`. Nota che anche la virgola (`,`) dev'essere evasa.

- `||example.org^$client=~Mom|~Dad|Kids`: blocca `example.org` per `Kids`, ma non per `Mom` e `Dad`. Questo esempio dimostra come specificare più client in una regola.

- `||example.org^$client=192.168.0.0/24`: blocca `example.org` per tutti i client con gli indirizzi IP da `192.168.0.0` a `192.168.0.255`.

#### `denyallow` {#denyallow-modifier}

You can use the `denyallow` modifier to exclude domains from the blocking rule. To add multiple domains to one rule, use the `|` character as a separator.

The syntax is:

```none
$denyallow=domain1|domain2|...
```

This modifier allows avoiding creating unnecessary exception rules when our blocking rule covers too many domains. You may want to block everything except for a couple of TLD domains. You could use the standard approach, i.e. rules like this:

```none
! Blocca tutto.
/.*/

! Sblocca un paio di TLD.
@@||com^
@@||net^
```

The problem with this approach is that this way you will also unblock tracking domains that are located on those TLDs (i.e. `google-analytics.com`). Here’s how to solve this with `denyallow`:

```none
*$denyallow=com|net
```

**Esempi:**

- `*$denyallow=com|net`: blocca tutto tranne `*.com` e `*.net`.

- `@@*$denyallow=com|net`: sblocca tutto tranne `*.com` e `*.net`.

- `||example.org^$denyallow=sub.example.org`: blocca `example.org` e `*.example.org`, ma non bloccare `sub.example.org`.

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

**Esempi:**

- `||example.org^$dnstype=AAAA`: blocca le richieste DNS per gli indirizzi IPv6 di `example.org`.

- `||example.org^$dnstype=~A|~CNAME`: consenti soltanto le richieste DNS di `A` e `CNAME` per `example.org`, blocca il resto.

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
! O:
||example.com^$dnsrewrite=NOERROR;CNAME;example.net
```

then the response will be something like:

```sh
nslookup example.com my.adguard.local
```

```none
Server: my.adguard.local
Address: 127.0.0.1#53

Non-authoritative answer:
example.com canonical name = example.net.
Name: example.net
Address: 1.2.3.4
```

Next, the `CNAME` rewrite. After that, all other records’ values are summed as one response, so this:

```none
||example.com^$dnsrewrite=NOERROR;A;1.2.3.4
||example.com^$dnsrewrite=NOERROR;A;1.2.3.5
```

will result in a response with two `A` records.

Currently supported RR types with examples:

- `||4.3.2.1.in-addr.arpa^$dnsrewrite=NOERROR;PTR;example.net.` aggiunge un registro `PTR` per il DNS inverso. Le richieste al DNS inverso per `1.2.3.4` al server DNS risulteranno in `example.net`.

  :::note

  L'IP DEVE essere in ordine inverso. Consulta [RFC 1035][rfc1035].

  :::

- `||example.com^$dnsrewrite=NOERROR;A;1.2.3.4` aggiunge un registro `A` con il valore `1.2.3.4`.

- `||example.com^$dnsrewrite=NOERROR;AAAA;abcd::1234` aggiunge un registro `AAAA` con il valore `abcd::1234`.

- `||example.com^$dnsrewrite=NOERROR;CNAME;example.org` aggiunge un registro `CNAME`. Vedi la spiegazione sopra.

- `||example.com^$dnsrewrite=NOERROR;HTTPS;32 example.com alpn=h3` aggiunge un registro `HTTPS`. È supportato soltanto un sottoinsieme di valori del parametro: i valori devono essere `contigui` e, laddove è `previsto` un `elenco di valori`, soltanto un valore è correntemente supportato:

   ```none
   ipv4hint=127.0.0.1             // Supportato.
   ipv4hint="127.0.0.1"           // Non supportato.
   ipv4hint=127.0.0.1,127.0.0.2   // Non supportato.
   ipv4hint="127.0.0.1,127.0.0.2" // Non supportato.
   ```

  Ciò cambierà in futuro.

- `||example.com^$dnsrewrite=NOERROR;MX;32 example.mail` aggiunge un registro `MX` con valore di precedenza `32` e valore di scambio `example.mail`.

- `||example.com^$dnsrewrite=NOERROR;SVCB;32 example.com alpn=h3` aggiunge un valore `SVCB`. Consulta l'esempio `HTTPS` sopra.

- `||example.com^$dnsrewrite=NOERROR;TXT;hello_world` aggiunge un registro `TXT` con il valore `hello_world`.

- `||_svctype._tcp.example.com^$dnsrewrite=NOERROR;SRV;10 60 8080 example.com` aggiunge un registro `SRV` con valore prioritario `10`, valore ponderato `60`, porta `8080` e valore di destinazione `example.com`.

- `||example.com^$dnsrewrite=NXDOMAIN;;` risponde con un codice `NXDOMAIN`.

- `$dnstype=AAAA,denyallow=example.org,dnsrewrite=NOERROR;;` risponde con una risposta `NOERROR` vuota per tutte le richieste `AAAA` tranne quelle per `example.org`.

Exception rules unblock one or all rules:

- `@@||example.com^$dnsrewrite` sblocca tutte le regole di riscrittura DNS.

- `@@||example.com^$dnsrewrite=1.2.3.4` sblocca la regola di riscrittura DNS che aggiunge un registro `A` con il valore `1.2.3.4`.

:::info

If you are maintaining a blocklist that is included in AdGuard DNS and AdGuard Home (i.e. included into [HostlistsRegistry][hostlistsregistry]), `$dnsrewrite` rules will be automatically filtered out. If these rules are required for your blocklist, please request permission by opening a new issue in the [HostlistsRegistry][hostlistsregistry] repo.

:::

#### `important` {#important-modifier}

The `important` modifier applied to a rule increases its priority over any other rule without the modifier. Even over basic exception rules.

**Esempi:**

- In questo esempio:

  ```none
  ||example.org^$important
  @@||example.org^
  ```

  `||example.org^$important` bloccherà tutte le richieste a `*.example.org`, nonostante la regola d'eccezione.

- In questo esempio:

  ```none
  ||example.org^$important
  @@||example.org^$important
  ```

  anche la regola d'eccezione contiene il modificatore `important`, quindi funzionerà.

#### `badfilter` {#badfilter-modifier}

The rules with the `badfilter` modifier disable other basic rules to which they refer. It means that the text of the disabled rule should match the text of the `badfilter` rule (without the `badfilter` modifier).

**Esempi:**

- `||example.com$badfilter` disabilita `||example.com`.

- `@@||example.org^$badfilter` disabilita `@@||example.org^`.

  :::note

  Il modificatore `badfilter` attualmente non funziona con le regole in stile `/etc/hosts`. `127.0.0.1 example.org$badfilter` **non** disabiliterà la regola originale di `127.0.0.1 example.org`.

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

**Esempi:**

- `||example.org^$ctag=device_pc|device_phone`: blocca `example.org` per i client contrassegnati come `device_pc` o `device_phone`.

- `||example.org^$ctag=~device_phone`: blocca `example.org` per tutti i client tranne quelli contrassegnati come `device_phone`.

The list of allowed tags:

- Per tipo di dispositivo:

    - `device_audio`: dispositivi audio.
    - `device_camera`: fotocamere.
    - `device_gameconsole`: console da gioco.
    - `device_laptop`: portatili.
    - `device_nas`: NAS (Archiviazioni di rete).
    - `device_pc`: PC.
    - `device_phone`: telefoni.
    - `device_printer`: stampanti.
    - `device_securityalarm`: allarmi di sicurezza.
    - `device_tablet`: tablet.
    - `device_tv`: TV.
    - `device_other`: altri dispositivi.

- Per sistema operativo:

    - `os_android`: Android.
    - `os_ios`: iOS.
    - `os_linux`: Linux.
    - `os_macos`: macOS.
    - `os_windows`: Windows.
    - `os_other`: altri OS.

- Per gruppo di utenti:

    - `user_admin`: amministratori.
    - `user_regular`: utenti regolari.
    - `user_child`: bambini.

#### `respgeo` {#respgeo-modifier}

:::note

The `respgeo` modifier can only be used in AdGuard DNS.

:::

The `respgeo` modifier allows you to apply rules based on the country or ASN of the IP address returned in the DNS response. It checks the **destination** IP address — the IP address the domain resolves to. It does **not** check the IP address, country, or ASN of the user, device, or DNS client.

##### Blocco in base al Paese della risposta

The value of the modifier must be a two-letter country code in ISO 3166-1 alpha-2 format. You can also use `--` to match responses where the country could not be determined.

**Esempi:**

- `||*^$respgeo=US`: blocca i domini se l'indirizzo IP nella risposta DNS è associato agli Stati Uniti.
- `||*^$respgeo=FR|DE`: blocca i domini se l'indirizzo IP nella risposta DNS è associato alla Francia o alla Germania.
- `||*^$respgeo=--`: blocca i domini se il Paese dell'indirizzo IP nella risposta DNS è sconosciuto.
- `||*^$respgeo=~--`: blocca i domini se il Paese dell'indirizzo IP nella risposta DNS è noto.
- `@@||whitehouse.gov^`: consente `whitehouse.gov`, anche se è bloccato da una regola con carattere generale con il modificatore `respgeo`.
- `@@||example.org^$respgeo=US`: consenti `example.org` se l'indirizzo IP nella risposta DNS è associato agli Stati Uniti.
- `||whitehouse.gov^$respgeo=US`: blocca `whitehouse.gov` solo se l'indirizzo IP nella risposta DNS è associato agli Stati Uniti.
- In questo esempio:

  ```none
  ||whitehouse.gov^
  @@||whitehouse.gov^$respgeo=US
  ```

  `@@||whitehouse.gov^$respgeo=US` **non** consentirà `whitehouse.gov`, perché la prima regola blocca la query esaminando i dati della richiesta, mentre la seconda tenta di consentirla esaminando la risposta.

You can use `~` to invert the condition:

- `||*^$respgeo=~DE`: blocca i domini se l'indirizzo IP nella risposta DNS **non** è associato alla Germania.

**Limitations**

The `respgeo` modifier uses a single calculated IP address and country according to the current *Query log* logic. If a domain resolves to multiple IP addresses or countries, AdGuard DNS does not analyze all returned IP addresses.

Because many domains use CDNs, load balancing, or geographically distributed infrastructure, the detected country may change over time.

If the country cannot be determined, the GeoIP condition will not match. Use `respgeo=--` to match responses with an unknown country.

Rules with the `respgeo` modifier are displayed in the *Query log* as regular rules.

##### Blocco per ASN

The `respgeo` modifier can also be used to apply rules based on the ASN of the IP address returned in the DNS response.

ASN stands for **Autonomous System Number**. It identifies an autonomous system — a network operated by an ISP, hosting provider, cloud provider, company, or other organization.

This modifier checks the **destination ASN** — the ASN associated with the IP address the domain resolves to. It does **not** check the ASN of the user, device, or DNS client.

The value of the modifier must be an ASN in the `AS<number>` format, for example `AS15169`.

**Esempi:**

- `||*^$respgeo=AS15169`: blocca i domini se l'indirizzo IP nella risposta DNS appartiene all'ASN AS15169.
- `||*^$respgeo=AS15169|AS8075`: blocca i domini se l'indirizzo IP nella risposta DNS appartiene all'ASN AS15169 o AS8075.
- `||*^$respgeo=AS--`: blocca i domini se l'ASN dell'indirizzo IP nella risposta DNS è sconosciuto.
- `||*^$respgeo=~AS--`: blocca i domini se l'ASN dell'indirizzo IP nella risposta DNS è noto.
- `@@||google.com^$respgeo=AS15169`: consente `google.com` se l'indirizzo IP nella risposta DNS appartiene all'ASN AS15169.
- `||google.com^$respgeo=AS15169`: blocca `google.com` solo se l'indirizzo IP nella risposta DNS appartiene all'ASN AS15169.
- In questo esempio:

  ```none
  ||google.com^
  @@||google.com^$respgeo=AS15169
  ```

  `@@||google.com^$respgeo=AS15169` **non** consentirà `google.com`, perché la prima regola blocca la query esaminando i dati della richiesta, mentre la seconda tenta di consentirla esaminando la risposta.

You can use `~` to invert the condition:

- `||*^$respgeo=~AS15169`: blocca i domini se l'indirizzo IP nella risposta DNS **non** appartiene all'ASN AS15169.

**Limitations**

The `respgeo` modifier uses a single calculated IP address and ASN according to the current *Query log* logic. If a domain resolves to multiple IP addresses or ASNs, AdGuard DNS does not analyze all returned ASNs.

Large CDN, cloud, or hosting ASNs may contain many unrelated websites. Blocking an ASN may therefore affect more domains than expected.

If the ASN cannot be determined, the ASN condition will not match. Use `respgeo=AS--` to match responses with an unknown ASN.

ASN does not always correspond to a specific company, product, or service. It only identifies the network associated with the resolved IP address.

Rules with the `respgeo` modifier are displayed in the *Query log* as regular rules.

## Sintassi in stile `/etc/hosts` {#etc-hosts-syntax}

For each host a single line should be present with the following information:

```none
IP_address canonical_hostname [aliases...]
```

Fields of the entries are separated by any number of space or tab characters. Text from the `#` character until the end of the line is a comment and is ignored.

Hostnames may contain only alphanumeric characters, hyphen-minus signs (`-`), and periods (`.`). They must begin with an alphabetic character and end with an alphanumeric character. Optional aliases provide for name changes, alternate spellings, shorter hostnames, or generic hostnames (for example, `localhost`).

**Esempio:**

```none
# Questo è un commento
127.0.0.1 example.org example.info
127.0.0.1 example.com
127.0.0.1 example.net # anche questo è un commento
```

In AdGuard Home, the IP addresses are used to respond to DNS queries for these domains. In Private AdGuard DNS, these addresses are simply blocked.

## Sintassi esclusiva per domini {#domains-only-syntax}

A simple list of domain names, one name per line.

**Esempio:**

```none
# Questo è un commento
example.com
example.org
example.net # anche questo è un commento
```

If a string is not a valid domain (e.g. `*.example.org`), AdGuard Home will consider it to be an [Adblock-style syntax][] rule.

## Compilatore di elenchi di host {#hostlist-compiler}

If you are maintaining a blocklist and use different sources in it, [Hostlist compiler][] may be useful to you. It is a simple tool that makes it easier to compile a hosts blocklist compatible with AdGuard Home, Private AdGuard DNS or any other AdGuard product with DNS filtering.

What it’s capable of:

1. Compilare un singolo elenco di blocco da più fonti.

2. Escludere le regole che non ti sono necessarie.

3. Ripulisci l'elenco risultante: elimina i duplicati, rimuovi le regole non valide e comprimi l'elenco.

Unsupported modifiers are normally ignored by the filtering engine. The compiler can remove them with the opt-in `RemoveModifiers` transformation. This can widen a rule to the whole domain, so review the [transformation documentation][] before you enable it.

<!-- local links -->



<!-- external links -->

[hostlistsregistry]: https://github.com/AdguardTeam/HostlistsRegistry

[Sintassi in stile Adblock]: #adblock-style-syntax

[sintassi in stile adblock]: #adblock-style-syntax
[`client`]: #client-modifier

[Adblock-style syntax]: #adblock-style-syntax
[`dnstype`]: #dnstype-modifier

[filtro di AdGuard DNS]: https://github.com/AdguardTeam/AdGuardSDNSFilter
[Compilatore di elenchi di host]: https://github.com/AdguardTeam/HostlistCompiler
[Hostlist compiler]: https://github.com/AdguardTeam/HostlistCompiler
[regexp]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions
[rfc1035]: https://tools.ietf.org/html/rfc1035#section-3.5
[sintassi tradizionale in stile Adblock]: https://adguard.com/kb/general/ad-filtering/create-own-filters/
[transformation documentation]: https://github.com/AdguardTeam/HostlistCompiler#remove-modifiers
