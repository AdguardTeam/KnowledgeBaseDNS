---
title: Yapılandırma dosyası
sidebar_position: 2
---

See file [`config.dist.yml`][dist] for a full example of a [YAML][yaml] configuration file with comments.

<!-- TODO(a.garipov): Find ways to add IDs to individual list items. -->

[dist]: https://github.com/AdguardTeam/AdGuardDNSCLI/blob/master/config.dist.yaml
[yaml]: https://yaml.org/

## `dns` {#dns}

`dns` nesnesi DNS sunucusunun davranışını yapılandırır. Aşağıdaki özelliklere sahiptir:

### `cache` {#dns-cache}

`cache` nesnesi, DNS sorgulama sonuçlarının önbelleğe alınmasını yapılandırır. Aşağıdaki özelliklere sahiptir:

- `enabled`: DNS sonuçlarının önbelleğe alınıp alınmayacağını belirtir.

  **Örnek:** `true`

- `size`: İnsan tarafından okunabilir veri boyutu olarak DNS sonuç önbelleğinin maksimum boyutu. Eğer `enabled` değeri `true` ise sıfırdan büyük olmalıdır.

  **Örnek:** `128MB`

- `client_size`: Yapılandırılmış her istemcinin adresi veya alt ağı için DNS sonuç önbelleğinin insan tarafından okunabilir veri boyutu olarak maksimum boyutu. Eğer `enabled` değeri `true` ise sıfırdan büyük olmalıdır.

  **Örnek:** `4MB`

### `server` {#dns-server}

`server` nesnesi, gelen isteklerin işlenmesini yapılandırır. Aşağıdaki özelliklere sahiptir:

- `bind_retry`: The configuration of the retry mechanism for binding to the listen addresses. This is useful if the server is started before the network is ready and the addresses are not yet available, as on some editions of Windows when installed as a system service.

  :::note Not

  Bu nesne **v0.0.3** sürümünden beri mevcuttur.

  :::

  Aşağıdaki özelliklere sahiptir:

  - `enabled`: Whether bind retry is enabled or not.

    **Örnek:** `true`

  - `interval`: İnsan tarafından okunabilir bir süre olarak yeniden denemeler arasındaki aralık.

    **Örnek:** `1s`

  - 'count': İlk hatadan sonraki maksimum deneme sayısı. Yani, `count` değeri `4` ise toplam deneme sayısı beş olacaktır.

    **Örnek:** `4`

- `listen_addresses`: Dinlenecek bağlantı noktalarına sahip adres kümesi.

  **Özellik örneği:**

  ```yaml
  'listen_addresses':
      - address: '127.0.0.1:53'
      - address: '[::1]:53'
  ```

- `pending_requests`: Configuration for handling duplicate simultaneous requests used to mitigate cache poisoning attacks.

  :::note Not

  This object is available since **v0.0.4**.

  :::

  - `enabled`: If true, the server will only perform a single request for each unique question.  Default is true.

    **Örnek:** `true`

### `bootstrap` {#dns-bootstrap}

The `bootstrap` object configures the resolution of [upstream](#dns-upstream) server addresses. Aşağıdaki özelliklere sahiptir:

- `servers`: The list of servers to resolve the hostnames of upstream servers.

  **Özellik örneği:**

  ```yaml
  'servers':
      - address: '8.8.8.8:53'
      - address: '192.168.1.1:53'
  ```

- `timeout`: Önyükleme DNS istekleri için insan tarafından okunabilir bir süre olarak zaman aşımını belirtir.

  **Örnek:** `2s`

### `upstream` {#dns-upstream}

`upstream` nesnesi, isteklerin fiili çözümlenmesini yapılandırır. Aşağıdaki özelliklere sahiptir:

- `groups`: Grubun adına göre anahtarlanan üst kaynak sunucular kümesi. Aşağıdaki özelliklere sahiptir:

  - `address`: The upstream server’s address. If `autodevice.enabled` set to `true` for this group, the address should be a URL with one of `https`, `tls`, or `quic` scheme.

    **Örnek:** `'8.8.8.8:53'`

  - `autodevice`: Represents an [automatic connection][automatic-connection] of a device.

    :::note Not

    The autodevice option must be used only for AdGuard DNS upstreams. Otherwise, we can’t guarantee proper work.

    :::

    Aşağıdaki özelliklere sahiptir:

    - `enabled`: Defines whether all clients within the current group can be connected automatically.

      :::info

      The predefined `private` group must have `enabled` set to false, as it doesn't support autodevice yet.

      :::

    - `profile_id`: [ID of a profile][profile-id], in which new devices will be added.

    - `device_type`: A [type of device][device-type] which will be created for new clients.

    **Özellik örneği:**

    ```yaml
    'autodevice':
        - enabled: true
        - profile_id: 'defa5678'
        - device_type: 'lnx'
    ```

  - `match`: İsteğin eşleştirileceği kriterlerin listesi. Her giriş aşağıdaki özellikleri içerebilir:

    - `question_domain`: The domain or a suffix of the domain that the set of upstream servers should be used to resolve.

      **Örnek:** `'mycompany.local'`

    - `client`: The client’s address or a subnet of the client’s address from which the set of upstream servers should resolve requests. Alt ağ maskesinin dışında önemli bitler bulunmamalıdır.

      **Örnek:** `'192.0.2.0/24'`

    :::note Not

    Tek bir girdi içerisinde belirtilen özellikler mantıksal bir AND ile birleştirilir. Girişler mantıksal bir VEYA ile birleştirilir.

    :::

    **Özellik örneği:**

    ```yaml
    'match':
        - question_domain: 'mycompany.local'
        client: '192.168.1.0/24'
        - question_domain: 'mycompany.external'
        - client: '1.2.3.4'
    ```

  :::info

  `groups` should contain at least a single entry named `default`, and optionally a single entry named `private`, both should have no `match` property. The `private` group is also used to define the HumanID for clients created by `autodevice` feature. If it is not defined, an alternative generation method is used, whereby the HumanID is formed from the IP address.

  :::

  Diğer gruplar arasında eşleşme olmadığında `default` grubu kullanılacaktır. Özel IP adresleri için PTR isteklerini çözmek için `private` grup kullanılacaktır. Bu tür sorgular, `private` grubu tanımlanmamışsa `NXDOMAIN` ile yanıtlanacaktır.

- `timeout`: İnsan tarafından okunabilir bir süre olarak üst kaynak sunucu DNS istekleri için zaman aşımı.

  **Örnek:** `2s`

### `fallback` {#dns-fallback}

`fallback` nesnesi, arıza durumunda DNS sunucusunun davranışını yapılandırır. Aşağıdaki özelliklere sahiptir:

- `servers`: Asıl [üst kaynak sunucu](#dns-upstream) yanıt veremediğinde kullanılacak sunucuların listesi.

  **Özellik örneği:**

  ```yaml
  'servers':
      - address: 'tls://94.140.14.140'
  ```

- `timeout`: Yedek DNS istekleri için insan tarafından okunabilir bir süre olarak zaman aşımını belirtir.

  **Örnek:** `2s`

[automatic-connection]: /private-dns/connect-devices/other-options/automatic-connection
[profile-id]: /private-dns/solving-problems/automatic-devices/#dns-server-id
[device-type]: /private-dns/solving-problems/automatic-devices/#device-type

## `debug` {#debug}

`debug` nesnesi hata ayıklama özelliklerini yapılandırır. Aşağıdaki özelliklere sahiptir:

### `pprof` {#debug-pprof}

Pprof` nesnesi [`pprof\`][pkg-pprof] HTTP işleyicilerini yapılandırır. Aşağıdaki özelliklere sahiptir:

- `port`: localhost üzerinde hata ayıklama HTTP istekleri için dinlenecek bağlantı noktası.

  **Örnek:** `6060`

- `enabled`: Hata ayıklama profilinin etkin olup olmadığını belirtir.

  **Örnek:** `true`

[pkg-pprof]: https://golang.org/pkg/net/http/pprof

## `log` {#log}

`log` nesnesi günlüğe kaydını yapılandırır. Aşağıdaki özelliklere sahiptir:

- `output`: Günlüklerin yazılacağı çıktı.

  :::note Not

  Sistem günlüğüne yazılan günlük girdileri `text` biçimindedir (aşağıya bakın) ve sistem zaman damgasını kullanır.

  :::

  Olası değerler:

  - `syslog`, Linux için syslog ve Windows için Olay Görüntüleyicisi olan platforma özgü sistem günlüğünün kullanıldığı anlamına gelir.

  - Standart çıktı akışı için `stdout`.

  - Standart hata akışı için `stderr`.

  - Günlük dosyasının mutlak yolu.

  **Örnek:** `/home/user/logs`

  **Örnek:** `C:\Kullanıcılar\kullanıcı\logs.txt`

  **Örnek:** `syslog`

- `format`: Günlük girdilerinin biçimini belirtir.

  Olası değerler:

  - `default`: Basit bir biçim. Example:

    ```none
    INFO service started prefix=program addr=127.0.0.1:53
    ```

  - `json`: Yapılandırılmış bir JSON biçimi. Example:

    ```json
    {"level":"INFO","msg":"service started","prefix":"program","addr":"127.0.0.1:53"}
    ```

  - `jsonhybrid`: json\` ile aynıdır ancak sınırlı sayıda alana sahiptir. Example:

    ```json
    {"level":"INFO","msg":"service started, attrs: prefix=program addr=127.0.0.1:53"}
    ```

  - `text`: Yapılandırılmış bir metin biçimi. Example:

    ```none
    level=INFO msg="service started" prefix=program addr=127.0.0.1:53
    ```

  **Örnek:** `default`

- `timestamp`: Günlük girdilerine bir zaman damgası eklenip eklenmeyeceğini belirtir.

  **Örnek:** `false`

- `verbose`: Günlüğün daha bilgilendirici olup olmayacağını belirtir.

  **Örnek:** `false`
