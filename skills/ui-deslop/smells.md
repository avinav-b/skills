# UI smells

Adapted from
[LLM UI Smells & How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb).

## The rule

A flourish is motivated only if it communicates state or guides attention to
something that matters. Gradients, borders, blur, glow, motion, badges, and
labels that exist because "modern software looks like this" are unmotivated.
Cut them.

If a design choice only exists to announce that the creator knew how to make
it, delete it.

## The smells

For each one: what it looks like, then the fix. The search hints are a
starting point for finding it in the source, not a substitute for reading
the screens.

### 1. Monospace eyebrows and tactical furniture

Tiny uppercase, letter-spaced, often monospace labels above headings or
cards: `01 — OVERVIEW`, `// SYSTEM STATUS: OPTIMAL`, `ACTIVE | 37 UNITS`.
They make a plain container look "technical".

Fix: delete them. The heading says what the section is. Monospace and
numbering are only for real terminal output, codes, and serial numbers.

Search: `uppercase`, `tracking-`, `letter-spacing`, `font-mono`, `monospace`,
`//`, `01`, `—`.

### 2. Context leakage

Copy that tells the user about the build, the architecture, the brief, or the
database instead of their task:

- "Built with Hugo. Written from Neovim."
- "All files processed locally in your browser" on an internal tool.
- "One campus. One app." (the client's brief, pasted onto the page)
- "Your upload is in the queue" / "Not processed yet" (the server's state,
  not the person's)
- `Save 3 contacts as known people` (a database value, `relation: known`,
  turned into a label)

Fix: read every string as the user. If they don't care, delete it. If they
need the information, say it in terms of what they're doing.

Search: the product's tech stack names, `client-side`, `locally`, `privacy`,
`powered by`, `built with`, `queue`, `processed`, and any enum or field
values that appear in UI strings.

### 3. Pulsing badges and fake telemetry

Status dots, pills, and badges for states that never change: `ACTIVE` on a
profile that's always active while logged in, `VERIFIED` beside your own
logo, `LIVE`, `SYNCED`, `SYSTEM READY` on static pages. Pulsing dots beside
things that aren't doing anything.

Fix: badges are for exceptional or changing states (`Disconnected`, `Error`,
`Syncing, 3 left`). Delete badges for the normal, permanent state. Only
animate one while a real background process is running.

Search: `animate-pulse`, `animate-ping`, `@keyframes`, `badge`, `pill`,
`status`, `live`, `active`, `verified`, `online`.

### 4. Purple and aurora monoculture

An indigo or violet primary nobody chose (`#6366f1`, `#8b5cf6`, Tailwind
`indigo-*`, `violet-*`, `purple-*`), 135° gradients, and big blurry gradient
blobs behind the content.

Fix: high-contrast neutrals with one deliberate accent that fits the brand.
Use a flat solid wherever a gradient isn't carrying meaning.

Search: `gradient`, `bg-gradient`, `from-`, `via-`, `blur-`, `blur(`,
`indigo`, `violet`, `purple`, `#6366f1`, `#8b5cf6`, `#a855f7`, `aurora`,
`glow`, `orb`.

### 5. Glassmorphism and unmotivated motion

Frosted-glass panels, backdrop blur, glows, scroll parallax, animated
borders, hover lifts on things you can't click, and entrance animations on
every section.

Fix: cut it unless it shows a state change or leads the eye to the primary
action.

Search: `backdrop-filter`, `backdrop-blur`, `box-shadow` with color,
`shadow-*-500`, `parallax`, `transform`, `transition`, `animate-`,
`framer-motion`, `motion.`, `IntersectionObserver`.

### 6. Fingernail cards and card inception

Cards with a notch or colored pill tab sticking out of the top edge. Cards
inside cards inside cards. A grid of identical rounded, bordered, shadowed
boxes (`repeat(auto-fit, minmax(280px, 1fr))`,
`border rounded-xl p-4 shadow-sm`) where everything gets equal weight.

Fix: separate content with spacing, dividers, and type hierarchy instead of
boxes. Make the primary content large and the secondary details compact, so
the layout says what matters.

Search: `rounded-`, `border-radius`, `shadow`, `card`, `auto-fit`,
`auto-fill`, `minmax(`, `grid-cols-3`. Count how deep bordered containers
nest.

### 7. Emoji and icon over-decoration

`🚀 Fast performance`, `✨ Smart workflows`, `💡 Pro tip`. An icon on every
heading, nav link, and bullet.

Fix: no emoji in headings or controls. Where an icon helps, use one
consistent single-weight set, and only where it adds clarity.

Search: grep for emoji, e.g. `rg -nP '[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]'`.

### 8. Performative marketing copy

- Verbs like elevate, supercharge, unleash, streamline, empower, unlock,
  transform, seamless, intuitive, effortless, cutting-edge, next-generation.
- "It's not just a dashboard — it's your command center."
- A sign-in screen with seven slogans.
- "Welcome back, Alex! ✨ Ready to unleash today's potential?"
- A hint beside a button that repeats the button: `Add a reference`, then
  "Add a reference to something whose value you know, then type its value."
- A disabled button labelled with an instruction: `Select items to import`.

Fix: literal, plain copy. "Assign bugs, track progress, and ship updates."
A screen title is a noun: "Projects", "Open tasks". Name buttons so they
need no explanation, then delete the explanation. Disabled buttons keep
their real label.

Search: each of the verbs above, `not just`, `—`, `welcome`, `ready to`,
and any helper text sitting next to a button.

### 9. The "tasteful AI" over-correction

Dodging the purple look by landing on the other statistical average:
oatmeal or cream background (`#FBF9F5`), a high-contrast editorial serif
(Fraunces, Playfair, Cormorant, Instrument Serif) with JetBrains Mono,
terracotta, clay, or sage accents, and `//` on headings.

Fix: match the design to the product and its users. An inventory tracker
shouldn't look like an apothecary catalogue.

Search: `Fraunces`, `Playfair`, `Cormorant`, `Instrument Serif`,
`JetBrains Mono`, `cream`, `sand`, `terracotta`, `clay`, `sage`, `#FBF9F5`.

## Final checklist

| Check | Passes when | Fails when |
|---|---|---|
| Motivation | Every animation, gradient, and border shows state or hierarchy. | "It looked too plain without it." |
| Eyebrows | Mono and numbers appear only on real output or codes. | `01 // OVERVIEW` above an H2. |
| Telemetry | Badges only for changing or exceptional states. | Pulsing dots on static things. |
| Leakage | Copy is about the user's task. | "Processed client-side in your browser." |
| Voice | Plain nouns and verbs. | Elevate, unleash, supercharge, seamless. |
| Containers | Space and type contrast structure the page. | 12 identical bordered cards in a grid. |
| Icons | One consistent set, each with a job. | Emoji on headings and buttons. |
