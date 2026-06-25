<h1 align="center">🧠 RagAdvise — Engineering Case Study</h1>

<p align="center">
  <b>AI Assistants for Your Business</b> — a multi-tenant platform delivering production-grade<br>
  chat &amp; voice assistants across phone, web, email, and customer channels.
</p>

<p align="center">
  <a href="https://ragadvise.com/"><img src="https://img.shields.io/badge/🔗_Live-ragadvise.com-2ea44f?style=for-the-badge" alt="Live site"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/role-led%20from%20scratch-blueviolet" alt="role">
  <img src="https://img.shields.io/badge/status-in%20production-success" alt="in production">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Cloudflare%20Workers-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers">
  <img src="https://img.shields.io/badge/AI-RAG%20·%20Voice%20·%20Agents-111" alt="AI">
</p>

> 📋 **A case study of professional work.** It describes a production system I led and the engineering
> behind it — it contains **no proprietary source code, secrets, or customer data**. The codebase is
> owned by the employer and is not distributed here.

---

## Overview

**[RagAdvise](https://ragadvise.com/)** is a multi-tenant SaaS that lets any business run AI assistants
across every channel their customers use — **real-time phone calls, a website widget, email, and
customer support** — plus internal assistants for the team. Each assistant combines
**retrieval-augmented generation** over the tenant's own knowledge base with **tool-calling** that takes
real actions (booking appointments, taking payments, looking up records), all running **serverless on
Cloudflare's edge**.

**My role:** I **led RagAdvise from the ground up** — from first commit to a production platform —
designing the architecture and personally building every AI assistant surface end to end.

## What I built

I designed and shipped all seven assistant surfaces/modules end-to-end:

| Surface | What it does | Runtime |
|---------|--------------|---------|
| 📞 **Phone Assistant** | Answers inbound calls & places outbound calls in a natural, interruptible voice — books appointments, captures leads, takes payments. *(deep-dive below)* | Real-time voice (Deepgram Agent) |
| 💬 **Conversation Assistant** | Handles email & SMS threads end-to-end — reads/searches history, drafts context-aware replies, sends responses. | LangGraph + OpenAI |
| 🌐 **Site Assistant** | The website/dashboard assistant that answers grounded in the business's own knowledge base. | LangGraph + OpenAI (RAG) |
| 🔌 **External Assistant** | An assistant surface that operates over external/connected data sources and channels. | LangGraph + OpenAI |
| 🛎️ **Customer Assistant** | The customer-facing chat & voice widget embedded on client sites, handling end-customer queries in real time. | Voice + RAG |
| 🤖 **Reggie (Internal)** | An internal voice assistant for the team, on the same low-latency voice runtime. | Real-time voice (Deepgram Agent) |
| 🎥 **Meeting Module** | Joins, records, and transcribes meetings, then turns them into summaries and structured notes. | Integrations + AI |

A deliberate platform decision underpins all of them: text surfaces and voice surfaces run on **two
purpose-built runtimes** (a graph-based agent for text, a streaming voice pipeline for low-latency
audio), but every capability is written **once** as a shared tool primitive and reused across all
surfaces — one source of truth for every action the AI can take.

## Architecture

```mermaid
flowchart TB
    subgraph Clients["Channels"]
        Phone["📞 Phone / Telephony"]
        Widget["💬 Website Widget"]
        Email["📧 Email / SMS"]
        Dash["🖥️ Dashboard"]
    end

    subgraph Edge["☁️ Cloudflare Workers · Hono · TypeScript"]
        API["Multi-tenant API"]
        DO["Durable Objects<br/>(per-call voice state machine)"]
    end

    subgraph AI["🧠 AI layer — shared tool primitives"]
        Text["Text agents · LangGraph + OpenAI"]
        Voice["Voice agents · Deepgram Agent (streaming)"]
        Tools["Tool catalog: KB / appointments /<br/>payments / customers / conversations …"]
    end

    subgraph Data["Data &amp; integrations"]
        PG[("Neon Postgres")]
        Vec[("Vector search")]
        Vendors["Twilio · Stripe · Plaid ·<br/>ElevenLabs · SendGrid · Gmail/Outlook"]
    end

    Phone --> DO
    Widget --> DO
    Email --> API
    Dash --> API
    API --> Text
    DO --> Voice
    Text --> Tools
    Voice --> Tools
    Tools --> PG
    Tools --> Vec
    Tools --> Vendors
```

## 🌟 Deep dive: the Phone Assistant (the work I'm proudest of)

Building an AI that holds a **natural, real-time phone conversation** — and actually *does things*
mid-call — was by far the hardest and most rewarding part of the platform.

### Why it's hard

A phone call is unforgiving: there's no screen, no retries, and humans notice **hundreds of
milliseconds** of delay. The assistant has to listen and speak **at the same time**, react when the
caller interrupts, and never lose track of the conversation — all while taking real actions like
booking an appointment or processing a payment.

### What I built

- **Full-duplex streaming voice** over Twilio Media Streams ↔ the **Deepgram Agent API**, with the
  caller's **cloned voice** rendered through ElevenLabs (streamed as μ-law 8 kHz for telephony), behind
  a **TTS fallback chain** so a single voice-provider hiccup never drops the call.
- **Barge-in / interruption handling** — the moment the caller starts speaking, the assistant stops
  talking, so the conversation feels human instead of robotic.
- **A persistent call-state store (CallContextStore)** — the single source of truth for everything the
  caller provides (name, email, intake details), persisted in **Durable Object storage** so it
  **survives reconnects, DO eviction, and deployments**. This replaced a brittle "bake it into the
  prompt once" approach where a dropped connection made the AI re-ask the caller for their name. It also
  keeps a sliding window of recent turns to rebuild full context instantly on reconnect.
- **Live tool-calling during the call** — scheduling, rescheduling, cancellations, callbacks, and
  payments are all executed mid-conversation through the shared tool catalog.

### How I cut latency

Latency is the difference between "magical" and "unusable" on a phone call. Concrete wins:

- ⚡ **Click-to-call: from 5–35s of dead air → under ~1.5s.** I replaced a REST bridge flow with a
  **browser-originated** dialing model (Twilio Voice SDK `device.connect()` with a pre-registered
  device), so the caller hears real ringback from the first moment instead of silence.
- ⚡ **~5–12s saved on every call's wrap-up** by parallelizing post-call processing (transcript
  persistence, audio upload, customer/appointment extraction) instead of running it serially.
- ⚡ **Faster, more reliable connect** by parallelizing the agent's configuration handshake, eliminating
  a WebSocket timeout that previously broke calls during setup.
- ⚡ **Lower audio latency** via streaming TTS tuned for telephony (μ-law 8 kHz, streaming-latency
  optimization).

### Engineering rigor

As the phone assistant grew, I refactored its **8,000+ line** state machine into **~26 focused
modules** behind a clean, typed structure — without changing runtime behavior — and backed it with
**97 passing automated tests** so a high-stakes, real-money, real-caller path stays safe to change.

## Impact

- 📈 Near-conversational responsiveness on live phone calls (click-to-audio **< 1.5s**; **5–12s** shaved
  off every call's processing).
- 🧱 One platform powering **7 assistant surfaces** across **2 runtimes** from a single shared
  capability layer — new actions ship to every assistant at once.
- 🔁 Resilient calls that **don't lose context** across reconnects, evictions, or deploys.

## Tech stack

**Core** &nbsp;`TypeScript` · `Cloudflare Workers` · `Hono` · `Durable Objects` · `Neon Postgres` · `R2` · `KV`
**AI** &nbsp;`OpenAI` · `LangChain / LangGraph` · `RAG` · `Vector search` · `Deepgram Agent (realtime voice)` · `ElevenLabs` · `Tool / function calling`
**Frontend** &nbsp;`React` · `Vite` · `Redux Toolkit` · `Ant Design` · `Tailwind CSS`
**Integrations** &nbsp;`Twilio` · `Stripe` · `Plaid` · `SendGrid` · `Gmail / Outlook` · `Zoom` · `Recall.ai`

## Skills demonstrated

`Technical leadership` · `Production AI systems` · `Realtime voice AI` · `RAG` · `Agentic tool-calling`
· `Edge / serverless architecture` · `Multi-tenant SaaS` · `Low-latency engineering` · `Third-party integrations`
· `Large-scale refactoring & testing`

---

<p align="center">
  <a href="https://ragadvise.com/"><b>🔗 See it live → ragadvise.com</b></a>
</p>

<sub>Case study by Zeeshan Shafique. No proprietary source, secrets, or customer data is included; the production codebase is owned by the employer.</sub>
