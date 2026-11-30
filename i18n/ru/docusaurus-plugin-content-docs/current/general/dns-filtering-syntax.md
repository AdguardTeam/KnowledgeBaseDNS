---
title: Синтаксис правил DNS-фильтрации
sidebar_position: 2
toc_min_heading_level: 2
toc_max_heading_level: 4
---

:::info

Рассказываем, как писать пользовательские правила DNS-фильтрации для использования в продуктах AdGuard

Быстрые ссылки: [Скачать Блокировщик AdGuard](https://agrd.io/download-kb-adblock), [Установить AdGuard Home](https://github.com/AdguardTeam/AdGuardHome#getting-started), [Попробовать AdGuard DNS](https://agrd.io/download-dns)

:::

## Введение {#introduction}

Синтаксис правил фильтрации AdGuard DNS можно использовать, чтобы сделать правила более гибкими и блокировать контент в соответствии с вашими предпочтениями. Применять данный синтаксис можно в разных продуктах AdGuard, таких как AdGuard Home, AdGuard DNS, AdGuard для Windows/Mac/Android.

Есть три подхода к написанию hosts-списков блокировки:

- [Синтаксис в стиле Adblock][]: современный подход к написанию правил фильтрации, базирующийся на использовании подгруппы синтаксиса правил типа Adblock. Таким образом списки блокировки становятся совместимы с браузерными блокировщиками.

- [`/etc/hosts` синтаксис](#etc-hosts-syntax): это старый и проверенный подход, при котором используется тот же синтаксис, что и в операционных системах для hosts-файлов.

- [Синтаксис Domains-only](#domains-only-syntax): простое перечисление имён доменов.

Если вы создаёте список блокировки, мы рекомендуем использовать [синтаксис Adblock][]. У него есть несколько важных преимуществ перед старым синтаксисом:

- **Размер списков блокировки.** Применяя сопоставление шаблонов, вы сможете использовать одно правило вместо сотен записей `/etc/hosts`.

- **Совместимость.** Ваш список блокировки будет совместим с браузерными блокировщиками рекламы, что сделает обмен правилами с фильтрами браузера более простым.

- **Расширяемость.** За последнее десятилетие синтаксис Adblock значительно развился, и мы не видим причин, почему мы не можем расширить его ещё больше и дать дополнительные возможности сетевым блокировщикам.

Если вы поддерживаете чёрный список в стиле `/etc/hosts` или несколько списков фильтрации (независимо от типа), мы предоставляем инструмент для их составления. Мы назвали его [Hostlist compiler][] и сами используем его для создания [DNS-фильтра AdGuard][].

## Базовые примеры {#basic-examples}

- `||example.org^`: блокирует доступ к домену `example.org` и всем его поддоменам, таким как `www.example.org`.

- `@@||example.org^`: разблокирует доступ к домену `example.org` и всем его поддоменам.

- `1.2.3.4 example.org`: (внимание, устаревший синтаксис типа `/etc/hosts`) в AdGuard Home отвечает `1.2.3.4` на запросы к домену `example.org`, но **не** к его поддоменам. В приватном AdGuard DNS блокирует доступ к `example.org`. `www.example.org` остаётся доступным.

  В AdGuard Home использование неопределённого IP-адреса (`0.0.0.0`) или локального адреса (`127.0.0.1` и т. п.) для хоста практически то же самое, что и блокировка этого хоста.

  ```none
  # Возвращает IP-адрес 1.2.3.4. для example.org.
  1.2.3.4 example.org
  # Блокирует example.org ответом 0.0.0.0.
  0.0.0.0 example.org
  ```

- `example.org`: простое доменное правило. Блокирует домен `example.org`, но **не** его поддомены. `www.example.org` остаётся доступным.

- `! Это комментарий ` и ` # Это тоже комментарий`: комментарии.

- `/REGEX/`: блокирует доступ к доменам, соответствующим заданному регулярному выражению.

## Синтаксис по примеру блокировщиков {#adblock-style-syntax}

Это подмножество [традиционного синтаксиса][], который используется блокировщиками рекламы в браузерах.

```none
     rule = ["@@"] pattern [ "$" modifiers ]
modifiers = [modifier0, modifier1[, ...[, modifierN]]]
```

- `pattern`: маска имени хоста. Каждое имя хоста сопоставляется с этой маской. Шаблон также может содержать особые знаки, о которых сказано ниже.

- `@@`: маркер, использующийся в правилах исключений. Ставьте этот маркер в начало правила, если хотите отключить фильтрацию для совпадающих имён хостов.

- `modifiers`: параметры, объясняющие правило. Они могут ограничить сферу применения правила или даже полностью изменить принцип его действия.

### Специальные символы {#special-characters}

- `*`: подстановочный знак. Используется, чтобы обозначить любой набор символов. Это может быть пустая строка или строка любой длины.

- `||`: совпадает с началом имени хоста, включая любые субдомены. Например, `||example.org` соответствует `example.org` и `test.example.org`, но не `testexample.org`.

- `^`: символ-разделитель. В отличие от блокировки рекламы в браузере в имени хоста нечего разделять, поэтому единственная цель этого символа — отметить конец имени хоста.

- `|`: указатель на начало или конец имени хоста. Значение зависит от расположения символов в маске. Например, правило `ample.org|` относится к `example.org`, но не к `example.org.com`. А правило `|example` относится к `example.org`, но не к `test.example`.

### Регулярные выражения {#regular-expressions}

Если вам нужна ещё большая гибкость в создании правил, вы можете использовать [регулярные выражения][regexp] вместо упрощённого синтаксиса сопоставления по умолчанию. Если вы хотите использовать регулярные выражения, шаблон должен выглядеть так:

```none
pattern = "/" regexp "/"
```

**Примеры:**

- `/example.*/` заблокирует хосты, совпадающие с регулярным выражением `example.*`.

- `@@/example.*/$important` разблокирует хосты, совпадающие с регулярным выражением `example.*`. Обратите внимание, что это правило также включает модификатор `important`.

### Комментарии {#comments}

Любая строка, начинающаяся с восклицательного знака или хеша, является комментарием, и будет проигнорирована движком фильтрации. Комментарии обычно размещаются над правилами и описывают то, что они делают.

**Пример:**

```none
! Это комментарий.
# Это тоже комментарий.
```

### Модификаторы правил {#rule-modifiers}

Вы можете изменить поведение правила при помощи модификаторов. Их необходимо располагать в конце правила после символа `$` и разделять запятыми.

**Примеры:**

- ```none ||example.org^$important
   ```

  `||example.org^` — паттерн правила. `$` — разделитель, который указывает на то, что остальные части правила — это модификаторы. `important` — модификатор.

- Возможно, вы захотите использовать в правиле несколько модификаторов. В этом случае разделяйте их запятыми:

  ``none
  ||example.org^$client=127.0.0.1,dnstype=A
  ```

  `||example.org^` — совпадающий шаблон. `$` — разделитель, который указывает на то, что остальные части правила являются модификаторами. `client=127.0.0.1` — модификатор [`client`][] со значением `127.0.0.1`. `,` — разделитель между модификаторами. И наконец, `dnstype=A` — [`dnstype-модификатор`][] со значением `А`.

:::note

Если правило содержит модификатор, не указанный в этом документе, всё правило **будет игнорироваться**. Таким образом мы избегаем ложных срабатываний, когда люди пытаются использовать немодифицированные списки фильтров браузерных блокировщиков рекламы, таких как EasyList или EasyPrivacy.

This rule applies to the filtering engine. Some compilers can remove unsupported modifiers before the engine receives the list. Removing a modifier can widen a rule’s scope, so do this only when the wider scope is acceptable.

:::

#### `client` {#client-modifier}

:::note

The `client` modifier can only be used in AdGuard Home and AdGuard DNS.

:::

The `client` modifier allows specifying clients this rule is applied to. There are two main ways to identify a client:

- По его IP-адресу или CIDR-префиксу. Этот способ подходит для всех типов клиентов.

- По имени. Этот способ работает только для сохранённых клиентов в AdGuard Home и устройств в приватном AdGuard DNS, которых вы добавили вручную.

  :::note

  В AdGuard Home ClientID временно не поддерживаются, только имена. Если вы добавили клиента с именем «My Client» и ClientID `my-client`, запишите модификатор как `$client='My Client'`, а не `$client=my-client`.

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

**Примеры:**

- `@@||*^$client=127.0.0.1`: разблокирует всё для localhost.

- `||example.org^$client='Frank\'s laptop'`: блокирует домен `example.org` только для клиента с именем `Frank's laptop`. Обратите внимание, что апостроф (`'`) в имени должен быть экранирован.

- `||example.org^$client=~'Mary\'s\, John\'s\, and Boris\'s laptops'`: блокирует домен `example.org` для всех, кроме клиентов с именами `Mary's, John's, and Boris's laptops`. Как вы видите, запятая (`,`) тоже должна быть экранирована.

- `||example.org^$client=~Mom|~Dad|Kids`: блокирует домен `example.org` для клиента `Kids`, но не для клиентов `Mom` и `Dad`. Этот пример демонстрирует, как указать несколько клиентов в одном правиле.

- `||example.org^$client=192.168.0.0/24`: блокирует домен `example.org` для клиентов с IP-адресами в диапазоне от `192.168.0.0` до `192.168.0.255`.

#### `denyallow` {#denyallow-modifier}

You can use the `denyallow` modifier to exclude domains from the blocking rule. To add multiple domains to one rule, use the `|` character as a separator.

The syntax is:

```none
$denyallow=domain1|domain2|...
```

This modifier allows avoiding creating unnecessary exception rules when our blocking rule covers too many domains. You may want to block everything except for a couple of TLD domains. You could use the standard approach, i.e. rules like this:

```none
! Заблокировать всё.
/.*/

! Разблокировать несколько доменов верхнего уровня.
@@||com^
@@||net^
```

The problem with this approach is that this way you will also unblock tracking domains that are located on those TLDs (i.e. `google-analytics.com`). Here’s how to solve this with `denyallow`:

```none
*$denyallow=com|net
```

**Примеры:**

- `*$denyallow=com|net`: блокирует все домены `*.com` и `*.net`.

- `@@*$denyallow=com|net`: разблокирует все домены, кроме `*.com` и `*.net`.

- `||example.org^$denyallow=sub.example.org`: блокирует `example.org` и `*.example.org`, но не блокирует `sub.example.org`.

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

**Примеры:**

- `||example.org^$dnstype=AAAA`: блокирует DNS-запросы для IPv6-адресов домена `example.org`.

- `||example.org^$dnstype=~A|~CNAME`: пропускает только `A` и `CNAME` DNS-запросы для домена `example.org` и блокирует все остальные.

:::note

Before version **v0.108.0,** AdGuard Home would use the type of the request to filter the response records, as opposed to the type of the response record itself.  That caused issues, since that meant that you could not write rules that would allow certain `CNAME` records in responses in `A` and `AAAA` requests. In **v0.108.0** that behaviour was changed, so now this:

:::

```none
||canon.example.com^$dnstype=~CNAME
```

allows you to avoid filtering of the following response:

```none
ОТВЕТЫ:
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
! Или:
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

- `||4.3.2.1.in-addr.arpa^$dnsrewrite=NOERROR;PTR;example.net.` добавляет запись `PTR` для обратного DNS. Обратные DNS-запросы на `1.2.3.4` к DNS-серверу получат результат `example.net`.

  :::note

  IP-адрес ДОЛЖЕН быть в обратном порядке. См. [RFC 1035][rfc1035].

  :::

- `||example.com^$dnsrewrite=NOERROR;A;1.2.3.4` добавляет запись `A` со значением `1.2.3.4`.

- `||example.com^$dnsrewrite=NOERROR;AAAA;abcd::1234` добавляет запись `AAAA` со значением `abcd::1234`.

- `||example.com^$dnsrewrite=NOERROR;CNAME;example.org` добавляет запись `CNAME`. Выше объяснение, почему так.

- `||example.com^$dnsrewrite=NOERROR;HTTPS;32 example.com alpn=h3` добавляет запись `HTTPS`. Поддерживается только подмножество значений параметров: значения должны быть `смежными ` и, там, где `ожидался список значений`, только одно значение поддерживается:

   ```none
   ipv4hint=127.0.0.1             // Поддерживается.
   ipv4hint="127.0.0.1"           // Не поддерживается.
   ipv4hint=127.0.0.1,127.0.0.2   // Не поддерживается.
   ipv4hint="127.0.0.1,127.0.0.2" // Не поддерживается.
   ```

  В будущем это изменится.

- `||example.com^$dnsrewrite=NOERROR;MX;32 example.mail` добавляет запись `MX` с порядковым номером `32` и доменным именем почтового сервера `example.mail`.

- `||example.com^$dnsrewrite=NOERROR;SVCB;32 example.com alpn=h3` добавляет значение `SVCB`. Посмотрите на пример `HTTPS` выше.

- `||example.com^$dnsrewrite=NOERROR;TXT;hello_world` добавляет запись `TXT` со значением `hello_world`.

- `||_svctype._tcp.example.com^$dnsrewrite=NOERROR;SRV;10 60 8080 example.com` добавляет запись `SRV` с приоритетным значением `10`, значением веса `60`, портом `8080` и целевым значением `example.com`.

- `||example.com^$dnsrewrite=NXDOMAIN;;` отвечает кодом `NXDOMAIN`.

- `$dnstype=AAAA,denyallow=example.org,dnsrewrite=NOERROR;;` отвечает пустым `NOERROR` значением для всех запросов `AAAA`, кроме запросов к `example.org`.

Exception rules unblock one or all rules:

- `@@||example.com^$dnsrewrite` разблокирует все правила перезаписи DNS.

- `@@||example.com^$dnsrewrite=1.2.3.4` разблокирует правило перезаписи DNS, которое добавляет запись `A` со значением `1.2.3.4`.

:::info

If you are maintaining a blocklist that is included in AdGuard DNS and AdGuard Home (i.e. included into [HostlistsRegistry][hostlistsregistry]), `$dnsrewrite` rules will be automatically filtered out. If these rules are required for your blocklist, please request permission by opening a new issue in the [HostlistsRegistry][hostlistsregistry] repo.

:::

#### `important` {#important-modifier}

The `important` modifier applied to a rule increases its priority over any other rule without the modifier. Even over basic exception rules.

**Примеры:**

- В этом примере:

  ```none
  ||example.org^$important
  @@||example.org^
  ```

  `||example.org^$important` заблокирует все запросы к `*.example.org`, несмотря на правило исключения.

- В этом примере:

  ```none
  ||example.org^$important
  @@||example.org^$important
  ```

  правило исключения также содержит модификатор `important`, поэтому правило сработает.

#### `badfilter` {#badfilter-modifier}

The rules with the `badfilter` modifier disable other basic rules to which they refer. It means that the text of the disabled rule should match the text of the `badfilter` rule (without the `badfilter` modifier).

**Примеры:**

- `||example.com$badfilter` отменяет `||example.com`.

- `@@||example.org^$badfilter` отменяет `@@||example.org^`.

  :::note

  Модификатор `badfilter` сейчас не работает с правилами типа `/etc/hosts`. `127.0.0.1 example.org$badfilter` **не отменяет** оригинальное правило `127.0.0.1 example.org`.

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

**Примеры:**

- `||example.org^$ctag=device_pc|device_phone`: блокировать `example.org` для тегов `device_pc` или `device_phone`.

- `||example.org^$ctag=~device_phone`: блокировать `example.org` для всех тегов, кроме `device_phone`.

The list of allowed tags:

- По типу устройства:

    - `device_audio`: аудио устройства.
    - `device_camera`: фотоаппараты.
    - `device_gameconsole`: игровые консоли.
    - `device_laptop`: ноутбуки.
    - `device_nas`: системы NAS (сетевые хранилища).
    - `device_pc`: ПК.
    - `device_phone`: телефоны.
    - `device_printer`: принтеры.
    - `device_securityalarm`: системы сигнализации.
    - `device_tablet`: планшеты.
    - `device_tv`: телевизоры.
    - `device_other`: другие устройства.

- По операционной системе:

    - `os_android`: Android.
    - `os_ios`: iOS.
    - `os_linux`: Linux.
    - `os_macos`: macOS.
    - `os_windows`: Windows.
    - `os_other`: другие операционные системы.

- По группам пользователей:

    - `user_admin`: администраторы.
    - `user_regular`: рядовые пользователи.
    - `user_child`: дети.

#### `respgeo` {#respgeo-modifier}

:::note

The `respgeo` modifier can only be used in AdGuard DNS.

:::

The `respgeo` modifier allows you to apply rules based on the country or ASN of the IP address returned in the DNS response. It checks the **destination** IP address — the IP address the domain resolves to. It does **not** check the IP address, country, or ASN of the user, device, or DNS client.

##### Блокировка по стране ответа

The value of the modifier must be a two-letter country code in ISO 3166-1 alpha-2 format. You can also use `--` to match responses where the country could not be determined.

**Примеры:**

- `||*^$respgeo=US`: блокирует домены, если IP-адрес в DNS-ответе связан с Соединенными Штатами.
- `||*^$respgeo=FR|DE`: блокирует домены, если IP-адрес в DNS-ответе связан с Францией или Германией.
- `||*^$respgeo=--`: блокирует домены, если страна IP-адреса в DNS-ответе неизвестна.
- `||*^$respgeo=~--`: блокирует домены, если страна, к которой относится IP-адрес в DNS-ответе, известна.
- `@@||whitehouse.gov^`: разрешает `whitehouse.gov`, даже если он заблокирован wildcard-правилом с модификатором `respgeo`.
- `||*^$respgeo=US`: разрешает `example.org`, если IP-адрес в DNS-ответе связан с Соединенными Штатами.
- `||whitehouse.gov^$respgeo=US`: блокирует `whitehouse.gov` только если IP-адрес в DNS-ответе связан с Соединёнными Штатами.
- В этом примере:

  ```none
  ||whitehouse.gov^
  @@||whitehouse.gov^$respgeo=US
  ```

  `@@||whitehouse.gov^$respgeo=US` **не** разрешит `whitehouse.gov`, поскольку первое правило блокирует запрос на основе данных запроса, а второе пытается разрешить его на основе данных ответа.

You can use `~` to invert the condition:

- `||*^$respgeo=~DE`: блокирует домены, если IP-адрес в DNS-ответе **не** связан с Германией.

**Limitations**

The `respgeo` modifier uses a single calculated IP address and country according to the current *Query log* logic. If a domain resolves to multiple IP addresses or countries, AdGuard DNS does not analyze all returned IP addresses.

Because many domains use CDNs, load balancing, or geographically distributed infrastructure, the detected country may change over time.

If the country cannot be determined, the GeoIP condition will not match. Use `respgeo=--` to match responses with an unknown country.

Rules with the `respgeo` modifier are displayed in the *Query log* as regular rules.

##### Блокировка по ASN

The `respgeo` modifier can also be used to apply rules based on the ASN of the IP address returned in the DNS response.

ASN stands for **Autonomous System Number**. It identifies an autonomous system — a network operated by an ISP, hosting provider, cloud provider, company, or other organization.

This modifier checks the **destination ASN** — the ASN associated with the IP address the domain resolves to. It does **not** check the ASN of the user, device, or DNS client.

The value of the modifier must be an ASN in the `AS<number>` format, for example `AS15169`.

**Примеры:**

- `||*^$respgeo=AS15169`: блокирует домены, если IP-адрес в DNS-ответе принадлежит ASN AS15169.
- `||*^$respgeo=AS15169|AS8075`: блокирует домены, если IP-адрес в DNS-ответе принадлежит ASN AS15169 или AS8075.
- `||*^$respgeo=AS--`: блокирует домены, если автономный номер IP-адреса в DNS-ответе неизвестен.
- `||*^$respgeo=~AS--`: блокирует домены, если известен ASN IP-адреса в DNS-ответе.
- `@@||google.com^$respgeo=AS15169`: разрешает `google.com`, если IP-адрес в DNS-ответе принадлежит ASN AS15169.
- `||google.com^$respgeo=AS15169`: блокирует `google.com` только если IP-адрес в DNS-ответе принадлежит ASN AS15169.
- В этом примере:

  ```none
  ||google.com^
  @@||google.com^$respgeo=AS15169
  ```

  `@@||google.com^$respgeo=AS15169` **не** разрешит `google.com`, потому что первое правило блокирует запрос, анализируя данные запроса, в то время как второе пытается разрешить его, анализируя ответ.

You can use `~` to invert the condition:

- `||*^$respgeo=~AS15169`: блокирует домены, если IP-адрес в ответе DNS **не** принадлежит ASN AS15169.

**Limitations**

The `respgeo` modifier uses a single calculated IP address and ASN according to the current *Query log* logic. If a domain resolves to multiple IP addresses or ASNs, AdGuard DNS does not analyze all returned ASNs.

Large CDN, cloud, or hosting ASNs may contain many unrelated websites. Blocking an ASN may therefore affect more domains than expected.

If the ASN cannot be determined, the ASN condition will not match. Use `respgeo=AS--` to match responses with an unknown ASN.

ASN does not always correspond to a specific company, product, or service. It only identifies the network associated with the resolved IP address.

Rules with the `respgeo` modifier are displayed in the *Query log* as regular rules.

## синтаксис в стиле `/etc/hosts` {#etc-hosts-syntax}

For each host a single line should be present with the following information:

```none
IP_address canonical_hostname [aliases...]
```

Fields of the entries are separated by any number of space or tab characters. Text from the `#` character until the end of the line is a comment and is ignored.

Hostnames may contain only alphanumeric characters, hyphen-minus signs (`-`), and periods (`.`). They must begin with an alphabetic character and end with an alphanumeric character. Optional aliases provide for name changes, alternate spellings, shorter hostnames, or generic hostnames (for example, `localhost`).

**Пример:**

```none
# Это комментарий
127.0.0.1 example.org example.info
127.0.0.1 example.com
127.0.0.1 example.net # это тоже комментарий
```

In AdGuard Home, the IP addresses are used to respond to DNS queries for these domains. In Private AdGuard DNS, these addresses are simply blocked.

## Синтаксис только для доменов {#domains-only-syntax}

A simple list of domain names, one name per line.

**Пример:**

```none
# Это комментарий
example.com
example.org
example.net # это тоже комментарий
```

If a string is not a valid domain (e.g. `*.example.org`), AdGuard Home will consider it to be an [Adblock-style syntax][] rule.

## Компилятор хостлистов {#hostlist-compiler}

If you are maintaining a blocklist and use different sources in it, [Hostlist compiler][] may be useful to you. It is a simple tool that makes it easier to compile a hosts blocklist compatible with AdGuard Home, Private AdGuard DNS or any other AdGuard product with DNS filtering.

What it’s capable of:

1. Собрать единый список блокировки из разных источников.

2. Исключить правила, которые вам не нужны.

3. Подчистить список, получившийся в результате: убрать дубли, неработающие правила и сжать список.

Unsupported modifiers are normally ignored by the filtering engine. The compiler can remove them with the opt-in `RemoveModifiers` transformation. This can widen a rule to the whole domain, so review the [transformation documentation][] before you enable it.

<!-- local links -->



<!-- external links -->

[Синтаксис в стиле Adblock]: #adblock-style-syntax

[hostlistsregistry]: https://github.com/AdguardTeam/HostlistsRegistry

[синтаксис Adblock]: #adblock-style-syntax

[Adblock-style syntax]: #adblock-style-syntax
[`client`]: #client-modifier
[`dnstype-модификатор`]: #dnstype-modifier

[DNS-фильтра AdGuard]: https://github.com/AdguardTeam/AdGuardSDNSFilter
[Hostlist compiler]: https://github.com/AdguardTeam/HostlistCompiler
[regexp]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions
[rfc1035]: https://tools.ietf.org/html/rfc1035#section-3.5
[традиционного синтаксиса]: https://adguard.com/kb/general/ad-filtering/create-own-filters/
[transformation documentation]: https://github.com/AdguardTeam/HostlistCompiler#remove-modifiers
