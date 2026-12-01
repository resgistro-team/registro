# Honors Contract Final Report: Registro MCP Server

**To:** Professor Biswajit Panja, COSC 482W
**From:** Kwabena Adu Adjei
**Date:** December 2026

Source code: https://github.com/resgistro-team/registro/tree/main/registro_mcp
Live server: `https://registro-mcp.vercel.app/mcp`
Demo video: submitted with this report

---

Dear Professor Panja,

For my honors contract, I proposed to extend Registro, our COSC 482W team project, with a **Model Context Protocol (MCP) server**. The server lets AI assistants use Registro directly, so a person doesn't have to navigate the website for every task. My proposal's example was a person asking, *"Find me a technology event on Registro this week and register me for it,"* with the assistant completing the request through the MCP server.

That now works. The server is live and connected to the real Registro service. I have used it from both ChatGPT and Claude. In the demo video, I ask ChatGPT what is happening this week, ask about one event, and ask it to register me. ChatGPT finds the events through my server, shows the details, asks me to approve the registration, and saves my spot. The registration then appears on the Registro website.

The rest of this report goes through my proposal point by point: first the five functions it listed, then each part of the individual work it committed me to.

## 1. The functions in my proposal

My proposal listed five functions. Each one is an MCP **tool**: a named action with a description and typed inputs that an AI assistant can discover and call.

| Proposal | Tool | What it does |
|---|---|---|
| Searching for events | `search_events` | Finds events by keywords, category, and time window (today, this week, or all upcoming) |
| Retrieving event details | `get_event_details` | Returns one event's description, time, place, and spots left |
| Viewing upcoming events | `list_upcoming_events` | Lists what's happening in the next few days, soonest first |
| Viewing registered events | `list_my_events` | Lists the events the signed-in person is registered for |
| Registering for an event | `register_for_event` | Saves the signed-in person a spot |

All five are delivered. I also added a sixth tool, `cancel_registration`, so that a registration made by mistake can be undone the same way it was made.

## 2. The work my proposal committed me to

My proposal said my individual work would include six things. I address each one below.

### 2.1 Designing the MCP tools

I wrote the server in Python with the official MCP SDK. Each tool is a typed Python function:
- The function name becomes the tool name.
- The docstring becomes the description the AI reads to decide when to use it.
- The type hints become the input rules. For example, the time window only accepts `today`, `this_week`, or `upcoming`, so a bad value is rejected before my code runs.

The main design decisions:
- **Short results.** Each event is reduced to what a conversation needs: title, time, place, spots left, and a link. Less text means fewer mistakes by the AI, and internal data never reaches the chat.
- **Read and write labels.** Each tool is marked as read-only or as one that changes data. Assistants use these labels to decide when to ask the person first. In the demo, ChatGPT ran the search and details tools on its own, but stopped and asked me to approve the registration.
- **Confirm before acting.** The tool descriptions tell the AI to confirm the exact event with the person before registering or cancelling.
- **Plain-English errors.** When Registro refuses a request, the server says why in a sentence the AI can repeat, such as "That event is full. There are no spots left."

### 2.2 Connecting the tools to Registro's backend

```mermaid
flowchart LR
    A[AI assistant<br/>ChatGPT · Claude] -- MCP over HTTPS --> M[Registro MCP server]
    M -- "the person's own sign-in" --> API[Registro API]
    API --> DB[(Database)]
```

The most important decision was **not** to give the MCP server its own access to the database. Every tool calls the same Registro API that the website uses, with the signed-in person's own credentials. This means:
- **The same rules apply.** Capacity limits, double registration, private drafts, and events that have already started are all enforced by the API. An assistant can't do anything the website wouldn't let the person do.
- **The server holds nothing sensitive.** It has no database password or admin key. Its settings contain only public values.
- **It stays in sync.** When my teammates change a rule in the API, the assistant follows it automatically.

### 2.3 Handling authentication and permissions

Registering has to happen **as the person** who is asking, so the assistant needs that person's sign-in. MCP uses the OAuth 2.1 standard for this. Registro already signs people in with Supabase, which can act as an OAuth server, so assistants sign in with people's existing Registro accounts. There is no second account system.

When someone connects Registro to their assistant:
1. The assistant contacts my server and is told it needs a sign-in, and where to get one.
2. The assistant registers itself with Supabase and opens Registro's sign-in page.
3. The person signs in and sees a consent screen I built for the website: *"Let ChatGPT use Registro?"* It lists what the assistant will be able to do. The person chooses **Allow** or **Don't allow**.
4. The assistant receives a token for that person. Every tool call carries it.
5. My server checks the token with Supabase before running any tool, then passes it to the Registro API, which checks it again.

**Permissions** follow the person's own account. A person can only see their own registrations and only register themselves. Tools that need a sign-in say so clearly if there isn't one. The consent screen also refuses requests sent from other websites, so another site can't approve access on someone's behalf.

### 2.4 Testing the integration

**Automated tests.** The server has 14 automated tests, all passing. They replace the Registro API and Supabase with fakes, so they never touch real data.
- **Tool tests (9).** These drive the server through a real MCP client and check that:
  - the right tools are offered;
  - search filters reach the API;
  - bad input is rejected;
  - personal tools require sign-in;
  - registering uses the person's own sign-in;
  - errors come back as plain sentences.
- **Sign-in tests (5).** These run the hosted server and check that:
  - it tells assistants where to sign in;
  - missing or forged tokens are refused;
  - a signed-in call reaches the API as that person;
  - requests aimed at another host are refused.

**Tests with real assistants.**
- **Claude:** I connected the server and called its tools; they returned live events from Registro.
- **ChatGPT:** I connected it and ran the full flow shown in the demo video. The event's spots dropped from 80 to 79 when I registered, and the registration appeared on registro.world.

I also built "Ask Registro", a chat assistant on the Registro website, on top of this server. Every conversation there uses the same tools, so the server is exercised by real use, not only by tests.

### 2.5 Documenting the architecture

The repository includes:
- `registro_mcp/ARCHITECTURE.md`: the design, the sign-in sequence step by step, and the reasons behind each decision.
- `registro_mcp/README.md`: setup instructions, the list of tools, how to host the server, and how to connect it to ChatGPT or Claude.
- This report.

### 2.6 Demonstrating with an MCP-compatible AI client

The demo video shows ChatGPT using the server end to end:
1. I ask what's happening this week, and ChatGPT finds the events through Registro.
2. I ask about one event, and ChatGPT shows its details and spots left.
3. I ask it to register me, approve the action, and ChatGPT confirms it.
4. I ask what I'm registered for, and ChatGPT lists my events.
5. The same registrations appear on the Registro website.

My proposal also named Gemini. I tested with ChatGPT and Claude only. The server follows the MCP standard, so any MCP-compatible assistant should be able to connect, but I have not verified Gemini myself.

## 3. Individual work and the team project

My proposal described this as individual work beyond the team project. Here is how the two divide.

**What I built for the honors contract:**
- the MCP server and its tests (`registro_mcp/`);
- the consent screen on the website;
- the Supabase sign-in configuration;
- the hosting.

**What I reused from the team project:**
- the Registro API, built by my teammates, which I call without changing its rules;
- the data layer behind it.

## 4. Limits and next steps

- **Token scope.** A sign-in token is issued to the person for Registro in general, not to the MCP server specifically. The server checks who the person is, but not which server the token was meant for. Supabase supports a custom hook that could tie tokens to the server.
- **Search.** Search matches keywords. A broad request like "something fun with music" depends on the AI choosing good keywords. Smarter search in the API would help every client, not just assistants.
- **Open registration.** Any assistant can register itself with Registro's sign-in server so that connecting is easy. For a real launch, I would review or restrict which assistants can connect.

## 5. What I learned

- **Writing for an AI is interface design.** The tool names and descriptions are what the AI reads, so they work like a user interface. Broad questions such as "anything fun this weekend?" found nothing through keyword search until I told the AI to also look at what's upcoming.
- **OAuth from the other side.** I had used "Sign in with…" buttons before, but this time I had to make Registro the thing being signed into. Reusing the team's existing sign-in system meant the whole feature came down to configuration, one token check, and one consent page.
- **Build on the team's work, not around it.** Calling the existing API kept my individual work cleanly separate from the team's. It also meant every rule my teammates wrote applied to assistants without extra work.

Thank you for supporting this contract.

Sincerely,
Kwabena Adu Adjei

---

## Deliverables

| Deliverable | Where |
|---|---|
| Source code | https://github.com/resgistro-team/registro/tree/main/registro_mcp, plus the consent screen in `frontend/src/app/(auth)/oauth/` |
| Technical report | This document |
| Demo video | Submitted with this report |
| README | `registro_mcp/README.md` |
