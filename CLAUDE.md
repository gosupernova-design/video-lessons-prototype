# Video lessons – floating card prototype (Supernova)

Clickable prototype of the new Supernova video lesson: Nova teaches **prepositions of time** through
short videos, with a dark "floating card" at the bottom for headings, rules and questions.

Live version: https://claude.ai/artifact/BnPgLS6M9qcccWT4ikP8M8
Figma: file `G4v8PK7CVSaM2HdydtKviN`, section node `5164:240` (lesson screens);
file `1byavCvSNCNbLo3riKzIzY`, nodes `3112:8722` (start lesson) and `3091:25197` (LEARN transition).

## Files
- `index.html` – the default page of the repo: only redirects to `I-were-v3.html` (keeps ?query and #hash). Edit I-were-v3.html, not this.
- `I-were-v3.html` as default page: the only design switch left is MCQ hint (V2 by default). Removed Dec 29 2026 (still in `I-were.html`):
  Screen 3 V1 (intro title card), Screen 4 V2 / V3 (pill and stacked cards), the Quiz pill and the last-screen rule card. Intro is now only the
  CTA bar (`text-card` class), same as the rule screens.
  Panel "View" → User flow / Documentation (`setView`; `#docs` in the address opens it directly, wide screens only). Documentation = the UI cards of this
  lesson in a grid (`DOCS`, `renderDocs`): progress bar, CTA bar, MCQ, MCQ + rule picture, MCQ + rule loading, MCQ + rule text, right answer, wrong answer,
  Great job. Cards use the real `cardHTML` + CSS, and sizes / fonts / colours are read from the drawn card, so they follow design changes
  and the panel switches. Keep the text minimal: 3–5 short rows per card. Opening it pauses the lesson; User flow restarts the current step.
  Panel "Wireframe" Off / On (saved as `wfModeV3`, default Off; ported from tamil.html): in User flow an annotated wireframe of the current screen sits left
  of the phone (`renderWF`: zones with pt and % on the ruler, dashed red line = 34pt safe area, live card copy that follows the rule opening and answers);
  in Documentation it switches every card to its wireframe (same switch as Design / Wireframe next to the title, `docWire`). Red bands = paddings and gaps,
  measured from the drawn cards to the nearest 0.5pt (`annotateWire`, `annotateEdges`). The status bar safe area (44pt) is the red zone on top.
- `tamil.html` – the Tamil "Opinions & Feelings" demo (was index.html until Dec 28 2026; notes below that say "index.html" mean this file), phone-only on phones, with a step-by-step
  panel beside the phone on wide screens (click a step to jump; questions open to x.0 / x.1 / x.2). Built-in defaults:
  Quiz progress circles, Image rule cards, 👍 Delight. `demo.html` redirects here so old links keep working.
- `v2.html` – V2 of the lesson, in Hindi (copy of index.html: same 14 screens, cards and panel; Hindi card text from the
  Hindi POC script; screen 7 options are "I feel nervous." / "I think the book is boring."; screen 14 is a Wrap-up card,
  "Next lesson"). New Hindi videos go in the `HI` block near the top of the script: one slot per video, named after the
  V1 constant (`V_INTRO`, `V_MCQ_OPI_Q`, …); an empty slot plays the Tamil V1 video as a stand-in (`hi()`). The panel
  has a V1 Tamil / V2 Hindi switch (`.lesson-sw`) on both pages. Changes to index.html are not copied to v2.html
  automatically – apply them to both.
- `I-were.html` – the 3-video "I wish I were…" lesson. Wide screens show the step panel on the right (as in index.html: card-type
  tags, click a step to jump, the quiz opens to 5.0 / 5.1 / 5.2, Restart flow; hidden on phones; `fit()` leaves 300 for it).
  The first video (Intro) has the title card from index.html (Generic Content Intro: icon on the top edge, centred
  grey "CHAPTER" label (Onest SemiBold 14, #8C94AE) above "I wish I were…", no subtitle, Let's start!, 320 × 200, 20pt sides, 18pt above the bottom like the quiz card). Generic content (text cards, e.g. Rule 1 "Understood!") uses the same CTA bar as
  Screen 3 V2 (Figma `6167:24557`): full-width #12151E strip, 129pt, square, green #61D1A2 288 × 50 pill, Onest Bold 16. The start screen's
  START LESSON button is square too. The MCQ sheet keeps its rounded top corners and pill options.
  The quiz card floats: 9.5pt / 10pt from the sides, 9pt above the bottom (halved), 30 radius, 40 / 19 / 34 inner padding. Its options wrap to 2 lines
  (66pt pills; card 393pt) since the long answers no longer fit one line at that width.
  QUIZ pill (Figma `6173:24716`): 89 × 32 #5672FB pill, radius 27.6, centred on the card's top edge; yellow "?"
  (`assets/i-were/quiz-q.svg`, tilted −9.8°, keeps the drop-and-wiggle entrance) + "QUIZ" Onest SemiBold 18 white.
  Above the question the MCQ shows a rule recap, same UI as index.html's "Rule pic: Above Q": `assets/i-were/rule-wish-ex.png`
  ("Rule: I wish [subject] were… / Ex: I wish it were Sunday", 1296 × 444; all three states use it) in the lilac paper frame with a "Rule 1" pill (3 / 8pt padding, 17pt tall),
  then a 1px 20%-white line, then the question (set per step with `ruleImg` / `ruleN`). Every gap in the quiz card is 20pt
  (no extra margin around the options, so question → options and options → Next are 20pt too); card is 497pt.
  Screen 4 (Rule 1) V2 (panel switch "Screen 4 (Rule 1)" → V2): V1 plus one blue pill at a time, same style as the V3
  label tab (102 × 32 #5672FB, radius 4, Onest SemiBold 18 white): Scenario1 at 2 s, replaced by Rule 1 at 9 s, replaced
  by Example at 20 s (times from `cardsV3`); pops in on each change. Each pill has its own x / y (top-left, in screen pt;
  default 11 / 360) set in the panel's "Pill position" rows (shown only with V2; ▶ jumps to that pill) or by dragging
  the pill on the phone; saved in localStorage as `s4Pills`. "Copy values" copies them as JSON to hard-code into
  `PILL_DEFAULT`; "Reset" restores the defaults.
  Screen 4 (Rule 1) V3 (panel switch "Screen 4 (Rule 1)", V1 / V2 / V3, saved as `s4Mode`, default V1): three cards stack
  over the video as Nova reaches each part – Scenario1 at 2 s, Rule 1 at 9 s, Example at 20 s (`cardsV3`, `at` in
  seconds, synced to the video's currentTime so seeking/replay works). Figma `6173:24762` / `6173:24772` / `6173:24809`:
  338 × 158 white, 3pt #5672FB border, radius 10, content image (`assets/i-were/v3-*.png`) centred; 102 × 32 #5672FB
  label tab (radius 4, Onest SemiBold 18 white) straddling the top-left edge. Scenario1 starts at the bottom of Nova's
  hand (card top 376, tab from 360) and stays there; Rule 1 (413) and Example (450) land 37pt lower each, in front; each
  rises in from 40pt below its spot with a fade (.45 s). Example ends at 608, 63pt above the CTA bar.
  The cards are tappable: a tapped card stays in its own spot but is raised above the others and highlighted (soft
  blue 4pt ring, 4pt lift; `scSel`). While a card is selected, the rest of the screen is dimmed with 10% black
  (`.sc-dim`, over the video, other cards, progress bar and CTA bar); tapping anywhere on the dim, or the card again,
  clears it. A newly reached card (or seeking) clears it too.
  The last screen is always the Great job card; its CTA reads "Practice Theory". Panel switch "Last screen: rule card"
  (Off / On, saved as `lastRule`, default Off): On shows the rule card (same UI as the MCQ rule recap – rule picture in
  the lilac paper frame with the "Rule 1" pill, 288 wide) between the text and the CTA, 24pt each side; the card grows
  from 182 to 315pt. Set per step with `ruleImg` / `ruleN` on the done card.
  Videos fill 100% of the screen width (object-fit contain; nothing cropped): the 9:16 video is 360 × 640 and on every
  screen its bottom sits on the line where the Screen 3 V2 Continue bar starts (671pt), so it runs 31–671pt; the lilac
  background fills the rest.
  Intro and Rule 1 use the new local videos `assets/i-were/intro.mp4` (23 s) and `assets/i-were/rule1.mp4` (24 s),
  1080 × 1920 (Dec 22); the old CDN URLs are kept in comments next to `V_INTRO` / `V_RULE`. MCQ, waiting, right/wrong and Outro are still CDN videos.
  Behind the videos is solid #DDBAFC, sampled from the videos' background; the Nova still
  (`assets/i-were-still.png`) is no longer used as a background or video poster.
  Last screen (Outro) uses a `done` card (Figma `QcCRm0MHLKZ5JRN6mEUKvZ` node `6152:23831`): floating #12151E card
  321 × 182 (30 radius, same spot as the quiz card), "Let's practise so that you don't forget." (Onest 16, centred,
  224 wide), "Practice Theory" CTA #3CDB9E Onest Bold; a yellow "Great job!" badge (#FFCC56, Barlow Condensed Bold 25.8,
  tilted −1.04°) on the top edge. Each time the card appears the badge pops in (scale .3 → 1.15 → 1 with a wobble,
  0.75 s after 0.15 s, `gjPop`) and a white shine sweeps across it once (`gjShine`, at 0.9 s).
  Progress bar: track #CC9DF8, fill #5672FB (also the right-answer flash and checkpoint circles). In I-were-v3 both right-answer sparkles are #5672FB too (were white and green).
  Quiz counter (as in index.html, `pbStyle = "questions"`): the bar is 200 wide with a numbered Ø 20 circle per quiz
  (here one, "1", at 75%); it fills blue and pops when the question is answered right, or once you move past it.
  Screen 3 V2 (panel switch "Screen 3 (Intro)", V1 / V2, saved in localStorage as `s3Mode`, default V1; I-were-v3 always uses V2):
  no icon or text, just a CTA bar (Figma `QcCRm0MHLKZ5JRN6mEUKvZ` node `6167:24557`): full-width #12151E strip, 129pt tall
  on the bottom edge, square, with a 288 × 50 #61D1A2 pill (radius 64) 27pt from its top, "Continue" (`btnV2`) in Onest
  Bold 16 #12151E. Locked until the video ends: the usual disabled look (#333952, grey text).
  On wide screens the phone has an iPhone outline (`.device`: 14pt black bezel, 48pt screen corners, side buttons, white
  home indicator; no Dynamic Island since the close button and progress bar use that strip). `fit()` leaves 36pt for it.
- `I-were-v3.html` – the expanded 13-step "I wish I were…" lesson (three rules, two questions each; all videos on the CDN).
  Same UI as `I-were.html` (notes above apply); changes to one page are not copied to the other. Differences:
  - Status bar safe area: the top 44pt (`SAFE_TOP`) stay empty (no status bar is drawn); close is at 52, progress bar at 60, replay at 98.
    The close cross is dark #12151E (`assets/close-dark.svg`; the other pages keep the grey `close.svg`).
  - Next is active as soon as a question is answered, right or wrong (no waiting for the feedback video). Tapping it early also clears flying 👍.
  - Rule picture: until it has loaded the box keeps its size and shows a blue spinner (`.rl-paper.loading`); if it fails to load, the rule,
    its line and the Show Hint pill are left out (`dropRule`). Text rules (2 and 3) have no line between rule and question.
  - Ends on the same Outro / Great job card and video as I-were.html.
  - Rule recap on all six questions: `RULE_1` is the picture `rule-wish-ex.png`; `RULE_2` / `RULE_3` are text (`ruleText`,
    `.qz-rule-txt`; `[ ]` = blue, `**bold**`) worded from the end of their rule videos. Swap for `ruleImg` when pictures exist.
  - Intro button reads "Let's Start" ("Continue" on I-were.html).
  - MCQ hint = the rule recap. Panel switch "MCQ hint" (`setHintMode`, saved as `hintMode`, default V2):
    V1 rule card (+ 1px line for a picture rule) above the question, always shown; V2 the same, but only once the question video ends;
    V3 a quiet "Show Hint" pill (28 tall, #5672FB at 16%, #A3B3FF Onest SemiBold 13) just above the options when the video
    ends, and tapping it opens the rule card in its place (between question and options, no line). The card grows upward
    (`growCard`); options and Next do not move. V2 / V3 show nothing if the question is answered first; once shown they stay.
  - No QUIZ pill (I-were.html shows it, in blue); card top padding is 34.
  - Rule pill is the blue pill from Figma `lhC3GhfNXX7qC0gHKbHMYM` node `2036:963` without its bulb icon, scaled to 1/3
    (27 tall, width hugs the label, #5672FB, Onest SemiBold 14.67 white); the rule box has an even 2pt #5672FB outline.
  - Question text is 26pt / 31 (24 on the other pages).
  - Answer option text is Onest Regular (400) and keeps 24pt side padding in every state; the right-answer tick is 45pt
    (top −14, right −18).
    I-were.html still has SemiBold, a 12pt left padding on the right answer and a 36pt tick.
- `prepositions.html` – the original "Preposition of time" prototype with the full control panel (Progress, Before,
  Card, Content, Clip, Delight). Most notes below describe this file; index.html is a copy with demo overrides.
- Each page is HTML + CSS + JS in one file. No build step.
- Bottom safe area: every floating card (all types, both pages) sits `--safe-bottom` = 34pt above the bottom of the
  360×800 frame. 34pt is the iOS home-indicator inset (iPhone X and later) and also covers Android gesture navigation
  (24dp typical, up to 48dp). Change it in one place (`:root{--safe-bottom}`; index.html also has `SAFE_BOTTOM` in JS).
- Wireframe (index.html, panel toggle "Wireframe" Off/On, saved in localStorage as `wfMode`, off by default): an annotated
  wireframe of the current step to the left of the phone, like the Figma spec — 1 Top bar (close + progress), 2 Video,
  3 Floating card, 4 Safe area — with a pt ruler on its left. It measures the live phone (`renderWF`), so it follows each
  step, card height and answer state. Hidden on phones.
- Section titles "Progress Bar" and "Cards" are 28pt with a divider line above Cards; no grey descriptions,
  card notes or Design / Wireframe captions in either section.
- Progress Bar section (index.html, `progSpecHTML` / `wireProgSpec`, just above Cards): design: ▶ Replay of the Advance and Right answer (cheer) animations with timed steps, and a
  wireframe with sizes (close 24 × 24 at 16 / 22, track 200 × 8 centred at 30, circles Ø 20) plus a details list.
- View switch (index.html, control panel, `setView`, saved in localStorage as `view`, default User flow): User flow
  shows the phone (and its wireframe); Documentation shows the Progress Bar, Cards and Edge Cases sections instead,
  pauses the video and re-measures the sections. Clicking a step in the panel switches back to User flow.
- Before / After (index.html, panel toggle Off/On, `setBaMode`, saved in localStorage as `baMode`, off by default; hidden
  on phones): in User flow, the old app screen (`#before`, "Before" label) sits left of the phone ("After" label), and the
  wireframe sits between them when it is on. `fit()` makes room for it (+400 wide, +72 tall for the labels). Screens come
  from `beforeFor()`: Generic Content Intro and Generic content → `intro.webp`, MCQ → `quiz.webp` / `quiz-wrong.webp`
  (x.2), Rule → `rule.webp`. Start and LEARN show a "No before screen" placeholder.
- Cards section (index.html, in Documentation) –
  1.1 Generic Content Intro (title card, screen 3: icon on the top edge, centred title and subtitle, fixed 222pt) and
  1.2 Generic content (text card, screen 4) stacked in the first column, 2 MCQ, 3 Rule card with image (`num` on each
  `SPEC_CARDS` entry sets the order; cards sharing a whole number go in one `.sp-stack` column). Section numbers are white circles with
  dark text (also the phone wireframe's 1–4). Order: "Cards" title, Design / Wireframe
  toggle on the left (`setSpecShow`; opens on Wireframe when the panel's Wireframe switch is On, Design when Off,
  and follows that switch), the three cards (Height box with Fixed / Dynamic, current height + %, max meter
  and Try samples; then the design, or the card wireframe). The MCQ design also shows its Right answer and Wrong
  answer states, each with a ▶ Replay of its animation and the timed steps (sound, 1.1 pop / shake, colours, options
  288 → 270, tick, 👍 to the bar, Next active 1 s before the feedback video ends). One shared "CTA · disabled" sample
  sits below the cards (design only) instead of one per card, then the "Card height as % of
  screen height" table (`DEVICES`). Cards are bottom-aligned: each sits in a 352pt slot (`SPEC_SLOT`; space above it = 352 − its
  height, `marginTop` set in `renderSpecCol`) and column headers / Height boxes are equal height, so all three share one
  bottom line and a taller Try sample grows the card upward. Clicking any part of a card (or its wireframe) opens a popover with its font,
  weight, size / line height and colour, or fill / outline / size / radius for boxes, read live from the rendered card
  (`renderSpecs`, `SPEC_CARDS`, `spDescribe`). Clicks are matched by position, since disabled buttons get no clicks.
- Edge Cases section (index.html, `EDGE_CASES` / `renderEdgeCases`, after the Cards section): one block per edge case –
  number + name, "today → edge" height, a short description, the design and the annotated wireframe side by side, and
  under the wireframe its vertical stack (e.g. "36 TP · Question 58 · 16 · Option 64 · … · 36 BP = 352 pt"), all
  measured live. Cases: 1.1 2-line title + 3-line description (222 → 276), 1.2 body filled to just under 320 (no scroll;
  stops at 309 with ~215 chars), 2 MCQ 2-line options (320 → 352), 3 Rule tall picture 290 × 130 (230 → 287).
- Card side spacing (index.html): every floating card (Generic content, Quiz, Rule, Title, All rules) sits 20pt from
  each screen edge (320pt wide on the 360 frame) with 16pt inner side padding; every row (title, body, options,
  picture, CTA) spans the 288pt content width, so it sits 16pt from both card sides (the quiz question is 288 wide).
- Card paddings: every card has 36pt top and bottom padding (above the title / tag area and below the CTA), except
  Generic content (1.2), whose top padding is 24pt (the only exception; 197pt today). Generic content: title, 16pt, body, 24pt, CTA (`.hint` margin 15 + line leading = 16 visible). Rule card (image):
  tag, picture, 36pt, CTA (no min-height, so no extra space above the CTA).
- Card heights (`--card-max-h` = 320pt = 40% of the 800pt screen, `CARD_MAX_H` in JS): the Quiz card is fixed at
  320pt = 36 + 2-line question 58 + 16 + option 48 + 12 + option 48 + 16 + Next 50 + 36. Question, options and Next stay
  together at the bottom; a 1-line question leaves its spare 29pt in the top padding (65pt). 320pt is the max for every
  other card. Generic content cards grow with their text up to 320pt (197pt today); past that the text scrolls inside
  and the CTA stays put. Rule cards with an image grow with the picture (always 288pt wide, height from its aspect
  ratio) up to 320pt (230pt today); past a 162pt picture (320 − 36 − 36 − 50 CTA − 36 gap) the frame stops growing
  and the picture scrolls inside it, still 288pt wide. Heights are also given as % of the screen height (`pctH`,
  `SCREEN_H` = 800): in the phone wireframe ruler, each card's Height box, the popover, and the `DEVICES` table (what a
  320pt card is on common phones – iPhone SE 667 → 48%, iPhone 15 852 → 37.6%, Galaxy S24 780 → 41%, … – and what a
  40% card would be in pt). Try samples: 1.1 Ideal / Edge · 2 + 3 lines (2-line title, 3-line subtitle: the intro card's 222pt is a
  min-height – 36 + title 34 + 6 + subtitle 2 × 20 + 20 + CTA 50 + 36 – so the edge case grows it upward to 276pt / 34.5%);
  MCQ Ideal / Edge · 2-line (options wider than one 240pt line – `optTextW` > 240 – wrap and grow
  48 → 64pt, so the quiz card's 320pt becomes a min-height and two 2-line options make it 352pt / 44%, shown in orange as
  "+32 over max 320"; today's options all fit one line, longest 237pt); text Short / Long / Max; rule Short / Medium / Tall ("Hint image" placeholders from
  `spPic`, 290 × 70 / 90 / 130, shown at the 288pt content width → 70 / 89 / 129pt tall).
- Character limits (measured in the page with English text; Tamil / mixed script runs shorter). No scrolling, so keep
  content inside these. MCQ question (Barlow Condensed 24): ~35 chars a line, ≤ 65 for the 2 lines the 320pt card fits.
  MCQ option (Onest SemiBold 16): ≤ 30 chars stays one line even after it shrinks to 270 (33 fit at 288, 31 at 270);
  edge case ≤ 60 chars for two lines (card 352pt). Option text is always left-aligned, also when it wraps. Generic content at the 320pt max (title Onest 20/26 ~30 chars a line,
  body ~36 a line): 1-line title (≤ 30) + body ≤ ~215 chars (6 lines), or 2-line title (≤ 55) + body ≤ ~175 (5 lines).
- The Cards section renders the real card classes, so every spacing / height change made there is also what the live
  video flow shows (checked on Intro, Generic content, Quiz and Rule steps: 20pt sides, 36 TP / BP, 34pt safe area).
- Card wireframes (`wireClone` + the `.wire` CSS skin): a copy of a real card with the same layout, text and CTAs, drawn
  as a wireframe – white card with a dark outline, dark text, grey option pills, dark CTA, tag and title icons as
  outlined circles, pictures as an X box labelled "Image · W × H pt". The Cards section shows it (card only, no state
  samples) when its toggle is on Wireframe; the phone wireframe uses it for the live floating card, so it follows the
  current step and answer state. Markers, measured from the laid-out card: `annotateWire` draws red bands with the
  size in pt for top / bottom padding (labelled "36 TP" / "36 BP") and every gap between rows (labels centred), two red dotted vertical guides at
  the content edges that every row lines up on, and the 16pt side padding labelled once per side on the CTA row;
  `annotateEdges` draws the 20pt bands between the card and the screen edges.
  On a Generic content (text) card it also adds a yellow comment above the card, "Exception · 24 TP – every other card
  uses 36 TP", pointing at the top band (Cards section and phone wireframe).
- Side panel steps carry a type tag: MCQ (blue), Generic content (grey, text cards), Generic Content Intro (lilac, title card), Rule k
  (yellow), Screen.
- Colour names (index.html, `:root` tokens; the Cards view shows the name next to each hex via `SP_NAMES`):
  UI/Green #3CDB9E (every green in the demo: CTAs, right answer, progress, ticks, practice screen), Orange #FFB74D
  (wrong answer), Primary Dark #12151E, Secondary-v2 #23293B, Surface-v2 #333952, White #FFFFFF, grey-V2 #8C94AE.
- `book-intro.html` – separate 360 × 360 animated screen: vector "Superfluency Method" book (CSS shapes, Source Serif 4)
  pops in → cover opens and 3 pages flip → photo (`assets/book-intro/friends.png`) hops onto the book → "Describe Past
  actions" + subtitle rise in. ~4 s, plays once; Replay button under it.
- `lesson-card.html` – iOS screen (390 × 844) with the "Describe Past actions" lesson card as a bottom sheet over a
  dimmed lesson map; the book component from `book-intro.html` (narrower pages, scaled .828) sits half outside the top of
  the card and plays its open/flip/photo-hop animation, then the title, 4 steps and "Start Lesson" rise in.
- `assets/` – Nova videos (`v1-…` to `v12-…`; Intro now uses `v1-intro-new.mp4`, old `v1-intro.mp4` kept), idle loop (`v5-idle.mp4`), icons, start screen image.

Run it: open `index.html` (or `prepositions.html`) in a browser, or `python3 -m http.server` in this folder.

## How the flow is set up
Everything is driven by the `STEPS` array near the top of the `<script>`. Each step is one screen:
- `screen: "start" | "transition" | "practice"` – special full-screen layers (no video).
- `video` – main Nova video. Plays automatically; muted until first tap (browser rule).
- `card` – floating card: `type: "text" | "rule" | "mcq" | "title"`.
- `title` card (Intro, Figma `QcCRm0MHLKZ5JRN6mEUKvZ` node `5618:11400`): round icon on the card edge, Barlow Condensed
  heading + subtitle (16px, Hinglish in Devanagari, Noto Sans Devanagari fallback). Icon is shown at 1.25x (60px). Icon pops in and the text rises in once as the card enters (no loop). CTA "Start" in neon green #42BA8C (progress-bar colour).
- `rule` card (Figma `QcCRm0MHLKZ5JRN6mEUKvZ` node `5622:11595`): "Rule k/N" badge (Figma `5852:1740`: 107x29 #333952 box, 5px radius, Onest SemiBold 14px white, book-with-bulb icon from `assets/rule-badge/`)
  (numbered automatically), bold rule + "Ex." line. Wrap words in `[...]` in `title` / `ex` to show them in blue.
  `tag: "Theory"` replaces the "Rule k/N" text (not counted in the numbering); leaving out `ex` shows the title only.
- `summary` card (screen 14, "All rules" recap before practice): one row per rule with a blue chip (at / on / in /
  none), the rule and its example; rows slide in once. CTA "Let's practise". No Figma frame yet – built in the Rule card style.
- `mcq` extras: `unlockAfterMs` (options tappable after N ms), `correctVideo`, `wrongVideo`.
- `mcq` = quiz card (Figma `QcCRm0MHLKZ5JRN6mEUKvZ` nodes `5606:10887` question, `5606:10922` right,
  `5606:10960` wrong): "QUIZ" tag (Figma `5721:21758`: pill 86×28 #333952, Onest SemiBold 14px white text at 34px from the left, same as the Rule badge); its icon SVG is inlined and only the "?" (path `#Union`) scales 1.5x → 1x and then wiggles abruptly once, like landing on a surface when the card appears (the card shape stays still), Barlow
  Condensed SemiBold 24px question. Each question has three states, listed as x.0 / x.1 / x.2 in a dropdown in the
  side panel; clicking x.1 or x.2 jumps straight to that answer and plays its video.
- `before` – path to the old app screen for that step (in `assets/before/`), shown on the left when the side panel's
  "Before / After" control is set to "Before + After" (saved in localStorage). Steps without one show a placeholder.
  Without `before`, `beforeFor()` picks by card type: every quiz → `quiz.webp` (x.0 and x.1) / `quiz-wrong.webp` (x.2),
  every rule card incl. Theory → `rule.webp`, summary → `practice.webp`. Intro uses `intro.webp`. Start, LEARN and the
  practice question have no before screen yet.
- `idleVideo` – loops after the main video (every question uses `QUESTION_IDLE` by default).
- `small: true, card: null` – "explaining" screen; auto-advances when the video ends.

Current order: Start → LEARN → Intro → Q1 → Theory (at, on, in) → Rule 1 (at) → Q2 → Rule 2 →
Q (day or date) → Rule 3 → Q3 (month or year) → Rule 4 → Q4 → Let's practise (all rules) → Practice question.

## Behaviour rules (agreed with the designer)
- LEARN transition: book icon is `assets/learn-book.svg` loaded inline (fetch) so the "A" and "a" jump one after
  the other on a loop; grey "Preparing your lesson..." under LEARN with three pulsing dots. Opened from file:// the icon
  shows without the letter animation.
- Every floating card has a 1px #23293B inside stroke (inset box-shadow, so inner layout is unchanged).
  Quiz cards instead have a 1px #333952 inside stroke (same as rule cards), no shimmer.
- CTA buttons are neon green #42BA8C, text Onest SemiBold 16px dark when active, #333952 when disabled; they turn active 1 s before the video ends (`CTA_EARLY_S`, checked on `timeupdate`; also for the right/wrong answer videos).
- Rule recap on MCQs (index.html, Figma `6067:16518`): an MCQ right after a rule card with a picture gets
  `card.ruleImg` and `card.ruleN` (set from the previous step after `STEPS`) and shows that picture in the rule card's
  lilac paper frame, 288 × 72, with a pill on its top edge reading "Rule 1" / "Rule 2" (#A3B3FF, Onest ExtraBold 11
  #333952, 11 tall, 4pt side padding, 6pt in from the left, 8pt above). Today: MCQ 11 (Rule 1) and MCQ 13 (Rule 2).
  Panel toggle "Rule pic" (`setRulePos`, localStorage `rulePos`, default Below Q):
  - Below Q: question → 16 → 1px 20%-white line (`.qz-div`) → 16 → picture → 16 → options. 36 TP, card 425pt.
  - Above Q (`body.rule-above`, flex `order`): picture → 16 → line → 16 → question → options. 44 TP so the pill clears
    the QUIZ icon, card 433pt.
- QUIZ pill icon is drawn at 80% of its Figma size (`.qz-ico span` scale .8, same centre), on every quiz card.
- Generic content cards (index.html, `text` cards with a video, `cardAfterVideo()`): the card stays hidden while Nova
  speaks and slides in when the video ends, with its CTA already active. Replay hides it again until the replay ends.
  Other cards (intro, MCQ, rule) still enter with the video.
- Once the main video has ended and the CTA is active, a shimmer sweeps across the CTA on a loop (`shimmerCta`) – white sweep on the neon green CTAs;
  it stops if the video is replayed. On questions it starts after the right/wrong video ends.
- On questions, Next is shown greyed out until an answer is picked, then turns active
  3 s after the right/wrong video starts.
- Right answer: a short two-note chime plays (Web Audio, `playCorrectSound`), the progress bar pulses to 2x height and back without moving and two sparkles pop on it (`cheerProgress`), option scales to 1.1x and back (.4 s), then outline #3CDB9E, green text, big tick pops in over the right edge, progress fill turns green.
- Wrong answer: a soft two-note falling "uh-oh" plays (`playWrongSound`), picked option shakes sideways once with outline #FFB74D; the right one turns green with the tick.
- Answer options shrink from 288 to 270 px wide once answered (as in Figma).
- Replay (top right, 36px #333952 circle with the #8C94AE icon `assets/replay-grey.svg`) replays the main video, then returns to the idle loop.
- Videos swap with two `<video>` players (`load()`), so there is never a purple flash.
- "Card" control in the side panel (saved in localStorage): default = #333952 1px outline + green Continue;
  Yellow = 1px #FFC700 outline + #FFC700 Continue with dark text (body class `rule-yellow`).
- "Content" control in the side panel (saved in localStorage, body class `rule-img`): Text (default) shows the
  "Ex." line; Image hides the title and "Ex." text and shows only the rule's `img` (`assets/rule-images/rule1–4.png`) in a 288px frame (CTA width,
  image at 100% width, height follows the image) with an outside stroke #A3B3FF (2px left/top/right, 5px bottom) and
  4px radius. Optional (side panel "Clip" → On, saved in localStorage, body class `rule-clip`, off by default):
  a straight lavender paper clip (inline SVG, `.rl-clip`) grips the top edge near the left:
  the full clip sits behind the picture and only its inner loop is drawn in front. To catch attention
  the picture lifts 6px with a small wiggle once as the card lands (`rlNudge`; off with reduced motion). In Image mode the All rules recap (screen 14) shows the 4 rule pictures in
  the same frame instead of the text rows, in a scroll area (`.sum-imgs`, 214px): 2 fully visible, the 3rd cut off under a
  fade to #12151E, the 4th by scrolling; the fade hides at the end. Theory has no image, so it stays text-only.
- "Delight" control in the side panel (Off / 👍 / Tick, saved in localStorage as `delight`, off by default): on a right
  answer a 👍 emoji (or, with Tick, the green answer tick `assets/quiz-tick.svg`) pops out of the correct option and flies in an arc to the end of the progress-bar fill (`flyThumb`,
  ~1.1s, Web Animations); the bar's cheer and sparkles play when it lands instead of right away.
  How many fly grows through the lesson (`thumbCount`): question 1 → 1, then doubling (2, 4) capped at 4 (`THUMB_MID_MAX`),
  and the last question → 10 (`THUMB_FINALE`); e.g. 5 questions = 1, 2, 4, 4, 10. A stream is 120ms apart on slightly different arcs;
  the bar cheers on the first and last landing. I-were-v3 uses the same logic (6 questions = 1, 2, 4, 4, 4, 10).
- Progress bar has three styles, picked in the side panel's "Progress" control (Classic / Rules / Quiz, saved in
  localStorage as `pbStyle` = classic / checkpoints / questions). Rules: the bar is 200px wide and each numbered rule (Rule 1–4) is a numbered circle on it,
  placed where the fill ends on that rule's screen; it turns #42BA8C and pops when the fill reaches it (`buildCheckpoints`,
  `updateCheckpoints`). Quiz: the same circles numbered per question (1–5); a question's circle turns green and pops when
  it is answered right (with the bar's cheer, after the 👍 lands if Delight is on), or once the learner moves past it.
  index.html (the demo) has no controls: its style is set by `let pbStyle` (currently "questions"). Restart clears the bar.
- Progress bar counts only steps that have a video and moves one notch per screen: it grows to 1.5x height,
  the fill slides to the new width, then it settles back to 1x (`setProgress`).

## Open items
- "What comes before day or date?" question has no right/wrong answer videos yet.
- Start screen is a Figma export image; its banner still shows the past-tense picture.
- Rule 1 heading uses "at, on, and in" (designer said "the" – confirm).
