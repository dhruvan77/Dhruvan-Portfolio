# Little Things Studio: UI/UX

**Design system:** Atelier Editorial Luxury (Google Stitch)
**Related project:** [Little Things Studio](../../02%20-%20Projects/Little-Things-Studio.md)

## Design direction

Warm, editorial, "quiet luxury" for personalised gifts: large serif headlines, generous white space, hairline dividers, feather-light glass navigation and tactile product staging. The design file describes high-fashion print publishing meeting precision hardware presentation.

| Token | Value |
|---|---|
| Surface / background | `#fff8f0` (cream) |
| Primary (ink) | `#14130f` |
| Secondary (sage) | `#566251`, container `#d9e7d1` |
| Accent (terracotta / copper) | `#bd814e` |
| Display font | Playfair Display |
| Body and labels | Manrope (labels in wide-tracked small caps) |

Full tokens and component rules (buttons, product cards, monogram chips, personalisation editor inputs): [`Design-System/DESIGN.md`](Design-System/DESIGN.md).

## Screens

| Screen | Purpose | Files |
|---|---|---|
| Home | Hero, occasions, collections, personalisation teaser, testimonials, newsletter | [png](Screens/Home/screen.png) · [html](Screens/Home/code.html) |
| Shop all products | Filter sidebar (category, price, occasion, craftsmanship, palette), product grid, pagination, bag drawer | [png](Screens/Shop-All-Products/screen.png) · [html](Screens/Shop-All-Products/code.html) |
| Personalisation Studio | Step-by-step customiser: typography, finish, glaze, packaging, message, live proof preview | [png](Screens/Personalisation-Studio/screen.png) · [html](Screens/Personalisation-Studio/code.html) |

![Personalisation studio design](Screens/Personalisation-Studio/screen.png)

## Design to build

The repository README states the storefront was built from this Stitch export. The live screenshots confirm the same typography pairing, announcement bar, navigation, cream/blush palette and the studio's four-step structure (initials, typography, finish, glaze):

![Built personalisation studio](../../06%20-%20Visual-Assets/Project-Screenshots/Little-Things-Studio/02-personalisation-studio.png)

Differences worth knowing: the built version adds motion (ribbon intro, scroll-pinned gift story, custom cursor) that a static design export cannot show, and it is a front-end demo with no real payments.
