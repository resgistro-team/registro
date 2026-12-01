# Registro MCP Server: Technical Report

**Kwabena Adu Adjei** · COSC 482W Honors Contract · December 2026

Source: [github.com/resgistro-team/registro/tree/main/registro_mcp](https://github.com/resgistro-team/registro/tree/main/registro_mcp)
Live server: `https://registro-mcp.vercel.app/mcp`

## 1. Summary

Registro is my COSC 482W team's event platform (https://registro.world). People find events, register, and keep track of what they're going to. For my honors contract I built, on my own, a **Model Context Protocol (MCP) server** for Registro. It lets AI assistants such as Claude and ChatGPT use Registro directly. A person can say "find me a tech event this week and register me for it", and the assistant searches, shows the options, and saves their spot, signed in as that person.

The server is deployed, connected to the live Registro API, and works from both Claude and ChatGPT. It offers the five tools in my proposal, plus one more (cancel a registration). It covers them with 14 automated tests. The same server also powers "Ask Registro", the chat assistant on the Registro website.

## 2. Goal and scope

The proposal committed to five tools. All five are delivered, plus one addition:

| Proposal | Tool | Status |
|---|---|---|
| Search events | `search_events` | Delivered |
| Get event details | `get_event_details` | Delivered |
| View upcoming events | `list_upcoming_events` | Delivered |
| View my registered events | `list_my_events` | Delivered |
| Register for an event | `register_for_event` | Delivered |
| (Not in the proposal) | `cancel_registration` | Added, so a registration made by mistake can be undone the same way it was made |

The proposal also required me to handle authentication and permissions, test the integration, document the architecture, and demo it in an MCP-compatible assistant. Sections 5 to 7 cover these, and the demo video shows it working in ChatGPT.

## 3. Architecture

```mermaid
flowchart LR
    A[AI assistant<br/>Claude · ChatGPT] -- MCP over HTTPS --> M[Registro MCP server]
    M -- REST + the person's token --> API[Registro API]
    API --> DB[(Postgres)]
    A -. OAuth 2.1 sign-in .-> S[Supabase Auth]
    S -. consent screen .-> W[registro.world/oauth/consent]
    M -. verifies tokens .-> S
    API -. verifies tokens .-> S
```

**The main decision: the MCP server is a thin adapter.** It has no database access, holds no data, and has no admin keys. Every tool calls the existing Registro API, the same one the website uses, with the signed-in person's own token. I chose this over querying the database directly for three reasons:

- **One set of rules.** The API already enforces capacity limits, double registration, unpublished drafts and events that have already started. An assistant can't do anything the website wouldn't let the person do.
- **Least privilege.** The server's configuration contains only public values. If it leaked, it would expose nothing.
- **No drift.** When my teammates change a rule in the API, the assistant follows it automatically.

The cost is one extra network hop per tool call. For a conversational interface, that is not noticeable.

## 4. Implementation

The server is written in Python with the official MCP SDK (`mcp` 2.x) and `httpx`. It is about 360 lines across three files:

| File | Role |
|---|---|
| `server.py` | Declares the server and its six tools, and builds the hosted HTTP app |
| `auth.py` | Verifies sign-in tokens with Supabase |
| `registro_api.py` | Calls the Registro API and turns its error codes into plain sentences |

**How a tool is defined.** In the SDK, a tool is a typed, async Python function. The function's name becomes the tool name. Its docstring becomes the description the model reads to decide when to use it. Its type hints become a JSON Schema for its inputs. For example, `when: Literal["today", "this_week", "upcoming"]` becomes a fixed list of choices, and `days: int` with `ge=1, le=60` becomes a bounded number. Invalid input is rejected before any of my code runs.

**Design choices in the tools:**

- **Summaries, not database rows.** Each event is cut down to what a conversation needs: title, category, start and end, location, spots left, how many are going, and a link. Less text means fewer mistakes by the model, and no internal fields (such as organizer IDs) reach the chat.
- **Behaviour hints.** Each tool declares MCP `ToolAnnotations`. Read tools are marked read-only; `register_for_event` is marked as a non-destructive write; `cancel_registration` is marked destructive. Assistants use these hints to decide when to ask the person for approval.
- **Confirm before acting.** The server's instructions and the write tools' descriptions tell the model to confirm the exact event (title and time) before registering or cancelling.
- **Errors as sentences.** API error codes such as `EVENT_FULL` or `ALREADY_REGISTERED` become sentences ("That event is full. There are no spots left."). The assistant can relay them instead of guessing what went wrong.
- **Time zones.** The API stores times in UTC. The server says so in its instructions and asks the model to convert to the person's local time when it answers.

**Transports.** Hosted, the server uses MCP's Streamable HTTP transport in **stateless** mode with JSON responses. Vercel may answer each request from a fresh serverless instance, so no session state can live in memory. The server only accepts requests addressed to its own host, which guards against DNS-rebinding attacks. Locally, `python server.py` runs over stdio for the MCP Inspector and Claude Desktop.

## 5. Authentication and permissions

Registering has to happen **as the person**, so the assistant needs that person's sign-in. The MCP specification uses **OAuth 2.1**. The MCP server is a *resource server*, and a separate *authorization server* signs people in and issues tokens.

Registro already signs people in with Supabase Auth, and Supabase can act as an OAuth 2.1 authorization server. So I didn't need a second account system: assistants sign in as existing Registro users.

```mermaid
sequenceDiagram
    actor P as Person
    participant A as Assistant
    participant M as MCP server
    participant S as Supabase Auth
    participant W as registro.world
    participant API as Registro API

    A->>M: call a tool (no token)
    M-->>A: 401 + where to sign in
    A->>S: discover endpoints, register as a client
    A->>P: open the sign-in page
    P->>W: sign in, then "Let ChatGPT use Registro?" → Allow
    W->>S: approve the request
    S-->>A: authorization code → access token (PKCE)
    A->>M: call a tool + Bearer token
    M->>S: is this token valid?
    M->>API: same request + same token
    API->>S: verifies it again
    API-->>M: result
    M-->>A: summary
```

What I built for each part:

- **MCP server.** A call without a valid token gets `401` with a `WWW-Authenticate` header. The header points to the server's protected-resource metadata (`/.well-known/oauth-protected-resource/mcp`), which names Supabase as the authorization server. Before any tool runs, `SupabaseTokenVerifier` asks Supabase whether the token belongs to a real, signed-in user. The answer is cached for 60 seconds, so a conversation doesn't re-check on every call but a sign-out still takes effect quickly.
- **Supabase configuration.** I turned on Supabase's OAuth 2.1 server, pointed its authorization path at Registro's consent screen, enabled dynamic client registration (so Claude and ChatGPT can register themselves), and restricted redirects to Registro's own domains. Supabase handles discovery, the authorization-code flow with PKCE, and refresh tokens.
- **Consent screen.** This is a new page on the website at `/oauth/consent`. It requires the person to be signed in. It shows which assistant is asking, lists what it will be able to do, and shows where it will return to. It then records **Allow** or **Don't allow**. The route that records the decision refuses cross-site requests, so another website can't approve on someone's behalf.
- **Defence in depth.** The Registro API verifies the token again on every request, so it never relies on the MCP server's check alone.

**Permissions** follow from the person's own account. A person can only see their own registrations and register themselves. Personal tools called without sign-in return "You need to sign in to Registro for this" instead of failing silently.

## 6. Testing

### Automated tests

`pytest` runs **14 tests, all passing** (last run 1 December 2026, 2.5 s). They never touch real services: the Registro API and Supabase are replaced with fake HTTP transports (`httpx.MockTransport`).

**Tool tests (9)** drive the server through a real MCP client in the same process:
- the server offers the proposal's tools, with the right read and write hints;
- search passes its filters to the API and returns summaries;
- an unknown time window is rejected by the input schema;
- event details include the description;
- personal tools ask for sign-in first;
- registering forwards the signed-in person's token;
- a full event produces a plain explanation, not a crash;
- My events hides past events unless asked;
- an unreachable API produces a plain answer.

**Hosted sign-in tests (5)** run the HTTP app:
- the server tells assistants where to sign in (protected-resource metadata);
- a call without a token is refused;
- a token Supabase rejects is refused;
- a signed-in call reaches the API as that person;
- a request for another host is refused.

### End-to-end tests with real assistants

- **Claude.** I added the server as a custom connector, signed in through the consent screen, and called the tools from Claude. They returned the live upcoming events from registro.world.
- **ChatGPT.** I added it as a custom MCP server and signed in through the consent screen. Then I ran the demo:
  - ChatGPT searched this week's events and recommended some;
  - it showed one event's details, including spots left;
  - it registered me for Open Mic Night, and its spots went from 80 to 79;
  - it listed my registrations;
  - the event appeared under My events on registro.world.

  Before running `register_for_event`, ChatGPT stopped and asked me to approve it; the read tools ran without asking. That is the read and write hints at work. All of this is in the demo video.
- **Ask Registro.** The chat on the Registro website uses this server as its toolset. Its backend lists the MCP server's tools, gives them to the model, and calls them with the signed-in visitor's token. So every Ask Registro conversation also exercises the MCP server. Its backend has 15 tests of its own, all passing.

## 7. Deployment

The server runs on Vercel as its own project, `registro-mcp`, next to the team's API (`registro-api`) and website (`registro`). It is configured with four environment variables:
- its public URL;
- the Supabase project URL;
- the Supabase publishable key (a public value);
- the API URL.

Python projects on Vercel need an explicit `"framework": "fastapi"` setting to serve an ASGI app, which the server's `vercel.json` provides. The README has step-by-step setup for local development, hosting, and connecting Claude or ChatGPT.

## 8. Limits and future work

- **Token audience.** Supabase issues tokens to Registro users in general (`aud: authenticated`), not to this server specifically. So the server checks *who* the person is rather than *which server* the token was meant for. A Supabase custom access-token hook could bind tokens to the MCP server's URL.
- **Search quality.** Search uses the API's keyword match. A request like "something fun with music" depends on the model choosing good keywords and categories. Semantic search in the API would help every client, not just assistants.
- **Rate limiting.** There is none at the MCP layer yet. Supabase's and the hosting platform's limits apply.
- **Dynamic client registration** is open so that any assistant can connect. For a production launch I would review registered clients or restrict registration.

## 9. What I learned

- **Writing for a model.** Docstrings and parameter descriptions are effectively the user interface. For example, broad requests ("anything fun this weekend?") found nothing through keyword search until the instructions told the model to also look at what's upcoming.
- **OAuth from the resource-server side.** By reusing the team's existing identity provider as the authorization server, the whole sign-in feature came down to configuration, one token verifier, and one consent page.
- **Thin adapters.** Building on the team's API, rather than around it, kept my individual work separate from the team project. It also meant every rule my teammates wrote applies to assistants for free.

## Deliverables

| Deliverable | Where |
|---|---|
| Source code | `registro_mcp/` in https://github.com/resgistro-team/registro, plus the consent screen in `frontend/src/app/(auth)/oauth/` |
| Technical report | This document (`registro_mcp/REPORT.md`) |
| Demo video | Submitted alongside this report |
| README | `registro_mcp/README.md`: setup, the tools, hosting, and connecting an assistant |
| Architecture notes | `registro_mcp/ARCHITECTURE.md` |
