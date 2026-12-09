# Projects

Five project pages. Each follows a similar structure: overview, problem, features, architecture, stack, my contribution, links and honest limitations.

| # | Project | What it is | Status | Page |
|---|---|---|---|---|
| 1 | **Kestrel** | Proactive conversational AI companion that turns chat into tracked reminders | Working prototype, solo | [Kestrel.md](Kestrel.md) |
| 2 | **Room in the Box** | Multi-agent AI discussion platform (Master, Manager, specialists, Concluder) | Live demo, public repo | [Room-in-the-Box.md](Room-in-the-Box.md) |
| 3 | **Little Things Studio** | Personalised-gifting e-commerce frontend with a rich animation system | Frontend demo, public repo | [Little-Things-Studio.md](Little-Things-Studio.md) |
| 4 | **Green AI** | Prompt-complexity model-routing prototype, built with a team | Earlier hackathon prototype | [Green-AI.md](Green-AI.md) |
| 5 | **FinWise AI** | Financial decision-intelligence platform; the earlier phase of Kestrel | Earlier phase | [FinWise-AI-History.md](FinWise-AI-History.md) |

## How they relate

- **FinWise AI → Kestrel.** Kestrel is FinWise's renamed and evolved direction, so they are presented as one story.
- **Room in the Box** and **FinWise AI** both use Groq-hosted GPT-OSS 120B with FastAPI back ends, but solve different problems (multi-agent discussion versus tool-calling analytics).
- **Little Things Studio** is the front-end-focused project; it shows UI and state-management work that the AI projects do not.
- **Green AI** is a team hackathon project whose repository is owned by a teammate.

## Skills each project demonstrates

| Skill area | Kestrel | Room in the Box | Little Things | Green AI | FinWise |
|---|:-:|:-:|:-:|:-:|:-:|
| LLM API integration | ✓ | ✓ | | ✓ | ✓ |
| Multi-agent / multi-stage AI workflows | ✓ | ✓ | | | |
| LLM tool calling | | | | | ✓ |
| Structured output / schema validation | ✓ | ✓ | | ✓ | ✓ |
| Server-Sent Events / real-time | ✓ | ✓ | | | |
| Background jobs / scheduling | ✓ | | | | |
| Relational DB design | ✓ | ✓ | | | ✓ |
| Authentication | ✓ | | | | ✓ |
| React / TypeScript front end | ✓ | ✓ | ✓ | ✓ | |
| Next.js, state management, animation | | | ✓ | | |
| Forecasting / ML (scikit-learn, statsmodels) | | | | | ✓ |
| Automated tests | | ✓ | | | ✓ |

A mark means the project's code or description supports the skill, not that it is an area of expert proficiency. See the [skills document](../03%20-%20Skills/Technical-Skills.md) for how proficiency is categorised.

## Evidence and verification

How each page was checked (repositories read, tests run, what could not be opened) is recorded in [`08 - Owner-Notes/Review-and-TODO.md`](../08%20-%20Owner-Notes/Review-and-TODO.md).

## Diagrams

All architecture diagrams are in [`06 - Visual-Assets/Architecture-Diagrams/`](../06%20-%20Visual-Assets/Architecture-Diagrams/README.md), with editable Mermaid sources.
