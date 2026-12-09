# Room in the Box

**Category:** Multi-agent AI discussion platform
**GitHub:** <https://github.com/dhruvan77/Roominthebox>
**Live demo:** <https://roominthebox.vercel.app/>

---

## Overview

Room in the Box is a multi-agent AI discussion platform. A user writes a question or brief, picks a panel of AI specialists, and watches them discuss it live. A **Master AI** opens the discussion, a **Manager AI** decides who speaks next, the specialists reply using one shared conversation, and a **Concluder** and the Master turn the result into a final answer.

![Room in the Box landing page](../06%20-%20Visual-Assets/Project-Screenshots/Room-in-the-Box/01-landing-hero.png)

The landing page positions it as a "multi-agent discussion studio": *one Master, one Manager, a panel of specialists who challenge, refine and converge before a Concluder hands you the answer.*

## Problem being explored

A single chatbot reply is one perspective, delivered with the same confidence whether or not it is right. For decisions such as choosing a hackathon idea or reviewing an architecture, useful input comes from several viewpoints that disagree and then converge. The project explores whether orchestrated AI roles can simulate that structure.

## Solution

Instead of one response, the system runs a **structured discussion**:

- The user chooses **2 to 5 specialists** in the interface (the backend limit is configurable and defaults to 8).
- Seven presets are provided: **Student, Professor, Scientist, Judge, Technical Expert, Product Manager and Devil's Advocate**. Users can also define **custom roles** with their own perspective.
- Each specialist is prompted with its own perspective plus the **shared transcript**, so replies respond to what was actually said.
- The conversation is streamed to the browser in real time.

![Brief and specialist panel](../06%20-%20Visual-Assets/Project-Screenshots/Room-in-the-Box/03-brief-and-specialist-panel.png)

*The brief box (4,000-character limit) and "Choose your voices" panel with role descriptions and a 3/5 selection counter.*

![Active room banner](../06%20-%20Visual-Assets/Project-Screenshots/Room-in-the-Box/02-active-room-banner-and-brief.png)

*A discussion that is still running can be returned to or discarded.*

## Multi-agent workflow

![Room in the Box workflow](../06%20-%20Visual-Assets/Architecture-Diagrams/room-in-the-box-workflow.png)

1. The user enters a topic and selects roles.
2. The **Master AI** analyses the request and opens the discussion.
3. The **Manager AI** reads the shared transcript and picks **exactly one** next speaker, with a short instruction.
4. That specialist replies. All agents see the same shared context.
5. Steps 3 and 4 repeat. Each turn is tagged with a phase: *explore → narrow → converge → wrap-up*, so agents know how much time remains and when to commit.
6. In **auto** mode the Manager can call the wrap-up after a minimum number of turns; in **manual** mode the user fixes the number of turns.
7. A wrap-up turn states the decision the group believes it reached.
8. The **Concluder** reads the whole transcript and writes the ruling: *Decision, Why it won, Trade-offs and dissent, Next steps*.
9. The **Master AI** turns that into the final answer shown to the user.

## Master AI and Manager AI responsibilities

| Agent | Responsibility |
|---|---|
| **Master AI** | Interprets the user's request, opens the discussion, and at the end writes the final answer from the Concluder's decision. |
| **Manager AI** | Does not argue a position. Each turn it reads the transcript, chooses which specialist should speak next and why, and may call the wrap-up in auto mode. Its output is JSON; the code tolerates formatting slips, retries with a correction, and falls back to the specialist who has been quiet longest so the loop never stalls. |
| **Specialists** | Reply from one perspective, in short messages, adapting to the current phase. |
| **Concluder** | Appears only at the end and produces the binding decision summary. |

## Engineering details worth noting

- **Server-Sent Events** stream each message, status and typing indicator; clients can reconnect with `Last-Event-ID` and replay missed events.
- **Shared memory** is a transcript every agent receives on each call, trimmed from the middle once it exceeds a size limit.
- **Safeguards:** task-length cap, concurrent-session cap, retries with back-off on rate limits, abort after three consecutive agent failures, CORS allow-list, optional access token, and server-side-only API keys.
- **Persistence:** sessions and events are stored in Supabase (Postgres) with row-level security enabled.
- **Offline test mode:** a mock provider runs the full flow without API keys. I ran the repository's smoke test during this review and it passed (auto and manual turn modes, SSE stream, a path-traversal check).

## Technology stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, HTTPX, Pydantic, Server-Sent Events |
| AI | Groq API (`openai/gpt-oss-120b`) |
| Persistence | Supabase (Postgres via REST) |
| Frontend | React, Vite, Framer Motion, Lucide icons |
| Deployment | Frontend on Vercel (live demo). The repository's deployment guide describes Render for the API and Supabase for storage. |

## My contribution

I developed the application, worked on integrating the multi-agent workflow, used **AI-assisted coding** during development, and handled application integration and deployment. The architecture and orchestration design are mine to explain; the code was written with AI assistance rather than entirely by hand.

## Live demo and GitHub

- Live demo: <https://roominthebox.vercel.app/>
- Repository: <https://github.com/dhruvan77/Roominthebox>

## Current limitations

- A full discussion makes roughly 25 to 40 model calls, so it depends on Groq rate limits and takes noticeable time.
- All agents run the same underlying model, so "different perspectives" come from prompting, not from different models. They can still agree too easily.
- The repository's deployment guide notes that a free-tier backend sleeps when idle, so the first request can be slow, and a discussion interrupted by a restart is saved only up to that point.
- Access control is a single optional shared token, not per-user accounts.
- The repository README is shorter than the current code (for example it does not mention the Concluder, custom roles or turn modes); this page follows the code.
- Not benchmarked against single-model answers, so there is no measured claim that the discussion format produces better answers.
