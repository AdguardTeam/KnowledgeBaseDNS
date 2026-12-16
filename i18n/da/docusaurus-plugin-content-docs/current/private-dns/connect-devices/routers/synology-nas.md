---
title: Synology NAS
sidebar_position: 9
---

En Synology NAS kører DSM (DiskStation Manager), et webbaseret OS, der bruges til at håndtere enheden med, inkl. dens netværksindstillinger. Den kan fjernhåndteres, og AdGuard DNS kan opsættes direkte på NAS'en.

## Brug DSM-kontrolpanelet

Følg denne vejledning, hvis en Synology NAS'en ikke understøtter opsætning af DNS-over-HTTPS eller DNS-over-TLS:

1. Åbn DSM-kontrolpanelet. Det kan tilgås via en webbrowser på NAS'ens IP-adresse, f.eks. `http://192.168.1.1:5000` eller `https://192.168.1.1:5001`.
2. Angiv administratorbrugernavn og -adgangskode til NAS'en.
3. Åbn _Kontrolpanel_ eller _Netværk_.
4. Under _DNS-server_, vælg _Opsæt DNS-server manuelt_.
5. Indtast i felterne _Foretrukken DNS-server_ og _Alternativ DNS-server_ de adresser, som skal bruges, f.eks. `94.140.14.49` og `94.140.14.59`, eller `2a10:50c0:0:0:0:0:ded:ff` og `2a10:50c0:0:0:0:0:dad:ff` for IPv6.
6. Klik på _Anvend_.
7. Link IP'en (eller den dedikerede IP, hvis man har et Team-abonnement).

- [Dedikerede IP'er](/private-dns/connect-devices/other-options/dedicated-ip.md)
- [Linkede IP'er](private-dns/connect-devices/other-options/linked-ip.md)
