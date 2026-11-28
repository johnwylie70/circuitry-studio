<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/johnwylie70/circuitry-studio/main/images/logo-white.png"><img src="https://raw.githubusercontent.com/johnwylie70/circuitry-studio/main/images/logo-512.png" width="32" alt="The Circuitry logo"></picture></p>

# Circuitry Studio

### The visual IDE *that lets you see and control what AI builds.*

[![Circuitry on a laptop, an iPad and an iPhone: the Synthesizer demo's Python code and its dials on the laptop and phone, a visual-effects scene on the iPad](images/laptop-ipad-iphone.png)](https://www.circuitry.dev)

**[Download for macOS, Windows & Linux →](https://circuitry.dev/download)** &nbsp;·&nbsp; **[Open in your browser →](https://circuitry.dev)**

Every tool you need to create or vibe code: apps, websites, diagrams, presentations, 3D, music and animated explainer videos. For work or your next startup, for fun, or for learning — start the moment an idea arrives, on whatever is in your hand: desktop, tablet or phone.

**Free for non-commercial use, no card.**

Circuitry Studio is one canvas where code, workflows, design, diagrams, notebooks, sheets and agents live together. Chat is AI's first interface, not its last: here the AI works where you work — an agent edits your code in its editor, a workflow draws itself as nodes on a canvas, a design renders beside the code that made it. Nothing is hidden in a scroll of text.

## Live, as you type

Circuitry is highly visual: nothing is a black box. Every editor opens beside its live preview — React and web pages update as you type, Python draws next to its code, Markdown renders beside itself, and a generated back-end in Django, FastAPI, Express and more wires straight up to a live front-end. The same preview pane runs your workflow's web nodes, and the agent can open, click through and screenshot what it builds.

[![The React editor: Homepage.tsx on the left, the page it draws updating beside it as you type](images/react-editor.jpg)](https://www.circuitry.dev)

## Ask the agent — watch it appear

Ask the agent to build something, and you watch it appear in the editor: the thing itself running in its preview, its code beside it, the agent chat box next to them both. Nothing hidden in a black box — you see every file it writes and can change the code while it runs.

Games, websites, diagrams, workflows — the demos below all began as an ask like that, and a folder of them ships with Circuitry.

## The surfaces

| | | |
|---|---|---|
| ![The code editor, with Python fractals running beside it](images/code-python-fractals.jpg) **Code, with its picture beside it.** A real editor with breakpoints, in Python or JavaScript. | ![The React editor: TSX and JSX on the left, the page updating beside them as you type](images/react-editor.jpg) **React, live.** TSX and JSX on the left, the page updating beside them as you type. | ![A workflow canvas: agents, code, vision, databases, MCP, HTTP and control-flow nodes around a Rust code node](images/workflow-canvas.jpg) **Workflows.** Agents, APIs and code as nodes on a canvas that runs. |
| ![The design studio laying out a web page](images/web-design.jpg) **Design.** Pages and app screens, HTML and layout, with the pen at hand. | ![The whiteboard, with sketches and arrows](images/whiteboard-sketch.jpg) **Whiteboards.** Sketch, plan, think — and keep it in the project. | ![A CodeBook notebook with plots and figures inline](images/codebook-surface-plot.jpg) **Notebooks.** Cells of markdown, code, tables and charts, run top to bottom. |
| ![A 3D scene running in three.js](images/threejs-3d-scene.jpg) **3D.** Three.js scenes that run live beside their code. | | |

## See it

Everything below runs in Circuitry, in JavaScript or in Python, and every file opens with its code beside its picture.

**Workflows that run in the editor.** Draw the nodes, click Run, and the output renders on the canvas. Deploy the same workflow as a webhook API, or turn it into real code in any of thirteen languages.

[![The workflow demo: nodes drawing a pipeline on the canvas](videos/workflow-demo-poster.jpg)](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/workflow-demo.mp4)

*[▶ Play the workflow demo →](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/workflow-demo.mp4)*

**The architecture, drawn and explained.** A system diagram that reads its own code and narrates what it finds.

[![The system-diagrams demo: a diagram drawn from its own code](videos/system-diagrams-poster.jpg)](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/system-diagrams.mp4)

*[▶ Play the system-diagrams demo →](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/system-diagrams.mp4)*

## Major features

- **See and control what AI builds.** Any model and any agent, working as nodes on your canvas where you can watch, steer and stop them — see Agents & models below.
- **Workflows that are real programs.** Draw a pipeline, run it in the editor, then deploy it as a webhook API with rollback. Or press Generate Code and take the same pipeline out as production code in thirteen languages, to host yourself. No lock-in.
- **A full IDE underneath.** Breakpoint debugging, Git, and a real editor for every file — with live split previews: React, HTML and Markdown update beside your typing, Python draws next to its code.
- **Everything in one project.** Code, workflows, designs, whiteboards, notebooks and sheets share one canvas, and co-edit live with someone else on any device.

## Agents & models

Bring the agent and the model you already pay for — or take ours:

- **Circuitry's own coding agent** — the built-in harness reads the document you're working in (its real structure, not a screenshot), plans before it acts, and lands edits as accept-or-reject diffs.
- **Seven more harnesses, auto-detected:** Claude Code, Codex CLI, Antigravity CLI, Gemini CLI, Qwen Code, OpenCode and DeepSeek Harness — anything installed on your machine shows up ready to run, side by side in real terminals, driven from any device over Circuit. The conversation follows you: start at your desk, continue on your phone.
- **Any other agent** — with the Circuitry MCP installed it can work in your Circuitry documents too.
- **Models:** frontier cloud models on Circuitry's credits (Kimi, GLM, Qwen and more), your own key, an [OpenRouter](https://openrouter.ai) key or your own endpoint.
- **Local and private:** Ollama, LM Studio, MLX and Strata models on your own machines with nothing sent to the cloud — or Apple Intelligence fully on-device.
- **OpenClaw** — run it inside Circuitry, or share your Circuit's models *with* OpenClaw via [openclaw-circuit](https://github.com/johnwylie70/openclaw-circuit) — on the machine running it, your other computers, and the whole Circuit cluster.

## Everything in the studio

| | |
|---|---|
| **Agentic IDE** | Agent chat and inline AI in every editor; seven CLI coding agents — Claude Code, Codex, Antigravity, Gemini CLI, Qwen Code, OpenCode, DeepSeek Harness — in real terminals; agent teams that delegate to different models; vim mode everywhere; breakpoint debugging for Python, JavaScript and TypeScript; interactive terminals. Every harness is integrated with the Circuitry MCP, so it works in your documents — and Circuitry's own harness can drive them |
| **Sketch, Apple Pencil & diagrams** | High-resolution Apple Pencil capture; handwriting becomes text as you write; shape recognition snaps rough strokes to exact geometry with curve optimisation; a sketched system becomes a runnable workflow; flowcharts, sequence and class diagrams the agent draws from how the code actually works |
| **The agent tests its work** | It opens what it built, clicks, types and taps through it, reads the console and network, and checks phone and tablet layouts at real widths — while you watch |
| **Design** | A full vector and UI design studio: artboards, layers, alignment guides, 1,900+ fonts, shape recognition; drawings convert to HTML, SVG and code; multi-page website builder |
| **Images & vision** | Image generation with DALL·E 3, Nano Banana, Imagen and more — in editors and workflows; on-device background removal; image → vector tracing with ToVec, gradients included; OCR for text, handwriting and maths → LaTeX; describe, caption and alt-text; screenshot → code; mockup → HTML or React; favicon and app-icon sets; watermark and metadata stripping; 200,000+ icons and clipart |
| **Data** | SQLite, Postgres, MySQL, SQL Server, Oracle, Snowflake, BigQuery and Supabase nodes with a visual editor and SQL wizard; Excel-compatible spreadsheets; bar, line, scatter, pie and 3D charts; an AI Data Wizard; vector store and RAG knowledge base |
| **Workflows** | Agent, code, image, chart, database and 3D-scene nodes; conditions, loops, fork and join; an Integration Wizard for instant APIs; webhooks, triggers and cron scheduling; deploy to the cloud — or export the whole pipeline as production code in thirteen languages |
| **Notebooks** | Any workflow opens as a CodeBook; every cell picks its language; compiled cells run offline at near-native speed, a phone included |
| **Models & privacy** | Frontier models on Circuitry's credits (Kimi, GLM, Qwen and more), your own key, OpenRouter or your own endpoint; free local models (Ollama, LM Studio, MLX, Strata) — discovered automatically, and searched, pulled and stopped from any device — or Apple Intelligence fully on-device; encrypted credentials and private environment variables |
| **MCP, both ways** | Every coding harness is integrated with the Circuitry MCP, so it can work in your Circuitry documents — and your chats and workflows call external MCP tools, with servers switched on or off per chat |
| **OpenClaw** | Run OpenClaw from a Circuitry chat — its chat view, its terminal, its own web app or an editor in Circuitry, all on one conversation. It gets your Circuit's models and Circuitry's tools automatically, and you can talk to it from a phone or tablet, anywhere. The other way round too: the [openclaw-circuit](https://github.com/johnwylie70/openclaw-circuit) plugin shares your Circuit's models with OpenClaw — on the machine running it, on your other computers, and across your whole Circuit cluster |
| **Circuit** | A companion tray app for your Mac, PC or Linux box: native Python 10–100× faster than the browser, file-system and terminal access, GPU acceleration for AI and data science. The desktop app has it built in; add Circuit to other machines as extra compute nodes, or use a Cloud Circuit — a Linux dev machine when you have no computer of your own |
| **Compute clusters** | Connect several machines and route each code node to the server that suits it; fan work out with Fork and Join so branches run in parallel; pair a GPU box for AI workloads with general-purpose machines for everything else |
| **Mobile** | iPhone and Android run the complete studio self-contained: JavaScript, TypeScript, Lua, Ruby and Python on the device, compiled steps offline as WebAssembly, breakpoints and vim on the phone with a dedicated key row, and laptop mode on folding phones. Coding agents run on your computer and mirror live to the device in your hand |
| **Collaboration** | Share any document with a link; live co-editing with cursors and pen; pair programming across tabs and documents; request and grant edit control |

## Languages

Circuitry runs ten languages, chosen per step — one piece of work can wrangle data in Python, hand the heavy pass to Rust, and format the answer in JavaScript:

| Language | Where it runs |
|---|---|
| **Python** | On any device — or natively on your computer, dramatically faster for anything numeric |
| **JavaScript, TypeScript** | On any device, nothing to install |
| **Lua, Ruby** | On any device, with the standard library |
| **Go, Rust, C, C++, Zig** | Compiled to WebAssembly: build once beside your computer, then run anywhere — a phone included, offline |
| **Shell** | On a computer of your own, connected via [Circuit](https://circuitry.dev/docs/circuit) |

Workflow code nodes, CodeBook cells and demos all take the same ten languages, and Generate Code exports a whole pipeline as production code in thirteen.

## Platforms

| Platform | Download | What runs there |
|---|---|---|
| **macOS** (Apple Silicon & Intel) | [.dmg →](https://circuitry.dev/download) | The full studio: every editor, real terminals for your coding agents, breakpoint debugging, compilers installed for you |
| **Windows** (x64 & ARM64) | [.exe →](https://circuitry.dev/download) | The full studio, as above |
| **Linux** (x64 & ARM64) | [.deb / .rpm / AppImage →](https://circuitry.dev/download) | The full studio, as above |
| **Web** | [circuitry.dev →](https://circuitry.dev) | The full studio in the browser — nothing to install, Python runs via WebAssembly |
| **iPad** | App Store | The full studio with Apple Pencil: sketch, and it becomes running code and architecture |
| **iPhone & Android** | App stores | The same editors, the same agent, the same files — and laptop mode on folding phones |

Drive them all from one another with [Circuit](https://circuitry.dev/docs/circuit): a small app on your Mac, PC or Linux box that your other devices reach over Wi-Fi — or from anywhere with [Home Circuit](https://circuitry.dev/docs/circuit).

## Your coding agent, with eyes

Claude Code, Codex and Gemini run right here, in real terminals on your own machine. Circle something, select it, then say what you want — what you select is what your agent sees, the document's real structure, not a screenshot. Code edits come back as an accept-or-reject diff.

**[Coding agents in Circuitry →](https://circuitry.dev/coding-agents)**

## Diagrams you design with

Class, sequence, entity-relationship, state, flowchart and workflow diagrams — drawn by the agent from a request, or from your code and logs, and still editable: every fill, corner and line end is yours to change. Sketch-to-diagram turns a whiteboard drawing into the real thing.

**[Diagrams in the docs →](https://circuitry.dev/docs/class-diagrams)**

## Fun to learn

Python and JavaScript you can see, hear and play. It is a highly visual IDE with instant feedback: beginners get results in a few lines, and that inspires them to learn more.

[![Fun to learn: a rainbow wave grid of cubes drawn in 3D by a Circuitry scene](images/education-journey-poster.jpg)](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/education-journey-16x9.mp4)

*[▶ Play the education tour →](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/education-journey-16x9.mp4)*

**[Start learning →](https://circuitry.dev/docs/learn)**

## The Demos folder

A folder of demos ships with Circuitry, most of them deliberately minimal: ten or twenty lines of Python or JavaScript that draw a 3D knot, spiral 400 cubes, play a synthesizer or solve an equation — one idea at a time, the way a first program should be. Some are super-basic on purpose, to teach how to code. Minimal is the teaching style, not the limit: the libraries and editor features that draw them — graphics on the canvas and in 3D, sound and synths, dials, sheet music, GPU effects — will build anything you like, in Python as readily as JavaScript, on any device or platform. Open any demo and it appears in the editor — running in its preview, its code beside it, the agent chat box next to them both. Change anything you like, or ask the agent to build one of your own.

**[Open the editor in your browser and try them now →](https://circuitry.dev)**

<table>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/gpu-exploded/thumbnail.jpg" height="100"></a><br><strong>GPU</strong> — a graphics card pulled apart into its layers; drag to look around, then record it as a video</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/megademo/thumbnail.jpg" height="100"></a><br><strong>Megademo</strong> — the C64-and-Amiga demo: a chiptune and a dozen parts of effects</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/neon-racer/thumbnail.jpg" height="100"></a><br><strong>Neon Racer</strong> — a racing game on a canvas; press play, then change the code</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/model-viewer/thumbnail.jpg" height="100"></a><br><strong>Model Viewer</strong> — a real 3D model from a file, turning on a studio floor</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/3d-surface/thumbnail.jpg" height="100"></a><br><strong>3D Surface</strong> — a CodeBook draws a 3D ripple surface in Python</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/ink-in-water/thumbnail.jpg" height="100"></a><br><strong>Ink in Water</strong> — swirling ink in real simulated water; drag a finger through it</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/solar-system/thumbnail.jpg" height="100"></a><br><strong>Solar System</strong> — the planets at their true speeds; tap one to follow it</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/rocket-launch/thumbnail.jpg" height="100"></a><br><strong>Rocket Launch</strong> — a rocket flies to orbit; the booster flips back and lands upright</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/rocket-launch-3d/thumbnail.jpg" height="100"></a><br><strong>3D Rocket</strong> — a launch to orbit in 3D; the booster lands on a drone ship</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/cube-spiral/thumbnail.jpg" height="100"></a><br><strong>Cube Spiral</strong> — 400 cubes in a rainbow spiral, drawn by a short program</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/spiral-garden/thumbnail.jpg" height="100"></a><br><strong>Spiral Garden</strong> — 200 coloured dots on the golden angle, turning and leaving trails</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/starfield/thumbnail.jpg" height="100"></a><br><strong>Starfield</strong> — fly through 300 stars; hold down to go faster</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/torus-knot/thumbnail.jpg" height="100"></a><br><strong>Torus Knot</strong> — a 3D knot that turns, in about fifteen lines of Python</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/model-viewer-short/thumbnail.jpg" height="100"></a><br><strong>Model Viewer, Short</strong> — the least code to show a 3D model: loaded, turning, drag and zoom</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/wave-grid/thumbnail.jpg" height="100"></a><br><strong>Wave Grid</strong> — 225 rainbow cubes rippling out from the centre, like water</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/shape-morph/thumbnail.jpg" height="100"></a><br><strong>Shape Morph</strong> — a square flows into a circle, a triangle, a star and a hexagon</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/solving-an-equation/thumbnail.jpg" height="100"></a><br><strong>Solving an Equation</strong> — 3x + 5 = 20 solved step by step, each symbol sliding into place</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/point-on-a-curve/thumbnail.jpg" height="100"></a><br><strong>Point on a Curve</strong> — a graph drawn on axes, then a glowing dot riding along it</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/staggered-grid/thumbnail.jpg" height="100"></a><br><strong>Staggered Grid</strong> — sixty coloured squares arrive, turn and ripple, one after another</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/sine-wave/thumbnail.jpg" height="100"></a><br><strong>Sine Wave</strong> — a point going round a circle draws the sine wave beside it</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/gaussian-integral/thumbnail.jpg" height="100"></a><br><strong>Gaussian Integral</strong> — the bell curve and its famous integral, over a drifting background</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/pythagoras/thumbnail.jpg" height="100"></a><br><strong>Pythagoras</strong> — why a² + b² = c²: four triangles rearranged inside a square</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/the-derivative/thumbnail.jpg" height="100"></a><br><strong>The Derivative</strong> — secant lines shrinking to the tangent, then the slope worked out</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/eulers-identity/thumbnail.jpg" height="100"></a><br><strong>Euler's Identity</strong> — e to the iθ walks the circle; half a turn gives e^(iπ) + 1 = 0</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/odd-numbers/thumbnail.jpg" height="100"></a><br><strong>Odd Numbers</strong> — 1 + 3 + 5 + … always makes a square, and the picture shows why</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/pymations-showcase/thumbnail.jpg" height="100"></a><br><strong>Pymations Showcase</strong> — a quick tour of Pymations in nine short maths-animation scenes</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/explainer-toolkit/thumbnail.jpg" height="100"></a><br><strong>Explainer Toolkit</strong> — gears, donut charts and number lines for explainer videos</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/shapes-in-3d/thumbnail.jpg" height="100"></a><br><strong>3D and Shapes</strong> — a surface plot with the camera circling, solids and a trefoil knot</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/space-rocks/thumbnail.jpg" height="100"></a><br><strong>Space Rocks</strong> — an arcade shooter; each rock splits in two when hit</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/brick-breaker/thumbnail.jpg" height="100"></a><br><strong>Brick Breaker</strong> — bounce the ball off your bat and knock out every brick</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/bat-and-ball/thumbnail.jpg" height="100"></a><br><strong>Bat and Ball</strong> — table tennis for one; first to five wins</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/snake/thumbnail.jpg" height="100"></a><br><strong>Snake</strong> — steer the snake to the apples; each one makes it longer</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/turtle-spiral/thumbnail.jpg" height="100"></a><br><strong>Colour Spiral</strong> — a turtle grows a spiral of six colours from the middle</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/turtle-star/thumbnail.jpg" height="100"></a><br><strong>Star</strong> — a five-pointed star in ten lines of Python you can change</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/twinkle/thumbnail.jpg" height="100"></a><br><strong>Twinkle</strong> — the nursery rhyme written as code and shown as sheet music</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/night-drive/thumbnail.jpg" height="100"></a><br><strong>Night Drive</strong> — a song plays and its notes are written out as sheet music as it goes</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/bouncing-ball/thumbnail.jpg" height="100"></a><br><strong>Bouncing Ball</strong> — six balls bounce off the walls, each leaving a trail that fades</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/wall-ball/thumbnail.jpg" height="100"></a><br><strong>Wall Ball</strong> — keep the ball in play with your bat; every hit off the wall scores</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/sky-hopper/thumbnail.jpg" height="100"></a><br><strong>Sky Hopper</strong> — flap to stay in the air and fly through the gaps</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/memory-match/thumbnail.jpg" height="100"></a><br><strong>Memory Match</strong> — turn the cards two at a time and find the eight pairs</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/space-dodger/thumbnail.jpg" height="100"></a><br><strong>Space Dodger</strong> — fly through a field of rocks that comes faster the longer you last</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/django-bookshop/thumbnail.jpg" height="100"></a><br><strong>Bookshop</strong> — a working store: catalogue, basket and search, back-end included</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/synthesizer/thumbnail.jpg" height="100"></a><br><strong>Synthesizer</strong> — a synth you can play: dials, filter, delay, reverb and keys</td><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/synth-workshop/thumbnail.jpg" height="100"></a><br><strong>Synth Workshop</strong> — build the controls of a synth yourself, with a dancing visualiser</td></tr>
<tr><td><a href="https://circuitry.dev"><img src="https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/demos/step-sequencer/thumbnail.jpg" height="100"></a><br><strong>Step Sequencer</strong> — eight channels of sixteen steps, played by the sound engine</td></tr>
</table>

## Circuit: your computer, from anywhere

A small app in the menu bar or system tray of your Mac, PC or Linux box. Sketch art on your iPad with Apple Pencil, drive terminal agents from your phone, and run open-weight models on your own machine — no cloud, no API bill. Your other devices reach it over Wi-Fi, or from anywhere with Home Circuit.

**[Circuit in the docs →](https://circuitry.dev/docs/circuit)** &nbsp;·&nbsp; **[Local models →](https://circuitry.dev/docs/local-models)**

## Remember when computers were fun?

A megademo, made in Circuitry: in the 1980s and 90s people made demos like this on home computers, to be creative with code, graphics and sound. This one is written in Python and JavaScript and plays in the studio — edit the code and the preview changes as you go.

[![The Megademo: the title screen over a neon grid](videos/megademo-poster.jpg)](https://youtu.be/6fKMwrOik5k)

*[▶ Watch the Megademo on YouTube →](https://youtu.be/6fKMwrOik5k)* · *[its repository →](https://github.com/johnwylie70/megademo)*

## Get it

**[Download the desktop app →](https://circuitry.dev/download)** — macOS, Windows and Linux, or open [circuitry.dev](https://circuitry.dev) in a browser and start with nothing to install. Free for non-commercial use.

---

The screenshots and videos on this page are of Circuitry Studio; the libraries above are MIT and live in their own repositories.
