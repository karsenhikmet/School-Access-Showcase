[![Okul Giriş · One card, different readers](assets/kapak.jpg)](https://www.hikmetkarsen.com/en/projects/okul)

[Türkçe](README.md)　·　[Engineering notes ↗](https://www.hikmetkarsen.com/en/projects/okul)　·　[Hikmet Karsen](https://github.com/karsenhikmet)

# One card, different readers

This school entry system is being developed to connect gate devices with a school dashboard. Principals, security staff and administrators have distinct permissions.

**Node.js · PostgreSQL · TypeScript**

## Why can two readers report different numbers?

One reader may report a decimal number while another reverses the byte order. The system uses the configured format for each reader and preserves leading zeros when producing a common identifier. A card can then be matched consistently across devices.

## System design

```mermaid
flowchart TD
    A["Card reader"] -.-> B["Gate application"] -.-> C["Node.js server"]
    C --> D[("School records")]
    C -.-> E["Authorized dashboard"]
```

Dotted arrows show planned or under-review connections. During a network outage, the design calls for buffering entries at the gate and marking the absence list as provisional until records arrive.

## Project status

School isolation, roles, two-step authentication infrastructure and card normalization are implemented. Sign-in screens and student search are under review. End-to-end use with a real reader, camera and entry records is planned.

*This repository documents the design. The application source is private.*

---

Other projects　·　[Ord](https://github.com/karsenhikmet/Ord-Showcase/blob/main/README.en.md) · [SeaPMS](https://github.com/karsenhikmet/SeaPMS-Showcase/blob/main/README.en.md)　·　[Contact](mailto:hikmet@hikmetkarsen.com)
