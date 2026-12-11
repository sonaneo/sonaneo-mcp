# Sonaneo

**Calls businesses for you.**

Sonaneo places phone calls to businesses on your behalf: book a table, ask for a quote, request an appointment or
follow up on an order. Tell your assistant what you need; before each call it confirms with you the number, the goal
and what it may share. By default, Sonaneo's voice agent introduces itself as an AI calling on your behalf and says
the call is transcribed (and that it is recorded, when it is recorded); from ChatGPT, Claude and other agent
directories it always does. It can ask you questions during the call. When it ends you get a summary, the agreements,
next steps and the transcript. Sonaneo only calls businesses: no telemarketing and no calls to private individuals.
Availability depends on the country, and some numbers can't be called (for example, mobile lines in the US).

This repository only holds public metadata so agents and directories can find Sonaneo. There is no code here.

## Connect

| Server | URL | What it does |
|---|---|---|
| `com.sonaneo/cuenta` | `https://sonaneo.com/mcp/cuenta` | Your account: prepare and place calls, follow them, answer the voice agent. Sign in with OAuth. |
| `com.sonaneo/sonaneo` | `https://sonaneo.com/mcp` | Public info about Sonaneo and account signup from your agent. |

Both are remote MCP servers over streamable HTTP. Their `server.json` files are in [`cuenta/`](cuenta/server.json) and
[`sonaneo/`](sonaneo/server.json).

## Example prompts

- Call the restaurant and book a table for 4 this Friday at 8:30 pm.
- Ask the garage how much an oil change costs and when they can take my car.
- What will the clinic probably ask me before booking an appointment?
- Is my Sonaneo account ready to make calls?

## Links

- Documentation: https://sonaneo.com/en/docs/mcp
- Account: https://sonaneo.com/en/docs/cuenta
- Support: https://sonaneo.com/en/docs/soporte · hello@sonaneo.com
- Privacy: https://sonaneo.com/en/privacy
- Terms: https://sonaneo.com/en/terms

---

Sonaneo is made by Apphive, Inc. Español: https://sonaneo.com/es/docs/mcp
