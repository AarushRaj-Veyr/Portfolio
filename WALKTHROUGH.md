# Portfolio Walkthrough — a journey from top to bottom

This project has two files: `index.html` (the content) and `styles.css` (the look).
It has no JavaScript. All movement and interaction come from HTML and CSS.

Picture a visitor landing in space and walking through the portfolio stop by stop.
Each stop is a section with a heading. The part numbers below match the comments
in `index.html` and `styles.css`.

---

## The door — Part 1: Head (HTML only)

The `<head>` block gives the page its title, a short description, three fonts and
the link to `styles.css`.

- **CSS used:** none.
- **Skill shown:** clean page setup.

## The sky opens — Part 2: Top bar, and Part 3: Space background

A thin line at the top fills from left to right as the visitor scrolls. The browser
runs this with a CSS scroll animation (`animation-timeline: scroll()`).

Behind everything sits a fixed layer with a soft nebula glow, a tilted river of
light called "Star Stream", three constellations, a ringed planet and a small
crescent moon. The stars twinkle with a small CSS animation (`@keyframes
twinkle`).

- **CSS-only parts:** scroll-driven animation, fixed background, twinkle.
- **Skills shown:** CSS animation, page layering, space visual design.

## Stop 1 — Part 4: Navigation bar

A sticky bar stays at the top while the page scrolls. The links jump to each
section (`#about`, `#education`, and so on). The GitHub and LinkedIn buttons open
in a new tab.

On small screens the middle links hide below 860 px, and the brand name hides
below 480 px.

- **Skills shown:** navigation design, responsive header.

## Stop 2 — Part 5: Hero (the floating code window)

The visitor meets the name, the badge "1st year B.Tech CSE student at NST", the
tagline and two buttons. On the right floats a small code window. This is the
moving element of the page. It is built in layers:

- `.star-stage` holds two `.halo` rings. The rings grow outward and fade with
  `@keyframes halo`.
- `.code-float` is a wrapper. It moves the whole window up and down by 12 px with
  `@keyframes code-float` (6 seconds, endless).
- `.code-window` is the box itself: a title bar with three dots, the file name
  `aarush.py`, and three lines of Python-style code. Three colour classes
  (`.tok-key`, `.tok-fn`, `.tok-name`) colour the keyword, the function and the
  class name. On hover the box lifts, tilts and glows.
- The wrapper and the box are separate so the float and the hover do not fight
  each other.
- `.shooting-star` crosses the scene every 7 seconds (`@keyframes shoot`).
- The small corner brackets are drawn by `::before` and `::after`, with no extra
  HTML elements.

- **CSS-only parts:** float animation, halo rings, shooting star, hover lift,
  corner brackets.
- **Skills shown:** Web Development, CSS animation, Python (the code window),
  space theme.

## Stop 3 — Part 6: About

On the left: a short intro and one collapsible drawer. The drawer uses the HTML
tags `<details>` and `<summary>`. The browser opens and closes it; there is no
JavaScript.

- The `+` key on the right is made with `summary::after { content: "+" }`.
- When the drawer is open (`details[open]`), CSS rotates the key 45 degrees and
  fills it cyan.
- On the right: three focus cards — Autonomous Drone Systems, Forward Deployed
  Engineering, Zero-to-One Products.

- **CSS-only parts:** open/close drawer, rotating key, hover glow on cards.
- **Skills shown:** Forward Deployed Engineering, Zero-to-One Products,
  robotics and drones.

## Stop 4 — Part 7: Education timeline

An ordered list `<ol class="timeline">` holds three steps: Class 10th at B.S.R.K.V,
Class 12th at Nine Education, and B.Tech CSE 1st Year at NST.

- The vertical line is drawn by `.timeline::before`.
- Each dot is `.timeline-dot`, placed on the line with `position: absolute`.
- The last step has the class `current`, which gives a cyan glow and the
  "Current" badge.

- **Skills shown:** clean content structure, CSS positioning, clear visual story.

## Stop 5 — Part 8: Projects and hackathons

Three cards sit in a grid:

1. **Laabhsetu** — Hacktoberfest, AgriTech · Web.
2. **ResQLink** — Smart India Hackathon, Robotics · AI.
3. **CareRelay** — Scaler × Wispr Flow, HealthTech · Voice.

Each card has its own collapsible drawer for the role. All three drawers have
`name="projects"`. Because of that one attribute, the browser keeps only one
drawer open at a time.

The grid (`repeat(auto-fit, minmax(19rem, 1fr))`) puts cards side by side when
there is room and stacks them on small screens. The cyan arrows before each line
are made with `li::before`.

- **CSS-only parts:** shared single-open drawers, responsive grid, arrow markers,
  hover lift on cards.
- **Skills shown:** AgriTech Analytics and Python (Laabhsetu), Drone Swarm
  Planning and AI Agents (ResQLink), Voice AI Workflows and Rapid Prototyping
  (CareRelay), team collaboration and requirements-to-features thinking.

## Stop 6 — Part 9: Skills and tools

Four cards show skill meters: Python 60%, HTML 30%, CSS 25%, AI Agents 30%.

- Each meter has a gray track (`.meter`) and a coloured bar (`.meter-fill`).
- The width is set once in CSS, for example `.fill-python { width: 60% }`.
- A scroll animation grows each bar from 0 to its width as it enters the screen.

Below the cards, eight tags list more skills: Drone Swarm Planning, Forward
Deployed Engineering, Rapid Prototyping, AgriTech Analytics, Voice AI Workflows,
Python Scripting, Web Development and Zero-to-One Product.

- **CSS-only parts:** meter widths, scroll-driven bar growth, tag hover glow.
- **Skills shown:** Python, HTML, CSS, AI Agents and all eight tags.

## Last stop — Part 10: Contact

Four links: email, phone, GitHub and LinkedIn. `mailto:` opens the mail app and
`tel:` opens the phone dialer. A button invites the visitor to send an email.
On small screens the cards stack in one column (below 560 px).

- **Skills shown:** professional presentation, easy ways to connect.

## The way out — Part 11: Footer

One line says the site is built with HTML and CSS, with no JavaScript. Three
plain links sit on the right. A gold line above it reads "Epilogue — the story
continues".

---

## The manhwa worlds (one story per stop)

Each section has a theme class in `index.html`, for example `theme-estate`.
A small story chip in each heading names the manhwa. The styles for all of them
sit in CSS part 18.

- **Hero — Omniscient Reader's Viewpoint.** The base space world: Star Stream,
  constellations, and the floating code window with halo rings.
- **About — The Greatest Estate Developer.** Gold colours, ledger-paper lines on
  the cards, a spinning gold coin in the heading, and gold drawers.
- **Education — Solo Leveling.** Blue palette, a rotating blue gate behind the
timeline, glowing dots, and `LV. 01` to `LV. 03` labels.
- **Projects — Tower of God.** Teal palette. Each project is a floor (`Floor 01`
  to `Floor 03`), and on wide screens the cards step upward like climbing the
  tower. The drawers turn teal.
- **Skills — Nano Machine.** Lime palette, a dotted grid on each card, a scan
  line that sweeps over each meter, and a small glowing core in the heading.
- **Contact — Return of the Mount Hua Sect.** Rose palette, a plum branch SVG in
  the corner, six falling petals behind the cards, and blossom marks on the
  labels.
- **Footer — Epilogue.** The closing line of the journey.

---

## The CSS-only tool box (short list)

- **CSS variables (`:root`):** all colours, fonts and sizes live in one place.
- **Grid and Flexbox:** arrange cards, columns and rows.
- **Pseudo-elements (`::before`, `::after`):** corner brackets, the `+` key, the
  timeline line, the arrow markers.
- **`@keyframes`:** float, halo, shoot, twinkle, pulse, fade-up, panel open,
  meter growth, the top progress bar, coin spin, gate spin, scan sweep and petal
  fall.
- **Scroll-linked animation (`animation-timeline`):** movement tied to the
  scroll position. The `@supports` check means browsers without this feature show
  the normal, static view.
- **State selectors (`:hover`, `:focus-visible`, `[open]`):** the page reacts to
  the visitor with no JavaScript.
- **Media queries (`@media`):** layouts change at 900, 860, 560 and 480 px.
  `prefers-reduced-motion` turns animations off when the visitor asks for less
  motion.
- **Glass and glow:** `backdrop-filter`, `box-shadow` and gradients give the
  space-window look.

## One-minute talk track

"This portfolio has two files: `index.html` for the content and `styles.css` for
the look. It uses no JavaScript. The page works like a short journey in space:
a hero, then Episode 01 to 05 — About, Education, Projects, Skills and Contact.
As the visitor scrolls, CSS moves things: the top bar fills, the code window
floats, the halo rings expand and the skill meters grow. The drawers open with a
built-in HTML tag called `<details>`. One attribute, `name="projects"`, makes
only one project drawer open at a time. Each section has its own manhwa world:
Omniscient Reader's Viewpoint in the hero, The Greatest Estate Developer in
About, Solo Leveling in Education, Tower of God in Projects, Nano Machine in
Skills, and Return of the Mount Hua Sect in Contact. The page shows my skills in
Python, HTML, CSS and AI Agents, and my work in AgriTech, robotics and voice AI."
