# ByteBack: AI-Powered Code Review Suite

ByteBack is a high-performance, serverless web application designed to provide automated, technically rigorous code reviews. Utilizing a Senior Software Engineer persona, the system analyzes code snippets for logic flaws, efficiency gaps, and maintainability issues, delivering structured feedback through an advanced Large Language Model (LLM) integration.

---

## Live Demo
**Interact with the Prototye:** [https://byte-back.vercel.app/]

---

## Technical Specifications

* **Framework:** Next.js 16 (App Router architecture)
* **Language:** TypeScript (Strict Type Checking)
* **Styling:** Tailwind CSS v4 (Utility-first CSS engine)
* **AI Engine:** Google Gemini SDK (Gemini 2.5 Flash / 2.0 Pro)
* **Markdown Parsing:** React-Markdown with custom horizontal overflow containment

---

## Architectural Features

### Zero-Trust BYOK (Bring-Your-Own-Key)
ByteBack is engineered with a client-side security model. To eliminate the risk of centralized API key leaks, the application stores user-provided Gemini API keys exclusively in the browser's `localStorage`. All inference requests are routed directly from the client to the Google Generative AI endpoints, ensuring 100% data privacy and zero server-side logging of credentials.

### Performance Optimization
The application leverages the Next.js 16 App Router for sub-second Largest Contentful Paint (LCP). By utilizing a purely functional frontend approach, ByteBack operates with zero backend latency and minimal client-side bundle sizes.

---

## How to Obtain Your Gemini API Key

To use ByteBack, you must provide your own API key. This ensures you maintain full control over your usage quotas and security. Follow these steps:

1.  **Visit Google AI Studio:** Navigate to [aistudio.google.com](https://aistudio.google.com/).
2.  **Sign In:** Log in with your standard Google/Gmail account.
3.  **Create API Key:** Click on the "Get API Key" button in the left-hand sidebar.
4.  **Copy Key:** Select "Create API key in new project" and copy the generated alphanumeric string.
5.  **Activate ByteBack:** Paste this key into the "API Settings" panel within the ByteBack interface and click "Save Key."

---


## Project Note

This application serves as a technical demonstration of modern full-stack patterns, focusing on secure Generative AI integration, type-safe architecture, and high-performance frontend delivery.

Developed by Jalisabanu Malik
Computer Science Student at Charusat University

<!--TRACKER_START-->
### Project snapshot

**Total commits:** 11

**Contributors:** Jalisa Malik (11)

**Languages:** TypeScript 78.2% · CSS 20.1% · JavaScript 1.7%

**Live demo:** https://byte-back.vercel.app

### Latest commits

| Commit | Message | Author | Date |
|---|---|---|---|
| [`14d9179`](https://github.com/jalisa2106/ByteBack/commit/14d91798ee58311a57c072776ffe6ddf4d2859e8) | ci: add README tracker | Jalisa Malik | 2026-12-27 |
| [`72bb229`](https://github.com/jalisa2106/ByteBack/commit/72bb2296915c67bf37e0aaae4f3dc96799f8c224) | minor fixes | Jalisa Malik | 2026-07-01 |
| [`26858e5`](https://github.com/jalisa2106/ByteBack/commit/26858e56f425e6633a456cb8711cecc1f1281899) | major updates in the ui, and some changes in the prompt | Jalisa Malik | 2026-07-01 |
| [`c4db9e0`](https://github.com/jalisa2106/ByteBack/commit/c4db9e0048dcd8112f529c8d3b53765db15fe00d) | Update README.md | jalisa2106 | 2026-06-14 |
| [`53e30b7`](https://github.com/jalisa2106/ByteBack/commit/53e30b720ad2107e1050f5047960d4e8eb992ee7) | updated readme.md | Jalisa Malik | 2026-04-05 |
| [`d1c5062`](https://github.com/jalisa2106/ByteBack/commit/d1c506242eb8d13fb750b34130460160d950919c) | updated layout.tsx | Jalisa Malik | 2026-04-05 |
| [`b65c6fd`](https://github.com/jalisa2106/ByteBack/commit/b65c6fdda69095ed28cffa69f9ad9e65a5c0f770) | updated Readme.md | Jalisa Malik | 2026-04-05 |
| [`1c9b587`](https://github.com/jalisa2106/ByteBack/commit/1c9b58744f872fe3abf268908f7e63b669a178fb) | changed the name of the app | Jalisa Malik | 2026-04-05 |
| [`77e739b`](https://github.com/jalisa2106/ByteBack/commit/77e739beb8d86a39e41c24d21e1dbb3882b353c5) | changes in output format and the prompt | Jalisa Malik | 2026-04-05 |
| [`0e23f1c`](https://github.com/jalisa2106/ByteBack/commit/0e23f1c3d6490bd503932606762dda946b105a2b) | initial commits | Jalisa Malik | 2026-04-05 |

<sub>Tracker last ran: 28 Dec 2026, 07:10 PM IST</sub>
<!--TRACKER_END-->
