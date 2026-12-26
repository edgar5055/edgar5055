# Edgar Arakelyan

**Senior Software Engineer · AI Engineering & Agent Orchestration**

Yerevan, Armenia (UTC+4) · Available for remote B2B contracts · [LinkedIn](https://www.linkedin.com/in/edgar-arakelyan-ios) · [Email](mailto:edgar.araqelyan505@gmail.com)

I build software for workforce management and banking. Over the past 5+ years, I’ve worked on everything from offline sync on mobile devices to shared infrastructure for eight banking and lending apps serving **50,000+ users**.

At **InConceptLabs**, I’m integrating an AI agent into MobiClocks so people can ask questions about their workforce and carry out tasks in plain language.

## Selected projects

### [Postmelio](https://postmelio.com) · Social media management

I built the React and TypeScript app, the admin interface, and the Kotlin/Ktor backend. Postmelio uses Gemini and OpenRouter to generate content in a structured format and supports automated scheduling across social platforms. I also wrote seven agent skills for the repository, covering areas such as authentication, database changes, and validation.

### ioTest · Developer tools

I built a TypeScript CLI that uses Claude to investigate failures and audit tests. It combines coverage reports with mutation testing to answer a practical question — if the code changes in a way that introduces a bug, will the tests catch it?

### Mafia · Real-time multiplayer

I built a Flutter client and a NestJS backend with Socket.IO for game events and LiveKit for voice chat. I wrote integration tests for state changes and reconnects so players can rejoin a session after losing their connection.

## Production engineering

- **Location tracking** — At InConceptLabs, I profiled Core Location and background tasks, reducing GPS noise by **50–70%** and background battery use by **10–20%**.
- **On-device verification** — I built facial verification and liveness detection with TensorFlow Lite and reused camera buffers to reduce memory use.
- **Offline sync** — I used Realm and Swift actors to keep concurrent updates consistent when connectivity drops.
- **Banking infrastructure** — At Armsoft, I designed a shared networking framework for token management, request signing, Keychain storage, and API errors. Migrating legacy networking code to Swift structured concurrency resolved the threading crashes we had observed.

## How I work with agents

I use Codex and Claude Code daily. I give an orchestrator agent the repository context and use specialized subagents for focused tasks such as debugging, implementation, and review. I configure skills, custom commands, and Model Context Protocol (MCP) integrations, then check the changes through code review and automated tests.

## Tools I use

| Area | Technologies |
| --- | --- |
| AI | Codex, Claude Code, MCP, Gemini, OpenRouter, TensorFlow Lite |
| Web & backend | TypeScript, React, Node.js, NestJS, Kotlin, Ktor, PostgreSQL, Prisma |
| Mobile | Swift, SwiftUI, UIKit, Kotlin Multiplatform, Compose Multiplatform, Dart, Flutter, Firebase |
| Testing & delivery | Playwright, Vitest, XCTest, Docker, GitHub Actions, Xcode Cloud |
