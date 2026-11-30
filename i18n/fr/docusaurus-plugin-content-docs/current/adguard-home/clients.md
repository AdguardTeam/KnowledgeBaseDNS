---
title: Clients
sidebar_position: 7
---

AdGuard Home offers flexible configuration options for connected devices. At the most basic level, you may simply want to distinguish between them and see friendly names instead of IP addresses. AdGuard Home also allows you to apply different rules depending on the client.

## Friendly names {#friendly-names}

AdGuard Home tries to automatically collect some basic information about the device that’s connecting to it.

Here is what it tries to do in order to figure out the client’s hostname:

1. Inspects the hosts files (for example, `/etc/hosts`) and uses hostnames found there to identify clients.

2. Makes reverse DNS lookups.

3. Inspects the system ARP table.

4. For public IP addresses, it also makes [WHOIS][whois] queries in order to find out the client’s location and the company the IP belongs to.

5. For IP addresses leased by AdGuard Home’s DHCP server, it obtains the hostname from leases.

If you only need to see friendly names in the AdGuard Home stats, editing the hosts file is probably the easiest way to achieve this. Please note that you may need to restart AdGuard Home to apply the changes.

<!-- TODO(m.kazantsev): Host all screenshots from CDN.-->

![top clients names](https://cdn.adtidy.org/content/kb/dns/adguard-home/agh-top-clients-names.png)

Runtime clients sources can be disabled via the [`clients.runtime_sources`][sources] object of the configuration file.

[whois]: https://en.wikipedia.org/wiki/WHOIS
[sources]: /adguard-home/configuration#clients

## Clients persistants {#persistent-clients}

Si vous souhaitez plus que les simples noms des clients, vous devrez configurer chaque client manuellement. To do so, go to _Settings_ → _Client settings_ and click _Add client_.

![new client](https://cdn.adtidy.org/content/kb/dns/adguard-home/agh-new-client.png)

### Identifying clients {#identifying-clients}

<!-- TODO(m.kazantsev): When the DHCP server article is moved, add a link to this article.-->

Tout d'abord, vous devez décider comment vous souhaitez identifier le client. Il existe plusieurs façons de procéder.

1. **Adresse IP.** Par exemple, `192.168.0.1`. C'est la méthode la plus simple, mais elle risque de ne pas suffire si l'adresse IP change trop souvent.

2. **Plage CIDR.** Par exemple, `192.168.0.1/24`. Cela permet d'attribuer toute une plage d'adresses IP (dans cet exemple, `192.168.0.*`) au même client.

3. **Adresse MAC.** L'utilisation de l'adresse MAC comme identifiant de client n'est possible **que** lorsque AdGuard Home fait office de serveur DHCP du réseau.

4. **ClientIDs.** Identifiants spéciaux pouvant être utilisés avec certains protocoles DNS chiffrés. [Voir ci-dessous](#client-id).

#### ClientID {#client-id}

Les ClientIDs sont des identifiants qui peuvent être utilisés avec les protocoles DNS suivants : DNS-over-HTTPS, DNS-over-TLS et DNS-over-QUIC. Pour utiliser cet identifiant, les clients doivent effectuer leurs requêtes en utilisant un nom de domaine ou une URL spécifique. Par exemple :

- AdGuard Home possède le nom de domaine `example.org`.

- Dans AdGuard Home, ajoutez un client permanent avec l'identifiant ClientID `mon-client`.

- Sur l'appareil client, vous pouvez désormais configurer les éléments suivants :

  :::note

  Le ClientID de l’URL a une priorité plus élevée que le ClientID du nom de serveur. Si vous utilisez les deux, seul le ClientID de l'URL est pris en compte.

  :::

  - **DNS-over-HTTPS :**

    - URL ClientID : `https://example.org/dns-query/mon-client`.

    - Nom du serveur ClientID : `https://mon-client.example.org/dns-query` (nécessite un [certificat générique][wild]).

  - **DNS-over-QUIC :** `quic://mon-client.example.org` (nécessite un [certificat générique][wild]).

  - **DNS-over-TLS :** `tls://mon-client.example.org` (nécessite un [certificat générique][wild]).

Notez que le certificat TLS doit être valide **à la fois** pour `*.example.org` **et** pour `example.org`.

[wild]: https://fr.wikipedia.org/wiki/Certificat_%C3%A9lectronique#Certificats_X.509_omnidomaines

### Paramètres {#settings}

Chaque client peut être configuré individuellement. Vous pouvez choisir quoi bloquer, quels paramètres doivent être utilisés, ou même configurer un ensemble complètement différent de serveurs DNS en amont à utiliser pour ce client.

![Paramètres du client](https://cdn.adtidy.org/content/kb/dns/adguard-home/agh-client-settings.png)

## Blocage par client {#per-client-blocking}

Il existe deux façons de configurer le blocage par client. Toutes deux sont basées sur l'utilisation de la syntaxe des règles de liste de blocage AdGuard pour les règles que vous ajoutez aux _Règles de filtrage personnalisées_.

### Règles `client` {#client-rules}

La première méthode utilise le modificateur `client`. Cela vous permet de limiter l'application de la règle à un ou plusieurs clients spécifiques.

Exemple :

- `@@||*^$client=127.0.0.1`: Débloque tout pour localhost.

- `||example.org^$client='Ordinateur portable de Frank'`: Bloque `example.org` uniquement pour le client nommé `Ordinateur portable de Frank`. Notez que l'apostrophe (`'`) dans le nom doit être échappée.

- `||example.org^$client=192.168.0.0/24`: Bloque `example.org` pour tous les clients dont l'adresse IP se situe dans la plage `192.168.0.0-192.168.0.255`.

Vous pouvez trouver davantage d’exemples de `client` dans l’[article sur la syntaxe des règles de filtrage][filtering-syntax-client].

### Règles `ctag` {#ctag-rules}

La deuxième méthode consiste à utiliser un autre modificateur appelé `ctag`. Lorsque vous créez un nouveau client, vous pouvez lui attribuer des étiquettes. Ces étiquettes peuvent ensuite être utilisées dans les règles de filtrage.

Exemple :

- `||example.org^$ctag=device_pc|device_phone` : Bloque `example.org` pour les clients identifiés comme `device_pc` ou `device_phone`.

- `||example.org^$ctag=~device_phone` : Bloque `example.org` pour tous les clients, à l'exception de ceux identifiés comme `device_phone`.

Vous pouvez trouver davantage d’exemples de `ctag` ainsi que la liste complète des étiquettes dans l'[article consacré à la syntaxe des règles de filtrage][filtering-syntax-ctag].

[filtering-syntax-client]: /general/dns-filtering-syntax.md#client-modifier
[filtering-syntax-ctag]: /general/dns-filtering-syntax.md#ctag-modifier
