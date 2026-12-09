# UI/UX

Design work exported from **Google Stitch**, reorganised from the original three zip files into one consistent structure. File contents are unchanged; only folders were renamed.

## Structure

```
07 - UI-UX/
├── FinWise-AI/             design system + 4 screens
├── Little-Things-Studio/   design system + 3 screens
└── AI-Companion-Room/      design system + 1 screen
```

Each project folder contains:

- `README.md`: summary of the design direction and how it relates to the built project
- `Design-System/DESIGN.md`: the Stitch design-system file (colour tokens, type scale, spacing, components)
- `Screens/<screen-name>/screen.png`: the rendered screen
- `Screens/<screen-name>/code.html`: the Stitch-generated HTML for that screen

## Design systems at a glance

| Project | Design system | Mood | Type | Key colours |
|---|---|---|---|---|
| [FinWise AI](FinWise-AI/README.md) | Sovereign Intelligence | Executive fintech, calm and precise | Plus Jakarta Sans + Inter | Emerald `#006948`, blue `#0051d5`, cool surface `#f8f9ff` |
| [Little Things Studio](Little-Things-Studio/README.md) | Atelier Editorial Luxury | Warm editorial gifting | Playfair Display + Manrope | Ink `#14130f`, sage `#566251`, terracotta accent `#bd814e`, cream `#fff8f0` |
| [AI Companion Room](AI-Companion-Room/README.md) | Luminous Ivory & Daylight Spatial | Serene, frosted glass, daylight | Plus Jakarta Sans + Inter | Indigo `#3525cd` / `#4f46e5`, ivory `#f9f9f7` |

## Important: designs are concepts

These are design exports, **not screenshots of finished products**. Several screens contain placeholder sample data: for example, the FinWise screens show a fictional user, balances, "Pro Tier" labels, bank names and "connected" integrations that the built application does not have. Do not present them as product capabilities. The built applications are documented in [`02 - Projects`](../02%20-%20Projects/README.md), with real screenshots in [`06 - Visual-Assets`](../06%20-%20Visual-Assets/README.md).

## Design to build

| Design | Built as | Fidelity |
|---|---|---|
| Little Things Studio screens (home, shop, personalisation) | [Little Things Studio](../02%20-%20Projects/Little-Things-Studio.md): the repository README states it was built from the Stitch export | High: the live screenshots match the design's type, palette and layout |
| FinWise AI screens | [FinWise AI](../02%20-%20Projects/FinWise-AI-History.md): front end is vanilla HTML/CSS/JS | Partial: the built UI shares the dark-navy and emerald palette; the mock's richer dashboards are not claimed as built |
| AI Companion Room | Not linked to any project in this portfolio | Concept only |
