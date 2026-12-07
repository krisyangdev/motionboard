**English** | [简体中文](README_CN.md)

# Motionboard

Make launch videos and motion graphics with your coding agent (Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot): a free HyperFrames skill with 120 shot recipes (match cut, logo reveal, kinetic typography, liquid glass effect, typing animation and more), each rebuilt in code from Apple, Linear, Figma and other launch films. Style recipes cover glitch and datamosh, VHS, film grain and TV static, lower thirds, Ken Burns, claymation stop motion, speed lines, whiteboard and hand-drawn animation.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor%20%C2%B7%20Gemini%20CLI%20%C2%B7%20Copilot-d97757)](#install)

[motionboard.app](https://motionboard.app) · [All recipes](https://motionboard.app/#recipes)

[![The Motionboard launch film, built from six recipes](assets/readme/film.gif)](https://motionboard.app)

Ask your agent to "make a launch video for my product", "add a match cut between these two screens" or "animate our logo reveal", and it builds the shot in code and renders an MP4 (or ports the motion to your website). Motionboard breaks real launch films down into 120 shots. Each shot is recreated in code as a ~10 second [HyperFrames](https://github.com/heygen-com/hyperframes) film (HTML and GSAP rendered to video), and the website shows every original next to its recreation. The skill gives your agent all 120 recipes, so it can make one shot or plan and build a whole launch film for your product.

[![Motionboard launch film, made with the Motionboard skill](https://media.motionboard.app/launch-motionboard-motionboard.jpg)](https://media.motionboard.app/launch-motionboard-motionboard.mp4)

The same three products, with the films from HyperFrames and brag next to ours: [launch video examples](https://motionboard.app/guides/launch-video-examples/).

Requirements: Node 22+, HyperFrames (`npx hyperframes`), ffmpeg.

## Install

```sh
npx skills add krisyangdev/motionboard
```

The command detects the coding agents on your machine and installs into each one. To pick one agent:

| Agent | Command | Folder |
| --- | --- | --- |
| Claude Code | `npx skills add krisyangdev/motionboard -a claude-code` (or the plugin below) | `.claude/skills/` |
| Codex | `npx skills add krisyangdev/motionboard -a codex` | `.agents/skills/` |
| Cursor | `npx skills add krisyangdev/motionboard -a cursor` | `.agents/skills/` |
| Gemini CLI | `npx skills add krisyangdev/motionboard -a gemini-cli` | `.agents/skills/` |
| GitHub Copilot | `npx skills add krisyangdev/motionboard -a github-copilot` | `.agents/skills/` |
| OpenCode | `npx skills add krisyangdev/motionboard -a opencode` | `.agents/skills/` |
| Others | see the [skills CLI agent list](https://github.com/vercel-labs/skills#supported-agents) | |

Add `-g` to install globally.

Or hand the link to your agent:

> Install this skill: https://github.com/krisyangdev/motionboard

Agents installing for a user: run `npx skills add krisyangdev/motionboard -g -y` (global, no prompts). If the skill is not available in the current session yet, read `SKILL.md` at the path the command prints (usually `~/.agents/skills/motionboard/`) and follow it.

In Claude Code, add it as a plugin:

```sh
/plugin marketplace add krisyangdev/motionboard
/plugin install motionboard@motionboard
```

Manual install (the `~/.agents/skills` link serves Codex, Cursor, Gemini CLI, GitHub Copilot and OpenCode):

```sh
git clone https://github.com/krisyangdev/motionboard.git ~/motionboard
ln -s ~/motionboard/skills/motionboard ~/.claude/skills/motionboard
ln -s ~/motionboard/skills/motionboard ~/.agents/skills/motionboard
```

## Use

| Say | What happens |
| --- | --- |
| Make a launch film for my product with Motionboard. | The agent reads your product, proposes a 4 to 6 shot storyboard with preview links, waits for your OK, builds each shot and joins them into one MP4. |
| Make a launch film for https://your-product.com with Motionboard. | One command, no questions: the agent captures the page, writes a brief, picks five recipes, builds and renders each one, and joins them into a 22 to 32 second MP4. |
| Use the match-cut recipe to go from my logo to the app. | The agent builds that one shot with your brand and UI, renders it, and checks it against the preview. |
| Make the Tilted UI with Depth of Field shot for this landing page. | The agent ports the recipe's GSAP timeline into your site as a hero animation. |

Each recipe page on [motionboard.app](https://motionboard.app) has a copy button that gives your agent one line: install this skill, then make that shot.

## Recipes

120 recipes, grouped by where they sit in a launch film.

<!-- recipes:start -->

### Opening (24)

| Recipe | Shot |
| --- | --- |
| [Light Reveal](https://motionboard.app/recipes/light-reveal/) | A light reveal brings a subject out of darkness by raising the light on it, starting from a pure black frame. Here the product appears on exposure alone with a barely perceptible push-in, and the closing shot runs the same move in reverse. |
| [Showcase Wall](https://motionboard.app/recipes/showcase-wall/) | A full-screen wall of work cards drifts diagonally at constant speed while slowly scaling up, then accelerates into one card at the end. |
| [Word-by-Word Text Highlight](https://motionboard.app/recipes/word-by-word-text-highlight/) | Words in a small centered line brighten from gray to white one at a time, and the text never moves. |
| [Typing Animation (Typewriter Effect)](https://motionboard.app/recipes/typing-animation/) | A typing animation (typewriter effect) shows text one character at a time with a cursor at the end of the line. This one types at uneven human speed, backspaces over a typo, then deletes and retypes. |
| [Branching Growth](https://motionboard.app/recipes/branching-growth/) | A branching growth animation starts from one dot that splits into branches, layer by layer, until a network fills the frame. A second form doubles the item count on every beat. |
| [Iris Transition](https://motionboard.app/recipes/iris-transition/) | An iris transition, also called an iris wipe or circle wipe, shows or ends a shot through a circular mask. In this version the circular window stays fixed, cuts rapidly between images and jumps in size with the rhythm. |
| [Line Boil Effect](https://motionboard.app/recipes/line-boil-effect/) | Line boil is the shimmer you see in hand-drawn animation when every frame is traced again, so outlines wobble even when the picture is still. This recipe produces it in code by redrawing every line with a small random offset every 4 frames. |
| [Text Behind Object Effect](https://motionboard.app/recipes/text-behind-object-effect/) | A giant headline sits behind a product window and the window covers its lower edge. The window holds still while each feature swaps the headline: the old word sinks behind it, the new word rises from behind it, and the app content changes on the same frame. |
| [3D Ribbon Text Animation](https://motionboard.app/recipes/3d-ribbon-text-animation/) | A 3D ribbon text animation folds a two-line title into zig-zag ribbons that multiply into a field of rows. Wide arrow bands then sweep past the camera, and the last band wipes to the product UI. |
| [One Word per Cut](https://motionboard.app/recipes/one-word-per-cut/) | One line is split into one word per shot. Each word sits at the center of the frame over a different product screen, file-name captions follow, then the full line lands on a cream card before the wordmark. |
| [Lens Flare Effect](https://motionboard.app/recipes/lens-flare-effect/) | A smartwatch on black. A long thin blue streak sweeps across the frame with a chain of chromatic ring and hexagon ghosts placed opposite the source along the line through the frame centre. The title Aster Series 2 rises, a smaller flare crosses it from right to left, and a short lockup closes the film. |
| [Star Wars Text Crawl](https://motionboard.app/recipes/star-wars-text-crawl/) | A line of cool-blue text fades in and out on black, then a justified block of cream text with a kicker and a title recedes up a tilted plane over a starfield, the stars rise when the crawl ends, and the Kestrel lockup appears. |
| [Netflix Intro](https://motionboard.app/recipes/netflix-intro/) | A violet letter K builds from three folded ribbon strokes. The camera dives into the stem, which splits into thin vertical strands of light that turn from violet to a full spectrum and streak across the frame. The strands lock into a colour bar, the camera pulls back to show the K again, and the Kite lockup holds at the end. |
| [Title Sequence](https://motionboard.app/recipes/title-sequence/) | Black, paper and orange cards cut on a steady beat: an orange bar and paper bars carry Fieldnote presents, a circle carries a release by the Fieldnote team, a black wedge splits the frame for three names and a pole carries design by. Columns of colour fill the frame, then the Fieldnote title lands and holds still. |
| [Gradient Text Animation](https://motionboard.app/recipes/gradient-text-animation/) | A two-line headline, Ask anything. See it answered., is revealed from left to right through a blurred edge while a blue, violet, pink and orange gradient keeps drifting through the letters. The headline shrinks up, a search box types a query under it, and the answer's first line arrives with the same sweep before the Lumen lockup. |
| [Aurora Background](https://motionboard.app/recipes/aurora-background/) | A full-frame pink, violet and blue aurora drifts on a near-black background while the words Build, your, next, idea and with cut in one at a time, each in white at 250px. The word Bloom arrives with the aurora at its brightest and clears, and then a flower mark, the wordmark and a tagline settle over the calmer aurora. |
| [Signature Animation](https://motionboard.app/recipes/signature-animation/) | A handwritten hello writes itself in white over a warm, softly blurred room, stroke by stroke, with a faint shadow under the pen line. A sans line fades up under it, the footage darkens, and the word moves up above the Wren lockup. |
| [Rotating Text Animation](https://motionboard.app/recipes/rotating-text-animation/) | One sentence, One AI tool to, ends in a pill whose phrase rolls up and out with a short blur while the next one rolls in from below. The pill resizes to each phrase, the last roll lands on do it all, and the sentence moves up for the Quire lockup. |
| [Selection Box Animation](https://motionboard.app/recipes/selection-box-animation/) | A title, Captions that keep up, sits in a blue selection box with eight handles on a dotted canvas. A cursor drags the right handle in and the text re-wraps to two lines and then three, then drags the corner out and the text returns to two lines at a larger size. The box fades, the type shrinks into a tagline and the Glyph lockup settles. |
| [Lower Third Animation](https://motionboard.app/recipes/lower-third-animation/) | A founder talks to camera in a studio. A coral bar grows at the bottom left, the name Maya Lindqvist reveals from behind a mask and the title Founder & CEO, Tessel rises under it. The strap leaves, a white topic pill slides in at the bottom right, and the footage dims behind the Tessel lockup. |
| [VHS Effect](https://motionboard.app/recipes/vhs-effect/) | A blue VCR screen with PLAY in the corner rolls into a phone showing a video diary app, with a large Rewind title beside it, all under tape noise and tracking bands. The display flips to REW, the picture rolls and the date stamp counts back to January 1, then the Rewind lockup settles and holds still. |
| [Earth Zoom Effect](https://motionboard.app/recipes/earth-zoom-effect/) | The Earth turns in orbit, then the camera zooms toward one coastline. A region map, a city map, a neighbourhood and a single roof open one inside another around a glowing dot, a pin drops on the roof and a card says Arriving in 9 min before the Porchlight lockup. |
| [Matrix Rain Effect](https://motionboard.app/recipes/matrix-rain-effect/) | Green glyph columns of three sizes fall on black. They slow, and bright cells in the middle lock in to spell CIPHERLINE. The rain falls away, the word becomes a Secrets panel whose values decrypt character by character, and the Cipherline lockup follows. |
| [Parallax Effect](https://motionboard.app/recipes/parallax-effect/) | A dusk landscape made of seven layers drifts sideways: stars, a low sun, pale mountains, blue-green mountains, pine hills, mist and dark foreground trees slide past each other at different speeds. The title Trailhead hangs between the mountains and the trees, a phone with a map and a dotted route rises from behind the hills, and the camera stops before the Trailhead lockup. |

### Product reveal (25)

| Recipe | Shot |
| --- | --- |
| [Device Push-in Focus](https://motionboard.app/recipes/device-push-in-focus/) | A line-art 3D laptop turns upright while closed, opens, pushes in on the keyboard, then pans from key to key in step with the option selected in the UI beside it. |
| [Macro Pull-out Reveal](https://motionboard.app/recipes/macro-pull-out-reveal/) | The camera drifts slowly across a surface at extreme close range, then one pull-back reveals the whole device or page. |
| [X-Ray Effect](https://motionboard.app/recipes/x-ray-effect/) | The internal structure and the outer shell cross-dissolve from the same camera position, then the camera pulls back to the whole device. |
| [Text–Object Interleave](https://motionboard.app/recipes/text-object-interleave/) | Text and object interleave in depth: type rises from behind the product, a device slots into a gap in a sentence, or a word passes through an object and comes out as another word. |
| [Outline-to-Solid Reveal](https://motionboard.app/recipes/outline-to-solid-reveal/) | A wireframe or light-drawn outline appears first, then fills into a solid shape or material. |
| [3D Tilted UI with Depth of Field](https://motionboard.app/recipes/3d-tilted-ui-depth-of-field/) | A UI plane tilted 10–15° and shot up close, with only the active row in focus and the rest blurred. |
| [Dock Arrival](https://motionboard.app/recipes/dock-arrival/) | An animated Dock shows a new app arriving: a magnified macOS-style Dock opens a gap, the icon grows into it with one small spark, and a cursor click opens the window. |
| [Fluted Glass Effect](https://motionboard.app/recipes/fluted-glass-effect/) | A laptop screen is split into 28 vertical glass ribs. Light streaks rise through the ribs and settle into a big word. The camera then pushes into the screen, the word lifts out, the title rises in, the glass flattens and the blur clears into a lockup with only a few faint ribs left at the screen edges. |
| [Dolly Zoom Effect](https://motionboard.app/recipes/dolly-zoom-effect/) | The camera backs away while the lens zooms in, so the phone holds its size in frame, the perspective behind it flattens, and the hall collapses into one wall of dashboard. |
| [Count Up Animation](https://motionboard.app/recipes/count-up-animation/) | One very large number rolls up digit by digit, fast at first and settling slowly on its target, with a small uppercase kicker above and a one-line label below. The same move then runs inside a dashboard card with a sparkline drawn in step, and last on a closing stat with a strip of ticks. |
| [Rack Focus](https://motionboard.app/recipes/rack-focus/) | A large insight card sits sharp in the foreground with a blurred laptop behind it. Focus pulls to the laptop, the card softens and drifts away, a second card slides in from the right and takes focus back, and a last pull lands on the headline Every dollar, in focus. before the Corsa lockup. |
| [Exploded View Animation](https://motionboard.app/recipes/exploded-view-animation/) | A phone's cover glass, display, frame, logic board, battery, wireless coil and back glass separate in the air one by one while three callouts name the glass, the chip and the battery. The top three layers fade, the camera dives into the board and pulls out, and the seven layers close from the back up into the whole phone beside the Arden One lockup. |
| [Crash Zoom](https://motionboard.app/recipes/crash-zoom/) | A wide frame shows a laptop running a build with the line UP TO 18× FASTER BUILDS below it. The camera punches into the 18× in 0.4s and lands sharp with a shake on a 450px number and 41m 02s → 2m 17s, punches through it onto FASTER BUILDS, then crashes back out to the laptop, now showing Passed, before the Torrent lockup. |
| [Underline Animation](https://motionboard.app/recipes/underline-animation/) | The headline Meet the new Margin sits on paper and an orange hand-drawn underline draws under the word new. The film then moves to a document with a short checklist, where a yellow marker band sweeps behind one item and then a second, before the Margin lockup. |
| [Skeleton Loading Animation](https://motionboard.app/recipes/skeleton-loading-animation/) | A cursor opens the Updated menu on a sales dashboard and clicks Refresh now. The numbers, chart bars and list bars cross-fade to grey blocks in the same layout while a light band sweeps across them, then the new KPI values fade in, the chart bars grow from the baseline and the list bars grow from the left, before the Sable lockup. |
| [Dither Effect](https://motionboard.app/recipes/dither-effect/) | Two image cards sit beside a prompt box. When Turn these images into halftone dots is sent, both images dissolve into coarse dots in four colours, and a second prompt brings back the full-colour pictures. A dithered mark then resolves into the Halo lockup. |
| [Before and After Slider](https://motionboard.app/recipes/before-and-after-slider/) | A flat, noisy lake photo sits under a Before tag while a cursor takes the handle of a divider, drags it to the right edge to reveal the graded After, pulls it back part way and leaves it in the middle with two result chips, then the Prism lockup appears. |
| [Siri Animation](https://motionboard.app/recipes/siri-animation/) | A dark device screen shows a dimmed calendar. A small glowing orb pulses as if listening, stretches into a wide capsule with a rotating rainbow edge, types Move my 3pm with Dana to tomorrow, and grows into an answer card reading Done. Moved to Thu 3:00 PM before the Iris lockup. |
| [Thermal Camera Effect](https://motionboard.app/recipes/thermal-camera-effect/) | A phone seen from the back at a slight angle glows in false colour: a white-hot spot at the chip spreads through the cooling chamber while a large readout falls from about 46°C to about 40°C. The heat layer wipes away top to bottom, the plain phone slides right, the caption Cooler under load. appears, and the Ember lockup follows. |
| [Product Turntable](https://motionboard.app/recipes/product-turntable/) | A flat black earbud case sits on a white background. Light comes up across it, it turns in space from front to side to back and to a three-quarter view, the lid opens to show two earbuds and a green status light, and the case slides left beside the Drift lockup. |
| [Ken Burns Effect](https://motionboard.app/recipes/ken-burns-effect/) | A coastal village street at golden hour pushes in slowly toward the sea while a label names it Calla Steps. A lake with an alpine cabin pulls out and pans across the water, and a lantern market street pans upward. The last photo shrinks into the trip card of a phone beside the Wayfare lockup. |
| [Stop Motion Effect](https://motionboard.app/recipes/stop-motion-effect/) | Five clay balls roll onto a paper backdrop, bump together and press into one coral clay speaker. The speaker hops twice and two sound arcs pop out, then the clay letters of Pebble drop in beside it and the tagline Sound you can hold. appears. |
| [Speed Lines Animation](https://motionboard.app/recipes/speed-lines-animation/) | On white paper, black speed lines stream right to left while a red Dash phone streaks in from the right and stops in the centre. The phone pulls back and slams forward into a burst of radial focus lines, with two inverted frames and a shake at the hit. A 12 MIN! caption lands beside it, the lines retract, a halftone dot field fades in and the Dash lockup settles. |
| [Fisheye Effect](https://motionboard.app/recipes/fisheye-effect/) | A white and red skate shoe sits on a street ledge under a painted GRINDLINE 01 sign. The fisheye snaps on, the shoe bulges toward the lens and the bricks, ledge and road lines bend as the camera follows it along the ledge. The lens whips back and flattens onto the shoe before the Grindline lockup. |
| [Holographic Effect](https://motionboard.app/recipes/holographic-effect/) | A silver membership card rises into a spotlight on a dark frame and tilts slowly, and a pastel rainbow band, fine diffraction lines and a few star glints slide across its face while the prism emblem changes colour. The card flips to a calmer back that reads Member since 2026 and Tier: Founding, turns face-on at the upper left, and the Prism lockup settles on the right. |

### Features (30)

| Recipe | Shot |
| --- | --- |
| [Dispense Line-up](https://motionboard.app/recipes/dispense-line-up/) | Accessories slide out of the main object one by one into a row while the caption appears word by word, then retract in mirror order. |
| [Zoom-to-Cursor Effect](https://motionboard.app/recipes/zoom-to-cursor/) | The camera pushes to the target element in 0.4–0.8s, holds for one click or input, then pulls back to the full view. |
| [Morph Transition](https://motionboard.app/recipes/morph-transition/) | One element keeps morphing into the next, replacing cuts, so the whole sequence has no hard cut. |
| [Wireframe Re-layout](https://motionboard.app/recipes/wireframe-re-layout/) | Content fades to wireframes, the wireframes re-flow into a new layout, then each cell fills with new content in turn. |
| [Card Flip Animation](https://motionboard.app/recipes/card-flip-animation/) | The preview card rotates 180° around the Y axis and its back face shows the code. |
| [Control-Driven Change](https://motionboard.app/recipes/control-driven-change/) | The frame a control (color picker, toggle, dial) lands, the page result changes on that same frame. It can be split-screen with the control on the left and the result on the right. |
| [Multiplayer Cursor Animation](https://motionboard.app/recipes/multiplayer-cursor-animation/) | A multiplayer cursor animation shows several named, colored cursors working on one shared canvas at once: one selects slides, another leaves a comment and drags a slide to a new place. |
| [Focus Hop](https://motionboard.app/recipes/focus-hop/) | A highlight block or focus frame hops one cell at a time with the cursor, and the frame can take the color of the icon inside it. |
| [Pile-up and Clear](https://motionboard.app/recipes/pile-up-and-clear/) | Tasks, tags, or events pile up one by one until the screen is full, then clear in one step to a single result state. |
| [Prompt Carousel](https://motionboard.app/recipes/prompt-carousel/) | A line under the headline thickens into a pill, becomes an input box, and types a list of prompts that scroll vertically. |
| [Kinetic Typography](https://motionboard.app/recipes/kinetic-typography/) | Kinetic typography is animated text where movement, timing and placement carry meaning. Here a spec line is split into words on uneven baselines, with a connector word stepping up letter by letter. |
| [Liquid Glass Effect](https://motionboard.app/recipes/liquid-glass-effect/) | Liquid glass is a translucent interface material that bends and magnifies the content behind it, with a bright edge and color dispersion at the rim. Here glass lenses move over a phone screen and refract what is below. |
| [Map Pin Drop Animation](https://motionboard.app/recipes/map-pin-animation/) | A map pin drop animation shows a location pin falling onto a map with a bounce and a small burst at the landing point. Here the map then zooms out to the whole country and a route line draws to the next city. |
| [Dot Matrix Animation](https://motionboard.app/recipes/dot-matrix-animation/) | A dot matrix animation draws motion on a grid of dots that are either lit or dark. Here a graphic is quantized onto a circular LED-style display, and every frame of its rotation snaps to the dot grid. |
| [Confetti Success Animation](https://motionboard.app/recipes/confetti-success-animation/) | A confetti success animation fires on the frame of a tap or payment: lines, squares and dots burst from the contact point, or a check icon pops with a bounce and an echo outline. |
| [Light Beam Effect](https://motionboard.app/recipes/light-beam-effect/) | Small laptops on black each throw a trapezoid beam of light with an app screen inside it. The beams swing, hand off, merge into one wide beam that carries a stat along its right edge, and the last laptop closes. |
| [Scrolling Text Animation](https://motionboard.app/recipes/scrolling-text-animation/) | One dictated line scrolls sideways from slow to fast, the last m is held and zoomed into giant humps, then the whole line squeezes into a bar and blooms into a two-line message bubble while the camera pulls back to the chat window around it. |
| [Chat Animation](https://motionboard.app/recipes/chat-animation/) | The camera sits close on a chat panel: a prompt is typed into the composer and sent, the bubble springs up, the AI shows Thinking… and runs three tool-call cards that spin and tick off, the reply streams in word by word, and the camera pulls back as a blank preview beside the chat fills with an invoicing dashboard before the Mosaic lockup. |
| [Phone Mockup Animation](https://motionboard.app/recipes/phone-mockup-animation/) | The film opens on a keyboard close-up as Draft a reply to Maya is typed and each key lights up. One long pull-back reveals a phone standing on a flat apricot field while the sent bubble lifts, a reply streams in and a draft email card appears. The phone turns a few degrees, slides left and the Tern lockup lands. |
| [Lyrics Animation](https://motionboard.app/recipes/lyrics-animation/) | Lyrics fill the right of the frame next to a Slow Tide album panel. One line is white while the lines around it are smaller, dim and slightly blurred; the stack scrolls up a line every 1.2 seconds and each word brightens as it is sung. Near the end a reaction button sends hearts up the right edge, then the screen clears for the Cadence lockup. |
| [Shimmer Text Effect](https://motionboard.app/recipes/shimmer-text-effect/) | A user sends the prompt Build a habit tracker with streaks, and a grey Thinking… line appears in the middle of the chat with a white light band sweeping through its letters. The label changes to Planning screens… and Writing components… with the same shimmer, then the answer and a small preview card of the app replace it before the Quill lockup. |
| [Line Graph Animation](https://motionboard.app/recipes/line-graph-animation/) | A white revenue chart grows twelve bars from the baseline. Each bar shrinks to a dot at its top, a line draws left to right through the dots with a soft fill behind the pen, and a bubble over the last point counts up to $184.2k with a +38% chip. |
| [Bar Chart Animation](https://motionboard.app/recipes/bar-chart-animation/) | A dark benchmark chart draws its axes and gridlines, then four grey bars (Model A to Model D) grow in a stagger with values counting up to 57.4%. The Vector bar grows last, taller and in violet-blue, counting to 71.8% with a +14.4 pts chip, before the lockup. |
| [Sound Wave Animation](https://motionboard.app/recipes/sound-wave-animation/) | A round mic button is clicked and widens into a pill with a live waveform, a record dot and a timer, while a transcript appears word by word above it. The pill then collapses into a note card, three audio player cards stack in with a playhead sweeping the first, and the Echo lockup follows. |
| [Keystroke Visualizer](https://motionboard.app/recipes/keystroke-visualizer/) | Keycap chips pop in at the bottom left as each shortcut runs. ⌘ K opens a command bar, two ↓ presses move the highlight down two rows, and ↵ runs Start Timer with a toast, then the Strata lockup. |
| [Dashboard Animation](https://motionboard.app/recipes/dashboard-animation/) | Seven dashboard cards drift in a slow orbit around a Loading analytics… label, then fly one after another into a bento grid. Numbers count up, a line chart draws, bars grow and a donut sweeps, and the grid clears for the Plinth lockup. |
| [Whiteboard Animation](https://motionboard.app/recipes/whiteboard-animation/) | A marker pen draws a lightbulb on a clean whiteboard and writes Idea under it, then an arrow, a checklist with blue ticks and Plan, then an arrow, a rocket and Ship with a red circle around it. The sketch shrinks to the top and the pen writes the Ferry mark, the wordmark and a typed tagline. |
| [Arrow Animation](https://motionboard.app/recipes/arrow-animation/) | A light docs window sits on pale grey. An orange marker draws an oval around Ask Margin and an arrow from a handwritten note, an S-curve arrow to the comment badge, a double underline under the title and an arrow to Share, then the window shrinks and the Margin lockup appears below it. |
| [Heartbeat Animation](https://motionboard.app/recipes/heartbeat-animation/) | A pink ECG trace sweeps across a dark monitor grid with a glowing head dot while a large BPM readout pulses on every spike. The rate climbs from 72 to 128 and recovers to 64, then the trace shrinks into a Halo app card on a phone beside a black ring, and the Halo lockup follows. |
| [Notification Animation](https://motionboard.app/recipes/notification-animation/) | A phone fills the frame on a lock screen. Three notification cards from a budget app arrive one by one, the older ones fold into a stack behind the newest, the stack opens into a list and a tap opens the app. The phone then slides left and the Tally lockup appears beside it. |

### Transitions (21)

| Recipe | Shot |
| --- | --- |
| [Locked-Layout Reskin](https://motionboard.app/recipes/locked-layout-reskin/) | Layout positions stay locked while the color scheme and fonts hard-cut every 6–10 frames. |
| [Glass Droplet Split](https://motionboard.app/recipes/glass-droplet-split/) | A glass slab stretches into a droplet, its neck thins and breaks, leaving a round bead. A dispersive glass ring contracting inward is the sibling form. |
| [Domino Wave](https://motionboard.app/recipes/domino-wave/) | A domino wave is a row of objects that perform the same move one after another with a fixed delay, so the motion travels along the row like a wave. Here 36 cubes each flip 90 degrees while the camera pans along the line. |
| [Match Cut Transition](https://motionboard.app/recipes/match-cut-transition/) | A match cut transition swaps one shot for another that puts a matching object at the same point on screen, so the viewer's gaze never moves. |
| [Foreground Wipe and Flash Transition](https://motionboard.app/recipes/wipe-flash-transition/) | A foreground wipe transition covers the frame with a defocused object that sweeps across it, hiding the cut between two scenes. The flash version blows a central glow out to white before the next scene. |
| [Infinite Zoom Effect](https://motionboard.app/recipes/infinite-zoom/) | The camera dives into one card, its preview fills the frame and becomes the next screen, and after four levels the shot lands on the first screen again, so it loops. |
| [Flipbook Animation](https://motionboard.app/recipes/flipbook-animation/) | After a click, the 15 cards on a moodboard collapse into a book, the pages flip faster and faster, then burst into a 3D collage that drifts toward the camera and settles behind a wordmark. |
| [Ripple Effect](https://motionboard.app/recipes/ripple-effect/) | A headline sits inside a glowing spectral ring that ripples and sends out faint echoes. The ring contracts, then concentric rings expand from the centre and each one reveals the next scene, landing on the product. |
| [Light Leak Transition](https://motionboard.app/recipes/light-leak-transition/) | A soft orange, amber and magenta glow drifts in from one side of the frame, peaks near white on the cut frame, and the next screen develops out of the overexposure. It happens twice, ending on the lockup. |
| [Smash Cut](https://motionboard.app/recipes/smash-cut/) | A loud crowd scene full of beams and flashes hard-cuts in one frame to pure black, a white line types in word by word, and then green LEDs light between the lines while the sensor rises out of the dark and shrinks into the mark. |
| [Whip Pan Transition](https://motionboard.app/recipes/whip-pan-transition/) | A blush laptop sits on a white seamless with Hello Wren on its screen. It whips out to the left in a horizontal smear while an indigo laptop with a different screen swings in from the right and lands. A second whip brings in a closed graphite lid seen from above, and a third brings in the Wren lockup. |
| [Slide Transition](https://motionboard.app/recipes/slide-transition/) | A headline and six app icons shrink toward it, then a coral panel pushes in from the right carrying a Folio doc window while the first scene is shoved out left. A second, indigo panel brings an answer card, and a third pushes in the Folio lockup. |
| [Process Animation](https://motionboard.app/recipes/process-animation/) | A large ring has four labels at its quarter points: Draft, Segment, Send and Measure. A dot with a short trail travels from step to step, and at each stop a card pops out: a draft email, an audience filter, a scheduled send, an open rate. After the last card the ring closes in the accent colour, then the Relay lockup. |
| [Logo Carousel](https://motionboard.app/recipes/logo-carousel/) | A headline, Connects to the tools you already use., sits above two rows of white integration cards that rise in one by one. Then row 1 scrolls left and row 2 scrolls right at constant speed with soft fades at the edges, before the Hatch lockup. |
| [Workflow Animation](https://motionboard.app/recipes/workflow-animation/) | A thin line draws across a pale blue frame. A prompt pill types Rain on a tin roof, distant thunder, a coral pulse runs to a dark Echo v3 card, the Generate button presses, a second pulse reaches an output card whose waveform rises, and two more output cards branch off it before the Echo lockup. |
| [Pixel Transition](https://motionboard.app/recipes/pixel-transition/) | A white stats card sits on a dark screen with four counting numbers. Square blocks then flip from the top left to the bottom right, turning the dark scene into a saturated blue one with the headline See what to improve next, before the Pylon lockup. |
| [Split Text Effect](https://motionboard.app/recipes/split-text-effect/) | A huge black word, IMAGINE, fills a white frame, then splits in the middle. A fanned stack of five image cards rises into the gap, the top card lifts away four times, and the stack bursts into a ten-card collage above and below the word. The halves close, the word becomes Imagine anything., and the Tint lockup follows. |
| [Photo Collage Animation](https://motionboard.app/recipes/photo-collage-animation/) | Eleven tilted photo cards sit in a tight stack, turn slowly and shuffle. They then fly out to the edges of the frame, partly cropped, and the headline One prompt, a whole scene. settles in the empty centre before the Foley lockup. |
| [Datamosh Effect](https://motionboard.app/recipes/datamosh-effect/) | A dark Spool editor with a sunset preview and a colourful timeline drops to coarse blocks while a large orange-pink orb sweeps in from the left. The editor's pixels melt and stream along the orb's path in coloured trails until a clean teal frame cuts in, the orb settles under the headline Make it move., and the Spool lockup follows. |
| [TV Static Effect](https://motionboard.app/recipes/tv-static-effect/) | A grey, frozen video call plays on an old CRT in a dim living room. The channel changes to full-screen snow, the camera pushes into the screen until the case is gone, and the picture rolls once into a colourful Relay call before the lockup. |
| [Paper Cutout Animation](https://motionboard.app/recipes/paper-cutout-animation/) | Four paper documents slide in and land in a messy pile. A jagged tear runs down the pile and the halves pull apart, showing a cream screen with three folders: Receipts 48, Invoices 12 and Tax 2026. Green paper checks stamp on, a label reads All sorted, and the letters of Tidy drop in one by one above the tagline Paperwork, sorted. |

### Ending (20)

| Recipe | Shot |
| --- | --- |
| [Rotating Logo Reveal](https://motionboard.app/recipes/rotating-logo-reveal/) | A rotating logo reveal spins a 3D object with a long ease-out and stops it at the exact angle where its silhouette forms the logo, or the hero view of the product. |
| [Converging Logo Reveal](https://motionboard.app/recipes/converge-logo-reveal/) | At the end, multiple elements gather and compress into a single icon or logo, always centered in the frame. |
| [Logo Wordmark Reveal](https://motionboard.app/recipes/logo-wordmark-reveal/) | A logo mark sits centered, then the wordmark unfolds from behind it or outward from its center, optionally with a scramble-then-lock effect. |
| [Chromatic Aberration Text Effect](https://motionboard.app/recipes/chromatic-aberration-text-effect/) | Chromatic aberration text offsets the red, green and blue channels of letters so each edge shows colored ghosts. Here some letters of a wordmark stretch, distort in steps, then snap back clean. |
| [Line Drawing Logo Animation](https://motionboard.app/recipes/line-drawing-logo-animation/) | A low macro camera follows a plotter pen across paper: it draws a ring and a meridian, sketches each letter as a skeleton, a heavy pen fills them in, then the film cuts to the flat logo, which blurs while the date and URL type on below it. |
| [Blur Text Animation](https://motionboard.app/recipes/blur-text-animation/) | Large words on a dark field resolve from heavy blur one at a time, each line blurs away word by word before the next arrives, the product screen behind sharpens with the line about focus, and the closing tagline sharpens before the product mark lands under it. |
| [Rolling Credits](https://motionboard.app/recipes/rolling-credits/) | A column of credits rises on black: section headings with a short mint bar, each followed by role and name pairs split around a centre gutter. The roll runs at constant speed, slows to a stop, and the Release 3.0 line, the Juniper mark and the wordmark settle in the centre of the frame. |
| [Sticker Animation](https://motionboard.app/recipes/sticker-animation/) | A closed slate laptop lid sits on white. Twelve die-cut stickers drop onto it one by one, each squashing on contact and leaving a soft shadow, until the lid is nearly covered. A white card with the Nimbus mark, wordmark and tagline slaps on last and holds still. |
| [Shooting Star Animation](https://motionboard.app/recipes/shooting-star-animation/) | On blue-black, a bright point with a long trail travels a curved path and lights the words see, hear, understand and create as it passes. It then streaks diagonally across the frame and bursts into the Orbit mark, which settles into the wordmark and tagline. |
| [App Icon Animation](https://motionboard.app/recipes/app-icon-animation/) | A large glossy calculator icon rises from below and settles with a third of it cropped by the left edge, drifting slowly while a light band sweeps its face. A kicker and a two-line title fade in beside it, then the icon slides to centre and shrinks into the Tally lockup. |
| [Glow Logo Animation](https://motionboard.app/recipes/glow-logo-animation/) | On pure black, the sub-line Series 3 blooms up alone in a soft red to violet glow. It slides down to its place, the Pulse mark and wordmark rise above it, then the kicker Introducing and the tagline Know your heart. arrive and the lockup holds still. |
| [Logo Outro](https://motionboard.app/recipes/logo-outro/) | A mark appears alone, the wordmark slides out of it to form a lockup with a tagline, and the lockup holds. Then the letters drop out one by one from the last backwards, the mark shrinks to a point and the frame cuts to black. |
| [Checkmark Animation](https://motionboard.app/recipes/checkmark-animation/) | A TV setup screen titled Setting up Halo shows a streaming box icon with pulse rings and the line Connecting to Living Room…. The icon turns into a large green circle, a check draws in, one ring pulses out and the line changes to You're all set, before the Halo lockup. |
| [QR Code Animation](https://motionboard.app/recipes/qr-code-animation/) | A light end card for Tide: the mark, the name, a two-line pitch and two store buttons on the left, a large white card on the right. The three corner squares of a QR code land, the rest of the code fills in along a diagonal, the Tide mark pops in at its centre, and one scan beam sweeps it from top to bottom before the card holds still. The code is real and opens motionboard.app; the Linear card in the original is static, so the build-in is our recreation. |
| [Coming Soon Animation](https://motionboard.app/recipes/coming-soon-animation/) | On black with a faint dot grid, a monospace teaser types NEW KESTREL and COMING 2027, each letter flickering through random glyphs before it settles. After a pause the text glitches once, the Kestrel mark appears above it and the line kestrel.app/waitlist types underneath. |
| [Particle Logo Animation](https://motionboard.app/recipes/particle-logo-animation/) | On black, a sphere of fine blue and violet particles swirls and tightens, then condenses and flows in spirals into a four-point star mark. The particles cross-fade into a crisp vector mark, which slides left as the name Halcyon and a tagline arrive. |
| [Button Click Animation](https://motionboard.app/recipes/button-click-animation/) | Three words, Design. Build. Launch., cut in one after another on white. A large blue Publish button scales in, a cursor arrow glides to it, and the click squashes the button and sends ripples out. The label turns into a spinner, then a check with Live, and the film ends on the Plume lockup. |
| [Glitch Effect](https://motionboard.app/recipes/glitch-effect/) | A dark Vanta threat monitor shows a green status dot, a live line chart and three stat tiles. The picture then breaks up in short bursts: horizontal slices slide sideways, rectangular blocks flash in cyan, magenta and white, and one frame drops to black. The panel falls apart into black, and the Vanta lockup glitches in and settles clean. |
| [Film Grain Effect](https://motionboard.app/recipes/film-grain-effect/) | A desert highway at sunset with a vintage convertible, seen as old film with grain, weave, flicker, dust and a wandering scratch. The title MARLOW presents fades over the sky, a burn grows from the right edge and whites out the frame, and the Marlow lockup settles on a dark film leader. |
| [CRT Effect](https://motionboard.app/recipes/crt-effect/) | A black screen lights as a bright line that opens into an amber terminal. A deploy command types, a progress bar fills and two check lines appear under scanlines and a soft glow. The picture then collapses to a line and a dot, and the Termloop lockup lights up on the dark glass. |

<!-- recipes:end -->

## Website

The site is TanStack Start prerendered to static HTML and served from Cloudflare Workers.

```sh
npm install
npm run dev        # http://127.0.0.1:3000
npm run build      # generate recipe files, prerender every page, write sitemap.xml
npm run deploy     # build, then cf deploy
```

`scripts/site/recipes.mjs` runs before each dev and build. It writes the agent-facing recipe files for the website (`public/r/`) and for the skill (`skills/motionboard/recipes/`) from the recipe files in `content/collections/recipes/`, and copies `source/` to `public/source/`.

Films and posters are served from R2 at https://media.motionboard.app. Keep source files in `media/` (not tracked) and upload with `scripts/site/upload-media.sh [file ...]`. Copy, like and wish counts live in D1; apply the schema locally once with `npx wrangler d1 migrations apply DB --local`.

## License

MIT, see [LICENSE](LICENSE). The recreations in `source/` are original work. The original films belong to their owners and appear on the website only as short reference clips next to the recreations. See [NOTICE](NOTICE).
