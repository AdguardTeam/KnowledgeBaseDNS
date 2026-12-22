---
title: Managing the AdGuard DNS mobile app via MDM
sidebar_position: 7
---

:::info

This article describes a feature available in the AdGuard DNS mobile app. Om het zelf te proberen, download je de AdGuard DNS-app voor [Android](https://agrd.io/android_dns) of [iOS](https://agrd.io/ios_dns).

:::

The AdGuard DNS mobile app supports enterprise management through MDM (Mobile Device Management) systems using the Managed App Configuration (MAC) standard.

This allows IT administrators to configure and implement AdGuard DNS settings across multiple devices centrally through EMM consoles, such as Google Workspace, Microsoft Intune, and other solutions compatible with [AppConfig.org](https://www.appconfig.org/).

## Supported EMM solutions

The app is compatible with any EMM systems that support the AppConfig.org standard:

- Google Workspace (Android Enterprise)
- Microsoft Intune
- VMware Workspace ONE
- Jamf Pro (for iOS)
- mobiconnect
- MobileIron
- BlackBerry UEM
- Other AppConfig-compatible solutions

## Supported parameters

### Managed App Configuration parameters

| **Parameter**                                             | **Type** | **Required**                                                                  | **Valid values**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | **What the parameter does**                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | **On initial installation**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | **When value changes**                                                                                                                                                                                                                                                                                                                                 | **If not specified**                                                                                                                                                                                                                                             |
| --------------------------------------------------------- | -------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Setup ID** (`setup_id`)              | String   | No                                                                            | AdGuard DNS setup identifier                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Identifies the device for connecting to the AdGuard DNS server.                                                                                                                                                                                                                                                                                                                                                                                                                        | App enters managed mode; field is locked; user cannot change it; “Reset connection” option unavailable.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Connection and settings are fully reset; user must reconnect; DNS protection stops.                                                                                                                                                                                                                                                    | User can enter manually or use a QR code.                                                                                                                                                                                                        |
| **Device name** (`device_name`)        | String   | No                                                                            | Any device name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Sets the device’s display name in the AdGuard DNS control panel. It must have a maximum length of 64 characters.                                                                                                                                                                                                                                                                                                                                                       | App enters managed mode; name used automatically if not set via Setup ID; field is locked.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Nothing happens.                                                                                                                                                                                                                                                                                                                       | User can enter manually; app may suggest name via Setup ID.                                                                                                                                                                                      |
| **DNS Protocol** (`dns_protocol`)      | Choice   | No                                                                            | **Android:** doh, dot, doq. **iOS:** doh_native, dot_native, doh_vpn, dot_vpn, doq_vpn, doh_dnsproxy, dot_dnsproxy, doq_dnsproxy (Note: doh_dnsproxy, dot_dnsproxy and doq_dnsproxy work only in MDM with mobileconfig). | Determines which encrypted DNS protocol is used (Note: DoQ not compatible with Native mode on iOS).                                                                                                                                                                                                                                                                                                                                                 | App enters managed mode; specified protocol applied by default; selection in settings locked.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | App switches to the new protocol; reconnects automatically if DNS protection is active. When switching the operating mode (Native ↔ VPN), the app will not reconnect automatically, the user must manually reconnect. With the DNS proxy enabled, the app reconnects automatically. | User can select manually in settings unless the choice is defined through MDM.                                                                                                                                                                   |
| **App lock** (`lock_type`)             | Choice   | No                                                                            | `block`, `pin`, `passcode`, `unlock`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Hiermee wordt de MDM-app-vergrendeling beheerd die voorkomt dat de gebruiker van het apparaat toegang krijgt tot de app of de DNS-filtering kan uitschakelen. `block` past een volledige vergrendeling toe waarbij het niet mogelijk is om een code in te voeren. Met `pin` en `passcode` wordt een met een code beveiligde vergrendeling ingesteld, waarvoor `lock_code` nodig is. Met `unlock` wordt de MDM-vergrendeling opgeheven. | Applies the specified lock command.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Voert de opgegeven vergrendelingsopdracht uit. Ontbrekende of ongeldige waarden hebben geen invloed op de huidige vergrendelingsstatus. `unlock` is de enige waarde waarmee een MDM-vergrendeling kan worden opgeheven.                                                                                | Er wordt geen vergrendeling toegepast, tenzij er eerder een is geconfigureerd. Als de app al is vergrendeld, wordt de vergrendeling niet opgeheven door deze parameter weg te laten of de volledige configuratie te verwijderen. |
| **App-toegangscode** (`lock_code`)     | String   | Ja (wanneer `lock_type` gelijk is aan `pin` of `passcode`) | Een door de beheerder ingestelde code: minimaal 4 tekens; `pin` — alleen cijfers; `passcode` — Latijnse letters en cijfers.                                                                                                                                                                                                                                                                                                                                                                                                        | Geeft de code aan die nodig is om de app te ontgrendelen wanneer `lock_type` is ingesteld op `pin` of `passcode`.                                                                                                                                                                                                                                                                                                                                                                      | Pas de opgegeven ontgrendelcode toe.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Past de opgegeven ontgrendelcode toe wanneer `lock_type` is ingesteld op `pin` of `passcode`.                                                                                                                                                                                                                                          | Als `lock_type` de waarde `pin` of `passcode` heeft en `lock_code` niet is opgegeven, schakelt de app over naar `block`: de app blijft volledig vergrendeld en er is geen mogelijkheid om een code in te voeren.                 |
| **Install type** (`installation_type`) | Choice   | No                                                                            | single_touch                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Defines the installation flow for the app. When set to `single_touch`, the app automatically performs device setup without user interaction, skipping the onboarding flow entirely — user only needs to launch the app.                                                                                                                                                                                                                                                | App enters managed mode; if `single_touch` is specified along with a valid `setup_id` (in case of device setup ID) or with a valid `setup_id` and `device_name` (in case of server setup ID), the app immediately enters the automated install flow; a loading screen is displayed while the app performs setup and connection; on success, EULA is automatically accepted, onboarding is marked as passed, and the user is taken to the main screen; otherwise, the app falls back the onboarding screen or to the lock screen (if `lock_type` is set). | No effect after initial installation is complete.                                                                                                                                                                                                                                                                                      | Standard manual onboarding flow is used.                                                                                                                                                                                                         |
| **EULA accepted** (`eula_accepted`)    | Boolean  | No                                                                            | true, false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Accepteert automatisch de licentieovereenkomst voor eindgebruikers namens de gebruiker, waardoor het scherm voor toestemming voor de EULA tijdens de onboarding van de app wordt overgeslagen.                                                                                                                                                                                                                                                                                         | App enters managed mode; if `true`, the EULA is marked as accepted and the EULA screen is skipped during onboarding and user proceeds directly to the setup screen; this setting is applied once on each app start.                                                                                                                                                                                                                                                                                                                                                                                               | Nothing happens.                                                                                                                                                                                                                                                                                                                       | The user must accept the EULA manually during onboarding.                                                                                                                                                                                        |
| **Stats enabled** (`stats_enabled`)    | Boolean  | No                                                                            | true, false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Controls whether crash reporting and app usage statistics are enabled, allowing administrators to remotely manage the telemetry preference.                                                                                                                                                                                                                                                                                                                                            | App enters managed mode; if specified, the crash reporting preference is set to the provided value, overwriting any previous user choice; only applied when `installation_type` is set **or** `eula_accepted` is `true`; the setting is applied once on each app start.                                                                                                                                                                                                                                                                                                                                           | Enables the setting when value is changed to `true`; disables the setting when value is changed to `false`.                                                                                                                                                                                                                            | De huidige voorkeur van de gebruiker blijft behouden; de gebruiker kan de instelling handmatig wijzigen.                                                                                                                                         |

:::info

The parameter `installation_type` has higher priority than `eula_accepted`. If both are specified, the install flow handles EULA acceptance on its own, and the `eula_accepted` parameter is ignored.

:::

## App-vergrendeling

De parameter `lock_type` regelt de _app-vergrendeling_, waardoor de gebruiker van het apparaat de DNS-filtering niet kan uitschakelen of de instellingen van de app niet kan wijzigen.

:::note

De foutveilige app-vergrendelingsfunctie is beschikbaar in de AdGuard DNS-app vanaf versie 1.4. In eerdere versies werd de app ontgrendeld wanneer `lock_type` of de volledige configuratie werd verwijderd. Vanaf versie 1.4 zorgt het verwijderen van de parameter er niet langer voor dat de app wordt ontgrendeld: een vergrendeld apparaat blijft vergrendeld.

:::

`lock_type` is een commando, geen opgeslagen status: de app past de waarde toe zodra de configuratie binnenkomt en behoudt de daaruit voortvloeiende vergrendelingsstatus totdat er een ander geldig commando wordt ontvangen.

### Vergrendelingsopdrachten

- `block` — de app is volledig vergrendeld: op het vergrendelingsscherm kan geen code worden ingevoerd en de gebruiker kan de app niet gebruiken en de filtering niet uitschakelen.
- `pin`, `passcode` — de app is vergrendeld en de gebruiker ontgrendelt deze met de code uit `lock_code` (`pin`: alleen cijfers; `passcode`: Latijnse letters en cijfers).
- `unlock` — het enige commando waarmee een MDM-vergrendeling kan worden opgeheven.

### Foutbestendig gedrag

- Als `lock_type` ontbreekt of een ongeldige waarde bevat, blijft de vorige vergrendelingsstatus behouden. Een typefout in de waarde zorgt ervoor dat de app niet wordt ontgrendeld.
- Als `lock_type` de waarde `pin` of `passcode` heeft en `lock_code` ontbreekt, schakelt de app over naar `block`: de gebruiker ziet dan een vergrendeld scherm waarop geen code kan worden ingevoerd.
- Het verwijderen van alle configuratieparameters van beheerde apps leidt niet tot het opheffen van een bestaande vergrendeling. Een apparaat dat vergrendeld was, blijft vergrendeld.

### Een slot verwijderen

Voor MDM-beheerde apparaten moet een configuratie worden toegewezen waarbij `lock_type` is ingesteld op `unlock`.

Voor apparaten die niet langer door MDM worden beheerd, moet je de app opnieuw installeren om de vergrendeling op te heffen.

:::caution [Aanbeveling voor beheerders]

Voordat u een apparaat uit het MDM-beheer verwijdert (bijvoorbeeld wanneer u een apparaat aan iemand anders toewijst of het contract van een medewerker beëindigt), moet u een configuratie toewijzen waarbij `lock_type` is ingesteld op `unlock`. Anders blijft de app vergrendeld nadat de configuratie is verwijderd, en heeft de gebruiker geen toegang meer tot de app.

:::

### Vergrendelingsprioriteit

Een MDM-vergrendeling heeft voorrang op een vergrendeling die de gebruiker in de app-instellingen heeft ingesteld. De `unlock`-opdracht verwijdert alleen de MDM-vergrendeling en heeft geen invloed op een door de gebruiker geconfigureerde vergrendeling.

## Managed mode

The app automatically enters managed mode when the MDM system provides at least one configuration parameter. In this mode, MDM settings always take priority over user preferences: any parameter configured through MDM cannot be changed by the user, while parameters not defined by MDM remain editable.

When the MDM configuration is updated, all changes are applied automatically. Als het MDM-systeem alle configuratieparameters in één keer verwijdert, verlaat de app de beheerde modus en worden eerder vergrendelde instellingen weer beschikbaar — met uitzondering van de app-vergrendeling, die van kracht blijft totdat `lock_type` via MDM is ingesteld op `unlock` of de app opnieuw is geïnstalleerd.

## Configuration updates

The app automatically receives notifications about configuration changes, and any updates delivered by the EMM system are applied immediately upon arrival. Depending on the EMM provider, there may be a delay before the configuration reaches the device. No app restart is required for the changes to take effect.

## Configuring devices to always use AdGuard DNS

Using MDM, you can configure devices so that DNS protection is **always on**. Users cannot change DNS settings or bypass protection.

:::caution

To prevent users from disabling DNS settings on their device, the AdGuard DNS app itself must also be locked via MDM.

:::

### On Android

When configuring via MDM, set `com.adguard.dnsclient` as `Always-on` and add `Lockdown` so that the user cannot remove the VPN profile from the device settings.

### On iOS

On iOS, AdGuard DNS uses a DNS proxy to enforce DNS policies and stay **always on** for supervised devices. To enable this, create a `mobileconfig` for the device and deploy it via MDM. For MAC’s `dns_protocol` parameter, use `doh_dnsproxy`, `dot_dnsproxy`, or `doq_dnsproxy`.

:::important

This method can also be used for non-supervised devices, such as personal devices that have been given access to corporate resources and apps. However, users can open System settings and switch to a different mode. On these devices, DNS proxy is not **always on**; it works as an optional, separate mode.

:::

A minimal profile consists of a top-level payload with a single nested payload:

```bash
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>PayloadType</key>
    <string>Configuration</string>

    <key>PayloadVersion</key>
    <integer>1</integer>

    <key>PayloadIdentifier</key>
    <string>com.adguard.ios.adguard-dns.mdmprofile.dnsproxy</string>

    <key>PayloadUUID</key>
    <string>5D81E5F2-6CF4-4E1F-8F55-7D7ED1B07B28</string>

    <key>PayloadDisplayName</key>
    <string>AdGuard DNS DNSProxy</string>

    <key>PayloadOrganization</key>
    <string>AdGuard</string>

    <key>PayloadContent</key>
    <array>
        <dict>
            <key>PayloadType</key>
            <string>com.apple.dnsProxy.managed</string>

            <key>PayloadVersion</key>
            <integer>1</integer>

            <key>PayloadIdentifier</key>
            <string>com.adguard.ios.adguard-dns.payload.dnsproxy</string>

            <key>PayloadUUID</key>
            <string>2B8E8B67-0E66-4F3C-8FE6-1B6D6BB6D931</string>

            <key>PayloadDisplayName</key>
            <string>AdGuard DNS DNSProxy</string>

            <key>AppBundleIdentifier</key>
            <string>com.adguard.ios.adguard-dns</string>

            <key>ProviderBundleIdentifier</key>
            <string>com.adguard.ios.adguard-dns.dnsproxy</string>

            <key>ProviderConfiguration</key>
            <dict>
            </dict>
        </dict>
    </array>
</dict>
</plist>
```

#### Filling the top-level payload

| Key                     | String                                            | Description                                                                                                                                                                        |
| ----------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PayloadType**         | `Configuration`                                   | Defines a configuration profile. Do not change.                                                                                                    |
| **PayloadVersion**      | `1`                                               | Version of the payload scheme.                                                                                                                                     |
| **PayloadUUID**         | `5D81E5F2-6CF4-4E1F-8F55-7D7ED1B07B28`            | Unique UUID for this profile. Generate a new one for each profile instance.                                                                        |
| **PayloadIdentifier**   | `com.adguard.ios.adguard-dns.mdmprofile.dnsproxy` | Unique ID within MDM/device that can be customized. Must be unique per device/MDM so the profile can be updated or replaced with the same profile. |
| **PayloadDisplayName**  | `AdGuard DNS DNSProxy`                            | Name shown to the user in Settings and to the admin in MDM.                                                                                                        |
| **PayloadOrganization** | `AdGuard`                                         | Name of the organization that issued the config.                                                                                                                   |
| **PayloadContent**      |                                                   | Contains nested payloads; each defines a policy or setting.                                                                                                        |

#### Filling the nested payload

| Key                          | Tekenreeks                                     | Description                                                                                                                                                                                                                                                                         |
| ---------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PayloadType**              | `com.apple.dnsProxy.managed`                   | Enables DNS proxy via Network Extension. Do not change.                                                                                                                                                                                             |
| **PayloadVersion**           | `1`                                            | Version of the payload scheme.                                                                                                                                                                                                                                      |
| **PayloadIdentifier**        | `com.adguard.ios.adguard-dns.payload.dnsproxy` | Unique ID for this payload within the profile.                                                                                                                                                                                                                      |
| **PayloadUUID**              | `2B8E8B67-0E66-4F3C-8FE6-1B6D6BB6D931`         | Unique UUID for this payload.                                                                                                                                                                                                                                       |
| **PayloadDisplayName**       | `AdGuard DNS DNSProxy`                         | This is the name displayed for this specific part of the profile. It may be the same as the `PayloadUUID` or different. The name is shown to the user under Settings → General → VPN & Device Management → DNS. |
| **AppBundleIdentifier**      | `com.adguard.ios.adguard-dns`                  | Bundle ID of the container app responsible for the Network Extension. Do not change.                                                                                                                                                                |
| **ProviderBundleIdentifier** | `com.adguard.ios.adguard-dns.dnsproxy`         | Bundle ID of the DNS proxy provider inside the app. Do not change.                                                                                                                                                                                  |
| **ProviderConfiguration**    | `{ }`                                          | Configuration dictionary passed by iOS into the extension. Empty because all settings come from the main app.                                                                                                                                       |

**Once the profile is installed, make sure to log in to the AdGuard DNS app and activate protection.** After that, the Network Extension with DNS proxy will start automatically.
