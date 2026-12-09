# FinWise AI: UI/UX

**Design system:** Sovereign Intelligence (Google Stitch)
**Related project:** [FinWise AI history](../../02%20-%20Projects/FinWise-AI-History.md)

## Design direction

An "executive fintech" language: a persistent dark navigation rail against a bright, off-white workspace, dense but orderly metrics, hairline dividers and colour used only as meaning (emerald for positive or certain, amber and rose for risk). The design file describes the intended feeling as *quiet confidence and computational rigour*, without retail-finance clutter or gamification.

| Token | Value |
|---|---|
| Primary (emerald) | `#006948`, container `#00855d` |
| Tertiary (blue) | `#0051d5` |
| Surface / background | `#f8f9ff` |
| Text | `#0b1c30` |
| Display and headline font | Plus Jakarta Sans (600 to 700) |
| Body and data font | Inter, with tabular figures for numbers |

Full tokens, rules for currency formatting, tables, sparklines and components: [`Design-System/DESIGN.md`](Design-System/DESIGN.md).

## Screens

| Screen | Purpose | Files |
|---|---|---|
| Main dashboard | Net worth, income, expenses, savings rate, cash-flow chart, spending breakdown, recurring commitments, transactions | [png](Screens/Main-Dashboard/screen.png) · [html](Screens/Main-Dashboard/code.html) |
| Financial Digital Twin | Graph-style view of income and obligations, behavioural patterns, forward projection | [png](Screens/Financial-Digital-Twin/screen.png) · [html](Screens/Financial-Digital-Twin/code.html) |
| AI Simulator | What-if purchase inputs, comparison of baseline and simulated balance, AI verdict | [png](Screens/AI-Simulator/screen.png) · [html](Screens/AI-Simulator/code.html) |
| Stress Testing | Shock toggles and sliders, survival waterfall, risk metrics | [png](Screens/Stress-Testing/screen.png) · [html](Screens/Stress-Testing/code.html) |

![Main dashboard concept](Screens/Main-Dashboard/screen.png)

## Read this before using these in a portfolio

- The screens are **design concepts with placeholder data**: a fictional user, invented balances, a "Pro Tier" badge, named banks and a "connected" account-aggregator status. The built FinWise application does not claim those.
- Some labels name a different model from the one the project uses (for example a Llama model). The built coach uses GPT-OSS 120B through Groq.
- Several features shown (portfolio allocation advice, "yield arbitrage" suggestions, Monte Carlo runs) go beyond what the repository documents. Treat them as visual exploration.

## How it relates to the built app

The built front end (vanilla HTML/CSS/JS) shares the dark-navy sidebar and emerald accent with this design, as the real screenshots show:

![Built AI Financial Coach](../../06%20-%20Visual-Assets/Project-Screenshots/FinWise-AI/01-ai-financial-coach.png)
