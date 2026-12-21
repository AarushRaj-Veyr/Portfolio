# Portfolio Walkthrough — a journey from top to bottom

This project has two files: `index.html` (the content) and `styles.css` (the look).
It has no JavaScript. All movement and interaction come from HTML and CSS.

Picture a visitor landing in space and walking through the portfolio stop by stop.
Each stop is a section with a heading. The part numbers below match the comments
in `index.html` and `styles.css`.

---

## The door — Part 1: Head (HTML only)

The `<head>` block gives the page its title, a short description, three fonts
and the link to `styles.css`. The fonts are Unbounded for headings, Sora for body
text, and Chakra Petch for small labels and code.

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

## Stop 3 — Part 6: About (the gold estate theme)

The section uses a gold theme: a gold gradient title, ledger-paper lines on the
cards, a spinning gold coin in the heading, and a floating gold jigsaw puzzle.

The puzzle (`.build-puzzle`) is the interactive ornament of this section, like
the code window in the hero. It floats with `@keyframes puzzle-float`. Four
jigsaw pieces are drawn with SVG paths and gold gradients. Three pieces rest in
place; the fourth drifts above its dashed slot and the sparks twinkle. Under
the puzzle sits a status line: "I'm building something" with a blinking cursor.
On hover the loose piece snaps into its slot with a small bounce, and the whole
puzzle glows brighter.

On the left: a short intro and one collapsible drawer. The drawer uses the HTML
tags `<details>` and `<summary>`. The browser opens and closes it; there is no
JavaScript.

- The `+` key on the right is made with `summary::after { content: "+" }`.
- When the drawer is open (`details[open]`), CSS rotates the key 45 degrees and
  fills it gold.
- On the right: three focus cards — Autonomous Drone Systems, Forward Deployed
  Engineering, Zero-to-One Products.

- **CSS-only parts:** float animation, snap-in puzzle piece, blinking cursor,
  open/close drawer, rotating key, hover glow on cards.
- **Skills shown:** Forward Deployed Engineering, Zero-to-One Products,
  robotics and drones.

## Stop 4 — Part 7: Education timeline (the violet time-loop theme)

An ordered list `<ol class="timeline">` holds three steps: Class 10th at B.S.R.K.V,
Class 12th at Nine Education, and B.Tech CSE 1st Year at NST. Each step is a
growth stage, marked `Stage 01` to `Stage 03`.

- The section uses a violet palette and a glowing stopwatch (`.time-stopwatch`).
  It stands for second chances: like a hero who returns to the past to begin
  again, each stage is a new chance to learn. The gold-trimmed watch has a crown,
  a side button, twelve tick marks, four gold hour marks and three hands. The
  second hand turns with `@keyframes time-tick`.
- On hover the watch glows brighter and the second hand spins backwards fast
  with `@keyframes time-rewind`, like time turning back.
- The vertical line is drawn by `.timeline::before`.
- Each dot is `.timeline-dot`, placed on the line with `position: absolute`.
- The last step has the class `current`, which gives a violet glow, a pulsing
  dot and the "Current" badge.

- **CSS-only parts:** stopwatch drawn with gradients and conic ticks, spinning
  hands, hover rewind, gradient timeline, pulse.
- **Skills shown:** clean content structure, CSS positioning, clear visual story.

## Stop 5 — Part 8: Projects and hackathons

Three cards sit in a grid:

1. **Laabhsetu** — Hacktoberfest, AgriTech · Web.
2. **ResQLink** — Smart India Hackathon, Robotics · AI.
3. **CareRelay** — Scaler × Wispr Flow, HealthTech · Voice.

Each card has its own collapsible drawer for the role. All three drawers have
`name="projects"`. Because of that one attribute, the browser keeps only one
drawer open at a time.

The section uses a forge theme: orange borders and glow, rising embers behind
the cards, and a small spark with `Forged 01` to `Forged 03` at the top of each
card. The grid (`repeat(auto-fit, minmax(19rem, 1fr))`) puts cards side by side
when there is room and stacks them on small screens. The orange arrows before
each line are made with `li::before`.

- **CSS-only parts:** shared single-open drawers, responsive grid, rising embers,
  arrow markers, hover lift on cards.
- **Skills shown:** AgriTech Analytics and Python (Laabhsetu), Drone Swarm
  Planning and AI Agents (ResQLink), Voice AI Workflows and Rapid Prototyping
  (CareRelay), team collaboration and requirements-to-features thinking.

## Stop 6 — Part 9: Skills and tools (the lime system HUD theme)

The section uses a lime system HUD, like the status windows in stories where a
hidden system turns daily training into visible growth. In the heading floats a
status window (`.status-window`) with a header line, three trait bars (curiosity,
consistency, craft) and a "level up unlocked" pill. It floats with `@keyframes
hud-float`, and a scan line sweeps down it with `@keyframes hud-scan`. On hover
the window glows, the bars surge to full and the status dot beats faster.

Four cards show skill meters: Python 60%, HTML 30%, CSS 25%, AI Agents 30%.

- Each meter has a gray track (`.meter`) and a coloured bar (`.meter-fill`).
- The width is set once in CSS, for example `.fill-python { width: 60% }`.
- A scroll animation grows each bar from 0 to its width as it enters the screen.

Below the cards, eight tags list more skills: Drone Swarm Planning, Forward
Deployed Engineering, Rapid Prototyping, AgriTech Analytics, Voice AI Workflows,
Python Scripting, Web Development and Zero-to-One Product.

- **CSS-only parts:** floating status window, hover bar surge, scan line, meter
  widths, scroll-driven bar growth, tag hover glow.
- **Skills shown:** Python, HTML, CSS, AI Agents and all eight tags.

## Last stop — Part 10: Contact (the crystal theme)

A floating message crystal (`.message-orb`) sits above the heading: a glowing
sphere with a rotating dashed ring and a twinkling sparkle. On hover it grows
a little and glows brighter. The section uses silver-blue and gold.

Four links: email, phone, GitHub and LinkedIn. `mailto:` opens the mail app and
`tel:` opens the phone dialer. A button invites the visitor to send an email.
On small screens the cards stack in one column (below 560 px).

- **CSS-only parts:** floating orb, rotating ring, sparkle, gradient title.
- **Skills shown:** professional presentation, easy ways to connect.

## The way out — Part 11: Footer

One line says the site is built with HTML and CSS, with no JavaScript. Three
plain links sit on the right. A gold line above it reads "Epilogue — the story
continues".

---

## The section themes (one story per stop)

Each section has a theme class in `index.html`, for example `theme-estate`.
The styles for all of them sit in CSS part 18. The page does not print any
story names; the themes are shown through colours and ornaments only.

- **Hero — deep space.** The base space theme: Star Stream, constellations,
  and the floating code window with halo rings.
- **About — gold estate.** Gold gradient title, ledger-paper lines on the cards,
  a spinning gold coin, a floating jigsaw puzzle that snaps together on hover,
  and gold drawers.
- **Education — violet time loop.** Violet palette, a glowing stopwatch with a
  rewind hover, glowing dots, and `Stage 01` to `Stage 03` labels.
- **Projects — forge.** Orange palette, rising embers behind the cards, spark
  marks and `Forged 01` to `Forged 03` chips, and orange drawers.
- **Skills — lime system HUD.** Lime palette, a floating status window with
  rising bars and a level-up toast, a dotted grid on each card, a scan line that
  sweeps over each meter, and a small glowing core in the heading.
- **Contact — message crystal.** Silver-blue and gold, a floating orb with a
  spinning ring and sparkle, gold corner brackets, and sparkle marks on the
  labels.
- **Footer — Epilogue.** The closing line of the journey.

---

## The CSS-only tool box (short list)

- **CSS variables (`:root`):** all colours, fonts and sizes live in one place.
- **Grid and Flexbox:** arrange cards, columns and rows.
- **Pseudo-elements (`::before`, `::after`):** corner brackets, the `+` key, the
  timeline line, the arrow markers.
- **`@keyframes`:** float, halo, shoot, twinkle, pulse, fade-up, panel open,
  meter growth, the top progress bar, coin spin, gate spin, scan sweep, puzzle
  float, piece drift, slot glow, cursor blink, time tick, time rewind, HUD
  float, HUD scan, status pulse, level-up arrow, ember rise and orb float.
- **Fonts:** Unbounded for headings, Sora for body text, Chakra Petch for labels,
  chips and code.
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
only one project drawer open at a time. Each section has its own look: deep space
in the hero, a gold estate with a floating jigsaw puzzle in About, a violet
stopwatch that rewinds on hover in Education, a forge with rising embers in
Projects, a lime system HUD with a floating status window in Skills, and a
floating message crystal in Contact. The page shows my skills in Python,
HTML, CSS and AI Agents, and my work in AgriTech, robotics and voice AI."
