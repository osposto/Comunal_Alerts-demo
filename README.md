<div align="center">

# Comunal_Alerts — Self-Hosted Mobile Alerts & Broadcast System

**Direct, audible mobile alerts for municipalities, public agencies, and organizations — 100% white-label, zero per-message fees, and privacy-first.**

🇬🇧 **English** | [🇪🇸 Español](./README.es.md)

[![Brochure EN](https://img.shields.io/badge/Brochure-English-0B5ED7?style=for-the-badge)](./docs/BROCHURE.en.md)
[![Folleto ES](https://img.shields.io/badge/Folleto-Espa%C3%B1ol-198754?style=for-the-badge)](./docs/FOLLETO.es.md)
[![Platform](https://img.shields.io/badge/Platform-Android%20%2B%20Web-334155?style=for-the-badge)](#high-level-architecture)
[![Showcase](https://img.shields.io/badge/Repo-Product%20Showcase-6366F1?style=for-the-badge)](#about-this-repository)

</div>

---

## About This Repository

This is a **public showcase repository** presenting the architecture overview, capabilities, and commercial brochure of **Comunal_Alerts**. The full source code is kept private to protect intellectual property and client deployments.

> Looking for a concise, client-ready summary? Open the **[English Brochure (Markdown)](./docs/BROCHURE.en.md)** or the **[Printable One-Pager (HTML → PDF)](./docs/brochure-en.html)**.

---

## The Problem

When a municipality, emergency service, cooperative, or organization needs to reach thousands of people immediately (utility outages, weather alerts, schedule changes, urgent notices), common channels fall short:

- **Social media** relies on algorithms that hide posts from most followers.
- **Messaging channels** arrive muted by default and buried in secondary tabs.
- **Mass SMS** scales poorly with high per-message costs and outdated phone lists.
- **Third-party SaaS tools** lock organizations into recurring foreign-currency subscriptions and third-party data ownership.

## The Solution

**Comunal_Alerts** is a **turnkey, self-hosted broadcast platform** made of two tightly integrated components:

1. **Web Administration Panel:** A secure, role-based dashboard where authorized operators compose and publish an alert to thousands of phones in under 30 seconds.
2. **Native Android App (White-Label):** A lightweight mobile app branded for each organization that delivers differentiated audible alerts straight to the lock screen—without user accounts, logins, or personal data collection.

---

## Key Capabilities

| Area | Highlights |
| :--- | :--- |
| **Differentiated Audible Alerts** | Two priority tiers (**Normal** and **High**) with distinct custom sounds, vibration patterns, and immediate visibility—even when the app is closed. |
| **Zero-Friction Adoption** | Citizens simply install the app and start receiving alerts. No registration, no phone numbers, and no personal data required. |
| **Broad Device Compatibility** | Built natively to stay fast and lightweight on entry-level and older Android phones (from Android 6.0 onward). |
| **Always-Available History** | Users can review recent alerts at any time, including local offline fallback when mobile signal is temporarily unavailable. |
| **Secure Operations** | Role separation (**Administrator** vs. **Operator**), mandatory **2FA** authentication, send confirmation, duplicate-send protection, and delivery status tracking. |
| **Dynamic White-Labeling** | Custom app icon, colors, and alert tones per deployment, plus live organization-name updates from the web panel without rebuilding the app. |
| **Predictable Cost at Scale** | Broadcasting to 100 or 50,000 devices incurs no per-message charges—hosted directly under the organization's own control. |

---

## High-Level Architecture

The platform follows a simple, self-contained design that keeps operational overhead low while ensuring instant delivery at scale:

```mermaid
flowchart LR
    Admin["Web Admin Panel<br/>(Roles + Mandatory 2FA)"]
    Server["Self-Hosted Server<br/>(Web App + Local Storage)"]
    Push["Cloud Push Service<br/>(Topic Broadcast)"]
    Mobile["Native Android App<br/>(Thousands of Devices)"]

    Admin -->|"1. Compose & confirm alert"| Server
    Server -->|"2. Dispatch broadcast"| Push
    Push -->|"3. Instant audible alert"| Mobile
    Mobile -. "4. Sync alert history & branding" .-> Server
```

### Operational Flow (Under 30 Seconds)

```mermaid
flowchart LR
    A["1. Compose Alert<br/>Title, body & priority"] --> B["2. Confirm & Log<br/>Safeguards & audit trail"]
    B --> C["3. Mass Broadcast<br/>Single topic dispatch"]
    C --> D["4. Instant Notice<br/>Sound, vibration & screen alert"]
    D --> E["5. Re-read Anytime<br/>In-app history & offline cache"]
```

### Technology Overview (High Level)

- **Mobile Client:** Native Android application (Kotlin) designed for minimal memory footprint and wide version compatibility.
- **Web Panel & Backend:** Lightweight Node.js web server with self-contained local database storage and hardened session + 2FA security.
- **Push Delivery:** Topic-based mobile push messaging for zero-cost, one-to-many broadcast delivery.
- **Deployment Model:** Self-hosted Linux/HTTPS infrastructure with white-label build customization per organization.

---

## Visual Preview (Screenshots)

> *Note: Placeholder graphics are shown below until final screenshots are added to [`assets/screenshots/`](./assets/screenshots/). See the [screenshot checklist](./assets/screenshots/README.md).*

### Web Administration Panel

| Alert Composer & History | Security, Roles & Entity Configuration |
| :---: | :---: |
| ![Web Admin Panel - Alert Composer](assets/screenshots/01-panel-envio.png) | ![Web Admin Panel - Users & Configuration](assets/screenshots/02-panel-seguridad-usuarios.png) |
| *Fast alert publishing with priority levels and live delivery log* | *Mandatory 2FA, operator management, and live branding settings* |

### Native Android Application

| Real-Time Alert on Screen | Latest Alert (Home Screen) | Alert History & Detail |
| :---: | :---: | :---: |
| ![Android - Real-time Alert](assets/screenshots/03-app-alerta-pantalla.png) | ![Android - Latest Alert](assets/screenshots/04-app-ultimo-aviso.png) | ![Android - Alert History](assets/screenshots/05-app-historial.png) |
| *Immediate audible & visual notice* | *Active status & latest announcement* | *Full list with priority badges* |

---

## Commercial Brochure & Materials

- **Markdown Brochure (GitHub-friendly):** [docs/BROCHURE.en.md](./docs/BROCHURE.en.md) | [docs/FOLLETO.es.md](./docs/FOLLETO.es.md)
- **Printable Brochure (HTML ready for PDF export):** [docs/brochure-en.html](./docs/brochure-en.html) | [docs/folleto-es.html](./docs/folleto-es.html)

---

## Contact & Inquiries

Interested in a live demonstration, custom white-label deployment, or technical collaboration?

- **Developer:** Orlando
- **WhatsApp:** [+54 381 472-0355](https://wa.me/543814720355)
- **Email:** [info@mastercode.net.ar](mailto:info@mastercode.net.ar)
- **GitHub:** [github.com/osposto](https://github.com/osposto)

---

<div align="center">
<sub>© 2026 Orlando — Public Showcase Repository. Source code is proprietary and available for live review upon request.</sub>
</div>
