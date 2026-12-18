---
title: Configuration file
sidebar_position: 2
---

See file [`config.dist.yml`][dist] for a full example of a [YAML][yaml] configuration file with comments.

<!-- TODO(a.garipov): Find ways to add IDs to individual list items. -->

[dist]: https://github.com/AdguardTeam/AdGuardDNSCLI/blob/master/config.dist.yaml
[yaml]: https://yaml.org/

## `client_discovery` {#client-discovery}

The `client_discovery` object configures mechanisms for discovering clients by means other than their IP addresses. It has the following properties:

### `arp` {#client-discovery-arp}

:::note

Address Resolution Protocol (ARP) maps IP to MAC addresses on the local network, and the CLI reads the OS ARP table to obtain those MAC addresses.

:::

The `arp` object configures client discovery using the operating system’s ARP table. It has the following properties:

- `enabled`: Whether or not clients should be discovered using the ARP table. If `false`, the CLI does not read the ARP table, and using `discovered_mac` in [upstream group match rules](#dns-upstream) is a configuration validation error.

  **Default:** `true`.

- `refresh_interval`: The interval at which the ARP table is refreshed, as a human-readable duration. Changes in the ARP table take effect on the next refresh. It must be positive if `enabled` is `true`.

  **Default:** `1m`.

**Property example:**

```yaml
'client_discovery':
    'arp':
        'enabled': true
        'refresh_interval': '1m'
```

:::caution

ARP-based client discovery is best-effort. A client can only be matched by `discovered_mac` if its IP address is currently present in the operating system’s ARP table. For example, this may not be the case if the device has not sent traffic recently, is on another network segment, or is behind a router.

:::

:::note

Some phones use randomized (private) MAC addresses that can change over time, for example, after reconnecting to a Wi-Fi network. If the MAC address changes, a `discovered_mac` rule may stop matching the device.

:::

### `rdns` {#client-discovery-rdns}

The `rdns` object configures client discovery using reverse DNS (rDNS). It has the following properties:

- `enabled`: Whether or not clients should be discovered using rDNS. If `true`, the CLI requires the `private` upstream group for PTR lookups. If `false`, using `discovered_hostname` in [upstream group match rules](#dns-upstream) is a configuration validation error.

  **Default:** `false`.

**Property example:**

```yaml
'client_discovery':
    'rdns':
        'enabled': true
```

## `dns` {#dns}

The `dns` object configures the behavior of the DNS server. It has the following properties:

### `cache` {#dns-cache}

The `cache` object configures caching the results of querying DNS. It has the following properties:

- `enabled`: Whether or not the DNS results should be cached.

  **Example:** `true`

- `size`: The maximum size of the DNS result cache as human-readable data size. It must be greater than zero if `enabled` is `true`.

  **Example:** `128MB`

- `client_size`: The maximum size of the DNS result cache for each configured client’s address or subnetwork as human-readable data size. It must be greater than zero if `enabled` is `true`.

  **Example:** `4MB`

### `server` {#dns-server}

The `server` object configures the handling of incoming requests. It has the following properties:

- `bind_retry`: The configuration of the retry mechanism for binding to the listen addresses. This is useful if the server is started before the network is ready and the addresses are not yet available, as on some editions of Windows when installed as a system service.

  :::note

  This object is available since **v0.0.3**.

  :::

  It has the following properties:

    - `enabled`: Whether bind retry is enabled or not.

      **Example:** `true`

    - `interval`: The interval between retries as a human-readable duration.

      **Example:** `1s`

    - `count`: The maximum number of attempts after the first failure. That is, if `count` is `4`, the total number of attempts will be five.

      **Example:** `4`

- `listen_addresses`: The set of addresses with ports to listen on.

  **Property example:**

  ```yaml
  'listen_addresses':
      - address: '127.0.0.1:53'
      - address: '[::1]:53'
  ```

- `pending_requests`: Configuration for handling duplicate simultaneous requests used to mitigate cache poisoning attacks.

  :::note

  This object is available since **v0.0.4**.

  :::

    - `enabled`: If true, the server will only perform a single request for each unique question.  Default is true.

      **Example:** `true`

### `bootstrap` {#dns-bootstrap}

The `bootstrap` object configures the resolution of [upstream](#dns-upstream) server addresses. It has the following properties:

- `servers`: The list of servers to resolve the hostnames of upstream servers.

  **Property example:**

  ```yaml
  'servers':
      - address: '8.8.8.8:53'
      - address: '192.168.1.1:53'
  ```

- `timeout`: The timeout for bootstrap DNS requests as a human-readable duration.

  **Example:** `2s`

### `upstream` {#dns-upstream}

The `upstream` object configures the actual resolving of requests. It has the following properties:

- `groups`: The set of upstream servers keyed by the group’s name. It has the following properties:

    - `address`: The upstream server’s address. If `autodevice.enabled` set to `true` for this group, the address should be a URL with one of `https`, `tls`, or `quic` scheme.

      **Example:** `'8.8.8.8:53'`

    - `autodevice`: Represents an [automatic connection][automatic-connection] of a device.

      :::note

      The autodevice option must be used only for AdGuard DNS upstreams. Otherwise, we can’t guarantee proper work.

      :::

      It has the following properties:

        - `enabled`: Defines whether all clients within the current group can be connected automatically.

          :::info

          The predefined `private` group must have `enabled` set to false, as it doesn't support autodevice yet.

          :::

        - `profile_id`: [ID of a profile][profile-id], in which new devices will be added.

        - `device_type`: A [type of device][device-type] which will be created for new clients.

      **Property example:**

      ```yaml
      'autodevice':
          - enabled: true
          - profile_id: 'defa5678'
          - device_type: 'lnx'
      ```

    - `match`: The list of criteria to match the request against. Each entry may contain the following properties:

        - `client`: The client’s address or a subnet of the client’s address from which the set of upstream servers should resolve requests. It must have no significant bits outside the subnet mask. It must not be combined with `discovered_mac` or `discovered_hostname` in the same entry.

          **Example:** `'192.0.2.0/24'`

        - `discovered_hostname`: The hostname of the client from which the set of upstream servers should resolve requests. It must be a valid hostname. It requires `client_discovery.rdns.enabled` to be `true`; otherwise, the configuration is invalid. It must not be combined with `client` or `discovered_mac` in the same entry, nor used in a group with `autodevice.enabled` set to `true`.

          **Example:** `'nas.office.example'`

          Matching rules based on `discovered_mac` or `client`, as well as rules using only `question_domain`, take precedence over a matching `discovered_hostname` rule for the same request, regardless of the order of entries in the configuration. If multiple `discovered_hostname` entries match the same hostname and request, the one with the more specific `question_domain` is used.

          **Property example:**

          ```yaml
          'match':
              - discovered_hostname: 'nas.office.example'
          ```

          :::note

          If the PTR response contains multiple hostnames, the first one that matches a configured `discovered_hostname` entry is used. Also, matching ignores letter case and trailing dots.

          :::

        - `discovered_mac`: The MAC address of the client from which the set of upstream servers should resolve requests. It requires `client_discovery.arp.enabled` to be `true`; otherwise, the configuration is invalid. It must not be combined with `client` or `discovered_hostname` in the same entry, nor used in a group with `autodevice.enabled` set to `true`.

          **Example:** `'00:1a:2b:3c:4d:5e'`

          A matching `discovered_mac` rule takes precedence over a matching `client` rule for the same request, regardless of the order of entries in the configuration. If multiple `discovered_mac` entries match, the one with the more specific `question_domain` is used.

          **Property example:**

          ```yaml
          'match':
              - discovered_mac: '00:1a:2b:3c:4d:5e'
          ```

          :::note

          Matching by MAC address is best-effort because it depends on the client’s IP address being present in the ARP table.

          :::

        - `question_domain`: The domain or a suffix of the domain that the set of upstream servers should be used to resolve.

          **Example:** `'mycompany.local'`

      :::note

      Properties specified within a single entry are combined with a logical AND. Entries are combined with a logical OR.

      :::

      **Property example:**

      ```yaml
      'match':
          - question_domain: 'mycompany.local'
            client: '192.168.1.0/24'
          - question_domain: 'mycompany.external'
          - client: '1.2.3.4'
      ```

  :::info

  `groups` must contain a `default` group. The `private` group is required when [rDNS client discovery](#client-discovery-rdns) is enabled and optional otherwise. Neither group may have a `match` property. The `private` group is also used to define the HumanID for clients created by `autodevice` feature. If it is not defined, an alternative generation method is used, whereby the HumanID is formed from the IP address.

  :::

  The `default` group will be used when there are no matches among other groups. The `private` group will be used to resolve the PTR requests for the private IP addresses. Such queries will be answered with `NXDOMAIN` if no `private` group is defined.

- `timeout`: The timeout for upstream DNS requests as a human-readable duration.

  **Example:** `2s`

### `fallback` {#dns-fallback}

The `fallback` object configures the behavior of the DNS server in case of failure. It has the following properties:

- `servers`: The list of servers to use after the actual [upstream](#dns-upstream) failed to respond.

  **Property example:**

  ```yaml
  'servers':
      - address: 'tls://94.140.14.140'
  ```

- `timeout`: The timeout for fallback DNS requests as a human-readable duration.

  **Example:** `2s`

[automatic-connection]:  /private-dns/connect-devices/other-options/automatic-connection
[profile-id]:  /private-dns/solving-problems/automatic-devices/#dns-server-id
[device-type]: /private-dns/solving-problems/automatic-devices/#device-type

## `debug` {#debug}

The `debug` object configures the debugging features. It has the following properties:

### `pprof` {#debug-pprof}

The `pprof` object configures the [`pprof`][pkg-pprof] HTTP handlers. It has the following properties:

- `port`: The port to listen on for debug HTTP requests on localhost.

  **Example:** `6060`

- `enabled`: Whether or not the debug profiling is enabled.

  **Example:** `true`

[pkg-pprof]: https://golang.org/pkg/net/http/pprof

## `log` {#log}

The `log` object configures the logging. It has the following properties:

- `output`: The output to which logs are written.

  :::note

  Log entries written to the system log are in `text` format (see below) and use the system timestamp.

  :::

  Possible values:

    - `syslog` means that the platform-specific system log is used, which is syslog for Linux and Event Log for Windows.

    - `stdout` for standard output stream.

    - `stderr` for standard error stream.

    - Absolute path to the log file.

    **Example:** `/home/user/logs`

    **Example:** `C:\Users\user\logs.txt`

  **Example:** `syslog`

- `format`: Specifies the format of the log entries.

  Possible values:

    - `default`: A simple format. Example:

      ```none
      INFO service started prefix=program addr=127.0.0.1:53
      ```

    - `json`: A structured JSON format. Example:

      ```json
      {"level":"INFO","msg":"service started","prefix":"program","addr":"127.0.0.1:53"}
      ```

    - `jsonhybrid`: Same as `json` but with a limited number of fields. Example:

      ```json
      {"level":"INFO","msg":"service started, attrs: prefix=program addr=127.0.0.1:53"}
      ```

    - `text`: A structured text format. Example:

      ```none
      level=INFO msg="service started" prefix=program addr=127.0.0.1:53
      ```

  **Example:** `default`

- `timestamp`: Specifies whether to include a timestamp in the log entries.

  **Example:** `false`

- `verbose`: Specifies whether the log should be more informative.

  **Example:** `false`
