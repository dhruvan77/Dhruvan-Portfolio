# Green AI

**Category:** AI efficiency / model-routing prototype
**Status:** Earlier hackathon prototype
**Repository:** <https://github.com/Anirudh-J-bit/Reverie>

> **Ownership note.** This repository belongs to another GitHub account (Anirudh-J-bit). It was a **team project**: the repository README lists four team members, including me. I do not own the repository and was not its sole contributor.

---

## Problem explored

Large AI models are often used by default, even for simple questions. That spends compute, energy and money that a smaller model could have saved. The project asked: *can a lightweight layer decide how much model a request actually needs?*

## Concept and proposed solution

An intelligent middleware layer between the user and the models that:

- Classifies the **complexity** of each prompt (low, medium, high).
- Sends simple requests to smaller, more efficient models and complex requests to larger, more capable ones.
- Avoids using expensive models for tasks that do not require them.
- Reports an **estimate** of the resources used, to make the trade-off visible.

## Model-routing workflow

![Green AI routing workflow](../06%20-%20Visual-Assets/Architecture-Diagrams/green-ai-routing.png)

In the code I reviewed:

1. **Classifier.** A transparent, rule-based classifier scores a prompt on word count, keyword banks, code signals and structure (multiple questions, list items). A rule-based approach was chosen deliberately so that routing decisions are explainable.
2. **Router.** The tier selects a model. In the repository's configuration, low and medium prompts use a smaller GPT-OSS 20B model and high prompts use GPT-OSS 120B, all served through Groq.
3. **Fallback chain.** If a provider call fails, the router walks to the next tier instead of failing the request.
4. **Estimation.** Energy is estimated as power × time, and CO₂ from an assumed grid carbon intensity, then summarised as a per-request "green score".
5. **Interface.** A React/Vite front end presents a playground and a sustainability dashboard. In the version I reviewed, the front end's routing and responses are **simulated** in the browser; the FastAPI backend contains the real routing logic.

## Motivation for efficient AI usage

Matching model size to task difficulty is a simple lever for reducing unnecessary computation. The prototype was an attempt to make that idea concrete and demonstrable in a short build.

## Development context

The prototype was built in approximately **eight hours during a hackathon** by a team of four, and it **reached the final round**. I am not stating the hackathon's name, any ranking or award, or my individual share of the work, because those details were not supplied.

## Technology (as found in the repository)

| Part | Technologies |
|---|---|
| Backend | Python, FastAPI, Pydantic, HTTPX (async provider calls) |
| Models | Groq-hosted GPT-OSS models (a Gemini helper is also present in the code) |
| Front end | React, Vite, Tailwind CSS |

The repository README also lists a broader planned stack (for example Hugging Face, Ollama, Recharts and a database) and an implementation plan. This page describes only what the code demonstrates.

## Repository

<https://github.com/Anirudh-J-bit/Reverie> (team repository; two top-level folders: `ai-squared-backend` and `greenai-optimizer-jungle-react`)

## Honest prototype status

- An **earlier prototype and an exploration** of model-routing ideas, built under hackathon time pressure.
- **Not a novel capability.** Automatic model routing already exists in current systems, and this prototype is not claimed to outperform them.
- **No measured savings.** The repository README includes a comparison table with projected percentages for compute, energy and latency. Those figures are illustrative targets, not benchmark results, and they are intentionally **not repeated** in this portfolio. The code's own notes say the power and time figures are heuristic estimates, not vendor-measured values.
- The classifier is a keyword and length heuristic and will misclassify some prompts.
