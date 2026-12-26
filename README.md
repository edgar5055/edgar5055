# Edgar Arakelyan

I’m a senior software engineer building mobile apps, web products, and tools for developers. One question drives much of my work with AI agents. **How can we tell when a code change actually works?**

## What I’m building

### ioTest · AI-assisted testing

A command-line tool that helps developers find gaps in their test suites. It pairs mutation testing with AI-assisted analysis to explain which changes slipped past the tests and where to look next.

For example, if changing `>=` to `>` leaves every test green, the suite may be missing a check at the boundary.

### [Postmelio](https://postmelio.com) · Social publishing

I built a workspace for drafting posts with AI and scheduling them across social platforms. The Kotlin backend uses structured model responses so the editor can work with predictable fields instead of parsing free-form text.

### Mafia · Real-time multiplayer

A multiplayer game with live voice chat. The part I find most interesting is what happens when a player drops offline mid-round. I use integration tests to check that a returning player rejoins the game with the correct state.

## How I work

I split tasks between AI agents for implementation, debugging, and review. I use repository-specific instructions and MCP integrations to give each agent the context it needs, then check the results with automated tests and code review.

On mobile, I work with **Swift**, **SwiftUI**, and **Flutter**. For web apps and services, I use **TypeScript**, **React**, **Kotlin**, **Ktor**, and **PostgreSQL**.

---

Working on developer tools, AI agents, or mobile systems? [Get in touch](mailto:edgar.araqelyan505@gmail.com).
