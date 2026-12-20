# Portal

**Cross-platform file and clipboard sharing for personal devices.**

Portal is a product and engineering project that explores how people can move everyday files, text and screenshots between their own devices with fewer steps.

## The product

- Share files directly from one device to another on the same network.
- Discover nearby devices and choose recipients before sending.
- Use a desktop drop target, keyboard shortcuts and mobile sharing flows.
- Review transfer progress and local history, and retry failed transfers.

Portal supports a direct local-network workflow and can use existing mesh VPN connectivity when devices are on different networks.

## Engineering

| Component | Approach |
| --- | --- |
| Windows client | Native WinUI 3 and .NET |
| Cross-platform client | Flutter, targeting macOS, Android and iOS |
| Discovery | LAN and mDNS, with QR-based pairing flows |
| Transfer | Peer-to-peer TCP protocol with progress and acknowledgement |
| Reliability | Per-recipient outcomes, retry handling and persistent transfer history |

Development and testing have focused on stable device identities, recovery after network changes, background receiving on Android, and large-file transfer reliability.

## Project status

Desktop and mobile prototypes have been developed. The [live website](https://prtl.pro/) includes an [interactive visual demonstration](https://prtl.pro/warp-demo.html) of the transfer flow. Application downloads are currently unavailable.

The [alternate website address](https://portal.193.124.35.77.sslip.io/) is available while DNS caches refresh.
