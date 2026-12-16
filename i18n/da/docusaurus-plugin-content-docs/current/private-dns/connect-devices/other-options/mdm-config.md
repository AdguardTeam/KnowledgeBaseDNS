---
title: Håndtering af AdGuard DNS mobil-appen via MDM
sidebar_position: 7
---

:::info

Denne artikel beskriver en funktion tilgængelig i AdGuard DNS mobil-appen. For at prøve den selv, download AdGuard DNS-appen til [Android](https://agrd.io/android_dns) eller [iOS](https://agrd.io/ios_dns).

:::

AdGuard DNS mobil-appen understøtter virksomhedshåndtering via MDM-systemer (Mobile Device Management) ved brug af standarden Managed App Configuration (MAC).

Dette tillader IT-administratorer centralt at opsætte og implementere AdGuard DNS-indstillinger på tværs af flere enheder via EMM-konsoller, såsom Google Workspace, Microsoft Intune og andre løsninger kompatible med [AppConfig.org](https://www.appconfig.org/).

## Understøttede EMM-løsninger

Appen er kompatibel med alle EMM-systemer understttende AppConfig.org-standarden:

- Google Workspace (Android Enterprise)
- Microsoft Intune
- VMware Workspace ONE
- Jamf Pro (til iOS)
- mobiconnect
- MobileIron
- BlackBerry UEM
- Andre AppConfig-kompatible løsninger

## Understøttede parametre

### Håndterede app-opsætningsparametre

| **Parameter**                                                  | **Type** | **Obligatorisk**                                                  | **Gyldige værdier**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | **Hvad parameteren gør**                                                                                                                                                                                                                                                                                                                       | **Ved første installation**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | **Når værdien ændres**                                                                                                                                                                                                                                                                                                                                                                    | **Hvis ikke angivet**                                                                                                                                                                                     |
| -------------------------------------------------------------- | -------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Opsætnings-ID** (`setup_id`)              | Streng   | Nej                                                               | AdGuard DNS-opsætningsidentifikator                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Identificerer enheden for tilslutning til AdGuard DNS-serveren.                                                                                                                                                                                                                                                                | App går håndteret tilstand; feltet er låst; brugeren kan ikke ændre det; muligheden "Nulstil forbindelse" er utilgængelig.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Forbindelse og indstillinger er fuldt nulstillet; bruger skal genoprette forbindelsen; DNS-beskyttelse stopper.                                                                                                                                                                                                                                                           | Bruger kan angive manuelt eller bruge en QR-kode.                                                                                                                                         |
| **Enhedsnavn** (`device_name`)              | Streng   | Nej                                                               | Ethvert enhedsnavn                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Indstiller enhedens visningsnavn i AdGuard DNS-kontrolpanelet. Dets maks. længde udgør 64 tegn.                                                                                                                                                                                                | App går i håndteret tilstand; navn bruges automatisk, hvis det ikke er indstillet via Opsætnings-ID'et; feltet er låst.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Intet sker.                                                                                                                                                                                                                                                                                                                                                               | Bruger kan angive manuelt; app kan foreslå navn via Opsætnings-ID.                                                                                                                        |
| **DNS-protokol** (`dns_protocol`)           | Valg     | Nej                                                               | **Android:** doh, dot, doq. **iOS:** doh_native, dot_native, doh_vpn, dot_vpn, doq_vpn, doh_dnsproxy, dot_dnsproxy, doq_dnsproxy (Bemærk: doh_dnsproxy, dot_dnsproxy og doq_dnsproxy fungerer kun i MDM med mobileconfig). | Bestemmer, hvilken krypteret DNS-protokol der bruges (bemærk: DoQ er inkompatibel med Indbygget tilstand på iOS).                                                                                                                                                                           | App går i håndteret tilstand; angivet protokol anvendes som standard; valg i Indstillinger er låst.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | App skifter til den nye protokol; genopretter automatisk forbindelsen, hvis DNS-beskyttelse er aktiv. Ved skift af drifttilstand (Indbygget ↔ VPN) genopretter appen ikke automatisk forbindelsen; brugeren skal manuelt genoprette forbindelsen. Med DNS-proxyen aktiveret genopretter appen automatisk forbindelsen. | Bruger kan vælge manuelt i indstillinger, medmindre valget er defineret gennem MDM.                                                                                                       |
| **App-lås** (`lock_type`)                   | Valg     | Nej                                                               | `block`, `pin`, `passcode`, `unlock`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Styrer MDM-app-låsen, der forhindrer enhedsbrugeren i at tilgå appen eller deaktivere DNS-filtrering. `block` anvender en fuld lås uden mulighed for at indtaste en kode. `pin` og `passcode` anvender en kodebeskyttet lås og kræver `lock_code`. `unlock` fjerner MDM-låsen. | Anvender den angivne låsekommando.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Anvender den angivne låsekommando. Manglende eller ugyldige værdier ændrer ikke den aktuelle låsetilstand. `unlock` er den eneste værdi, der fjerner en MDM-lås.                                                                                                                                                                          | Ingen lås anvendes, medmindre en tidligere var opsat. Er appen allerede låst, vil udeladelse af denne parameter, eller fjernelse af hele opsætningen, ikke fjerne låsen.  |
| **App-låsekode** (`lock_code`)              | Streng   | Ja (når `lock_type` er `pin` eller `passcode`) | En kode angivet af administratoren: Mindst 4 tegn; `pin` — kun cifre; `passcode` — latinske bogstaver og cifre.                                                                                                                                                                                                                                                                                                                                                                                                                      | Angiver den kode, der kræves for at oplåse appen, når `lock_type` er opsat til `pin` eller `passcode`.                                                                                                                                                                                                                         | Anvender den angivne oplåsningskode.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Anvender den angivne oplåsningskode, når `lock_type` er opsat til `pin` eller `passcode`.                                                                                                                                                                                                                                                                                 | Er `lock_type` `pin` eller `passcode`, og `lock_code` ikke er angivet, falder appen tilbage til `block`: Appen forbliver helt låst uden mulighed for at indtaste en kode. |
| **Installationstype** (`installation_type`) | Valg     | Nej                                                               | single_touch                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Definerer appens installations-flow. Når indstillet til `single_touch`, udfører appen automatisk enhedsopsætning uden brugerinteraktion og overspringer helt onboarding-forløbet — brugeren behøver kun at starte appen.                                                                                       | App går i håndteret tilstand; hvis `single_touch` er angivet sammen med et gyldigt `setup_id` (i tilfælde af enhedsopsætnings-ID) eller med et gyldigt `setup_id` og `device_name` (i tilfælde af serveropsætnings-ID), går appen straks i det automatiserede installations-flow; en indlæsningsskærm vises, mens appen udfører opsætning og forbindelse; ved Gennemført accepteres EULA automtisk, onboarding markeres som gennemført, og brugeren føres til hovedskærmen; ellers falder appen tilbage til onboarding-skærmen eller til låseskærmen (hvis `lock_type` er opsat). | Ingen effekt efter den første installation er fuldført.                                                                                                                                                                                                                                                                                                                   | Standard manuel onboarding-flow er brugt.                                                                                                                                                 |
| **EULA accepteret** (`eula_accepted`)       | Boolsk   | Nej                                                               | true, false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Accepterer automatisk EULA (Slutbrugerlicensaftale) på vegne af brugeren og overspringer skærmen for EULA-samtykke under appens onboarding.                                                                                                                                                                 | Appen går i håndteret tilstand; hvis `true`, EULA'en markeres som acceptéreret, og EULA-skærmen overspringes under onboarding, og brugeren fortsætter direkte til opsætningsskærmen; denne indstilling anvendes én gang ved hver app-start.                                                                                                                                                                                                                                                                                                                                                                                                | Intet sker.                                                                                                                                                                                                                                                                                                                                                               | Brugeren skal acceptér EULA'en manuelt under onboarding.                                                                                                                                  |
| **Statistik aktiveret** (`stats_enabled`)   | Boolsk   | Nej                                                               | true, false.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Kontrollerer, om nedbrudsrapportering og statistikker over app-brug er aktiveret, hvilket tillader administratorer at fjerhåndtere telemetripræferencen.                                                                                                                                                                       | Appen går i håndteret tilstand; hvis angivet, nedbrudsrapporteringspræferencen opsættes til den angivne værdi og overskriver alle tidligere brugervalg; anvendes kun, når `installation_type` er opsat **eller** `eula_accepted` er `true`; indstillingen anvendes én gang ved hver app-start.                                                                                                                                                                                                                                                                                                                                             | Aktiverer indstillingen, når værdien ændres til `true`; deaktiverer indstillingen, når værdien ændres til `false`.                                                                                                                                                                                                                                                        | Brugerens eksisterende præference bevares; brugeren kan ændre indstillingen manuelt.                                                                                                      |

:::info

Parameteren `installation_type` har højere prioritet end `eula_accepted`. Hvis begge er angivet, håndterer installations-flowet selv EULA-accept, og parameteren `eula_accepted` ignoreres.

:::

## App-lås

Parameteren `lock_type` styrer _Applås_, der forhindrer enhedsbrugeren i at deaktivere DNS-filtrering eller ændre appens indstillinger.

:::note

Fejlsikker app-låsadfærd er tilgængelig i AdGuard DNS-appen fra v1.4. I tidligere versioner oplåste fjernelse af `lock_type`, eller hele opsætningen, appen. Fra v1.4 oplåser fjernelse af parameteren ikke længere appen: En låst enhed forbliver låst.

:::

`lock_type` er en kommando, ikke en gemt tilstand: Appen anvender værdien, når opsætningen ankommer, og bevarer den resulterende låsetilstand, indtil en anden gyldig kommando modtages.

### Låsekommandoer

- `block` — appen er fuldstændig låst: Låseskærmen har ingen kodeindtastning, og brugeren kan hverken bruge appen eller deaktivere filtrering.
- `pin`, `passcode` — appen er låst, og brugeren oplåser den med koden fra `lock_code` (`pin`: Kun cifre; `passcode`: Latinske bogstaver og cifre).
- `unlock` — den eneste kommando, der fjerner en MDM-lås.

### Fejlsikker adfærd

- Hvis `lock_type` mangler eller indeholder en ugyldig værdi, bevares den tidligere låsetilstand. En tastefejl i værdien oplåser ikke appen.
- Er `lock_type` `pin` eller `passcode`, og `lock_code` mangler, falder appen tilbage til `block`: Brugeren ser en låst skærm uden mulighed for at angive en kode.
- Fjernelse af alle parametre til Håndteret App-opsætning fjerner ikke en eksisterende lås. En enhed, der er blevet låst, forbliver låst.

### Fjernelse af en lås

For MDM-håndterede enheder, tildel en opsætning med `lock_type` opsat til `unlock`.

For enheder, som ikke længere håndteres af MDM, geninstallér appen for at fjerne låsen.

:::caution [Anbefaling til admins]

Før fjernelse af en enhed fra MDM-håndtering (f.eks. ved gentildeling af en enhed eller afslutning af en medarbejders kontrakt), tildel en opsætning med `lock_type` opsat til `unlock`. Appen forbliver ellers låst, efter at opsætningen er fjernet, og brugeren vil ikke kunne tilgå appen.

:::

### Låseprioritet

En MDM-lås har forrang for en lås, opsat i appens indstillinger af brugeren. Kommandoen `unlock` fjerner kun MDM-låsen og påvirker ikke en lås opsat af brugeren.

## Håndteret tilstand

Appen går automatisk i håndteret tilstand, når MDM-systemet leverer mindst én opsætningsparameter. I denne tilstand har MDM-indstillinger altid forrang for brugerpræferencer: Alle parametre opsat via MDM kan ikke ændres af brugeren, mens parametre, som ikke er defineret af MDM, forbliver redigerbare.

Når MDM-opsætningen opdateres, anvendes alle ændringer automatisk. Fjerner MDM-systemet alle opsætningsparametre på én gang, afslutter appen håndteret tilstand, og tidligere låste indstillinger tilgængeliggøres igen — undtagen App-låsen, der vedvarer, indtil `lock_type` opsættes til `unlock` via MDM, eller appen geninstalleres.

## Opsætningsopdateringer

Appen modtager automatisk notifikationer om opsætningsændringer, og enhver opdatering leveret af EMM-systemet anvendes straks efter modtagelsen. Der kan, afhængigt af EMM-udbyderen, være en forsinkelse, inden opsætningen når enheden. Ingen app-genstart kræves for effektuering af ændringerne.

## Opsætning af enheder til altid at benytte AdGuard DNS

Med MDM kan enheder opsættes, så DNS-beskyttelse **altid er slået til**. Brugere kan ikke ændre DNS-indstillinger eller omgå beskyttelsen.

:::caution

For at forhindre brugere i at slå DNS-indstillinger fra på deres enhed skal selve AdGuard DNS-appen også låses via MDM.

:::

### Android

Ved opsætning via MDM, indstil `com.adguard.dnsclient` til `Always-on` og tilføj `Lockdown`, så brugeren ikke kan fjerne VPN-profilen fra enhedsindstillingerne.

### iOS

På iOS bruger AdGuard DNS en DNS-proxy til at håndhæve DNS-politikker og forblive **altid slået til** på overvågede enheder. For at aktivere dette, opret en `mobileconfig` til enheden og distribuér den via MDM. Benyt `doh_dnsproxy`, `dot_dnsproxy` eller `doq_dnsproxy` som MAC'ens `dns_protocol`-parameter.

:::important

Denne metode kan også anvendes til ikke-overvågede enheder, såsom personlige enheder, som har fået adgang til virksomhedens ressourcer og apps. Brugere kan dog åbne Systemindstillinger og skifte til en anden tilstand. På disse enheder er DNS-proxy ikke **altid slået til**; men fungerer som en valgfri, separat tilstand.

:::

En minimal profil består af et topniveauindhold med et enkelt indlejret indhold:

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

#### Udfyldelse af topniveauindholdet

| Nøgle                   | Streng                                            | Beskrivelse                                                                                                                                                                           |
| ----------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PayloadType**         | `Configuration`                                   | Definerer en opsætningsprofil. Undlad at ændre.                                                                                                       |
| **PayloadVersion**      | `1`                                               | Indholdssystemversion.                                                                                                                                                |
| **PayloadUUID**         | `5D81E5F2-6CF4-4E1F-8F55-7D7ED1B07B28`            | Unik UUID til denne profil. Generér en ny for hver profilinstans.                                                                                     |
| **PayloadIdentifier**   | `com.adguard.ios.adguard-dns.mdmprofile.dnsproxy` | Unik ID i MDM/enhed, der kan tilpasses. Skal være unik pr. enhed/MDM, så profilen kan opdateres eller erstattes med den samme profil. |
| **PayloadDisplayName**  | `AdGuard DNS DNSProxy`                            | Navn vist for brugeren i Indstillinger og for admin'en i MDM.                                                                                                         |
| **PayloadOrganization** | `AdGuard`                                         | Navnet på organisationen, der udstedte opsætningen.                                                                                                                   |
| **PayloadContent**      |                                                   | Har indlejrede indhold; hver definerer en politik eller indstilling.                                                                                                  |

#### Udfyldelse af det indlejrede indhold

| Nøgle                        | Streng                                         | Beskrivelse                                                                                                                                                                                                                                                      |
| ---------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PayloadType**              | `com.apple.dnsProxy.managed`                   | Aktiverer DNS-proxy via Netværksudvidelse. Undlad at ændre.                                                                                                                                                                      |
| **PayloadVersion**           | `1`                                            | Indholdssystemversion.                                                                                                                                                                                                                           |
| **PayloadIdentifier**        | `com.adguard.ios.adguard-dns.payload.dnsproxy` | Unik ID for dette indhold i profilen.                                                                                                                                                                                                            |
| **PayloadUUID**              | `2B8E8B67-0E66-4F3C-8FE6-1B6D6BB6D931`         | Unik UUID for dette indhold.                                                                                                                                                                                                                     |
| **PayloadDisplayName**       | `AdGuard DNS DNSProxy`                         | Dette er navnet, der vises for denne specifikke del af profilen. Det kan være det samme som `PayloadUUID`, eller ikke. Navnet vises for brugeren under Indstillinger → Generelt → VPN og Enhedshåndtering → DNS. |
| **AppBundleIdentifier**      | `com.adguard.ios.adguard-dns`                  | Pakke-ID for container-appen ansvarlig for Netværksudvidelsen. Undlad at ændre.                                                                                                                                                  |
| **ProviderBundleIdentifier** | `com.adguard.ios.adguard-dns.dnsproxy`         | Pakke-ID for DNS-proxyudbyderen i appen. Undlad at ændre.                                                                                                                                                                        |
| **ProviderConfiguration**    | `{ }`                                          | Opsætningsordbog overført af iOS til udvidelsen. Tom, da alle indstillinger kommer fra hoved-appen.                                                                                                                              |

**Efter profilinstallationen, sørg for at logge ind på AdGuard DNS-appen og aktivere beskyttelse.** Derefter starter Netværksudvidelsen med DNS-proxy automatisk.
