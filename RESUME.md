# Muhammad Ahkam

**Senior Software Engineer · AI Developer · MCP & Agentic Tooling**
Karachi, Pakistan · [email@example.com](mailto:email@example.com) · [+92-XXX-XXXXXXX](tel:+92XXXXXXXXXX) · [linkedin.com/in/your-handle](https://linkedin.com/in/your-handle) · [github.com/your-handle](https://github.com/your-handle)

---

## Summary

Senior Software Engineer with **7+ years** of experience shipping production mobile apps used by **millions of users**, now focused on **AI developer tooling and Model Context Protocol (MCP) apps**. Built a custom **Figma-to-Jetpack Compose MCP server** that generates production UI code from design files, and leads a team of 5 engineers. Strong background in SDK architecture, payment infrastructure (RAAST QR, NFC/SoftPOS), and Clean Architecture. Master's from **IBA Karachi** with a thesis in AI and computer vision.

---

## Core Skills

| Area | Technologies |
|---|---|
| **AI & Agentic Dev** | Model Context Protocol (MCP) servers & apps, LLM tool design, LangChain, RAG, Cursor IDE rules (`.mdc`), prompt engineering |
| **Languages** | Kotlin, TypeScript, Java, Python |
| **Android** | Jetpack Compose, Coroutines/Flow, Navigation, Room, WorkManager, ExoPlayer/Media3, Clean Architecture, MVVM |
| **SDK & Payments** | Zero-code-change SDK design, RAAST QR, NFC / SoftPOS (Tap-to-Phone), Play Integrity API |
| **Cloud & Services** | Firebase (FCM v1, Crashlytics, Analytics), OAuth 2.0, REST APIs, WebRTC |
| **Data & BI** | Power BI, computer vision (academic research) |
| **Practices** | Code review, team leadership, VAPT remediation, Play Store release management |

---

## Experience

### Senior Software Engineer / Team Lead — Golootlo
*Karachi · YYYY – Present*

- Lead a team of **5 engineers** on Golootlo, a large-scale consumer Android app with **millions of downloads**.
- Architected a production **FCM push notification system** with dynamic custom-audio download and playback, handling killed-state edge cases via WorkManager and dedicated notification channels.
- Built **PUSHCAST**, an internal tool for topic-based notifications, with OAuth 2.0 token generation for the FCM v1 API.
- Built **InAppPopupsV2**, a dynamic promotional pop-up engine (carousel and sequential types) for in-store, delivery and e-commerce verticals.
- Resolved **Play Integrity API** failures caused by app-signing certificate mismatches between local APKs and Play-distributed AABs, using a build-type Gradle flag.
- Implemented a video splash screen with ExoPlayer/Media3 and first-frame gating to remove visual flash artifacts.
- Authored the engineering response to a **VAPT security audit**, defending NDK-secured configuration as an auditor-defensible design.
- Built the **PayPak Hope** app for **1LINK** from scratch.
- Delivered payment features including **RAAST QR** and **NFC-based payments**, and integrated two **SoftPOS (Tap-to-Phone)** SDKs.

### Earlier Roles
*Company — Title · YYYY – YYYY*

- _Add prior positions here._

---

## AI & MCP Projects

### figma-compose-mcp — Figma-to-Compose MCP Server
*TypeScript · MCP · Figma API*
- Built an **MCP server** that reads Figma files and **generates Jetpack Compose screen composables** for an AI coding agent.
- Automates extraction of **design tokens**, **SVG asset export**, and **font downloads**, cutting manual design-to-code handoff.
- Used in production on the Alpha College ERP app.

### AI-Assisted Engineering Rule System
*Cursor IDE · `.mdc` rules*
- Wrote a full set of agent rule files covering engineering standards, design system, navigation, networking, modules, API contracts, screen generation and component reuse, adapted from iOS equivalents, so AI agents produce consistent, architecture-compliant code.

### MCP Apps & Agent Engineering *(in progress)*
- Building interactive **MCP Apps** and agent workflows; studying agent architecture toward a **Forward Deployed Engineer** skill set.

---

## Selected Engineering Projects

### Alpha — Educational ERP App (Alpha Education Network)
*Kotlin · Jetpack Compose · Clean Architecture*
- Compose-based ERP serving **four user roles** with role-based theming.
- Notification deep linking for cold and warm starts, coroutine-based search with job cancellation, and a nested-navigation payment flow.

### Zero-Code-Change Android SDK
*Kotlin · Room · WorkManager*
- SDK that integrates into host apps with **zero code changes**, using ContentProvider auto-initialization and ActivityLifecycleCallbacks.

---

## Education

**Master's degree** — Institute of Business Administration (IBA), Karachi
*Thesis: AI and Computer Vision*

**Bachelor's degree** — Sir Syed University of Engineering & Technology, Karachi

---

## Leadership

- Team Lead for 5 engineers: sprint planning, code review, mentoring and release ownership.
- Translates business requirements into scalable architecture across mobile, payments and AI tooling.
