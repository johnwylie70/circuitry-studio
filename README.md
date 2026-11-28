<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/johnwylie70/circuitry-studio/main/images/logo-white.png"><img src="https://raw.githubusercontent.com/johnwylie70/circuitry-studio/main/images/logo-512.png" width="32" alt="The Circuitry logo"></picture></p>

# Circuitry Studio

### The visual IDE *that lets you see and control what AI builds.*

[![Circuitry on a laptop, an iPad and an iPhone: the Synthesizer demo's Python code and its dials on the laptop and phone, a visual-effects scene on the iPad](images/laptop-ipad-iphone.png)](https://www.circuitry.dev)

**[Download for macOS, Windows & Linux →](https://circuitry.dev/download)** &nbsp;·&nbsp; **[Open in your browser →](https://circuitry.dev)**

Every tool you need to create or vibe code: apps, websites, diagrams, presentations, 3D, music and animated explainer videos. For work or your next startup, for fun, or for learning — start the moment an idea arrives, on whatever is in your hand: desktop, tablet or phone.

**Free for non-commercial use, no card.**

Circuitry Studio is one canvas where code, workflows, design, diagrams, notebooks, sheets and agents live together. Chat is AI's first interface, not its last: here the AI works where you work — an agent edits your code in its editor, a workflow draws itself as nodes on a canvas, a design renders beside the code that made it. Nothing is hidden in a scroll of text.

## The surfaces

| | | |
|---|---|---|
| ![The code editor, with Python fractals running beside it](images/code-python-fractals.jpg) **Code, with its picture beside it.** A real editor with breakpoints, in Python or JavaScript. | ![A workflow of connected nodes running in the editor](images/react-editor.jpg) **Workflows.** Agents, APIs and code as nodes on a canvas that runs. | ![The design studio laying out a web page](images/web-design.jpg) **Design.** Pages and app screens, HTML and layout, with the pen at hand. |
| ![The whiteboard, with sketches and arrows](images/whiteboard-sketch.jpg) **Whiteboards.** Sketch, plan, think — and keep it in the project. | ![A CodeBook notebook with plots and figures inline](images/codebook-surface-plot.jpg) **Notebooks.** Cells of markdown, code, tables and charts, run top to bottom. | ![A 3D scene running in three.js](images/threejs-3d-scene.jpg) **3D.** Three.js scenes that run live beside their code. |

## See it

Everything below runs in Circuitry, in JavaScript or in Python, and every file opens with its code beside its picture.

**Workflows that run in the editor.** Draw the nodes, click Run, and the output renders on the canvas. Deploy the same workflow as a webhook API, or turn it into real code in any of thirteen languages.

[![The workflow demo: nodes drawing a pipeline on the canvas](videos/workflow-demo-poster.jpg)](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/workflow-demo.mp4)

*[▶ Play the workflow demo →](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/workflow-demo.mp4)*

**The architecture, drawn and explained.** A system diagram that reads its own code and narrates what it finds.

[![The system-diagrams demo: a diagram drawn from its own code](videos/system-diagrams-poster.jpg)](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/system-diagrams.mp4)

*[▶ Play the system-diagrams demo →](https://cjhoewonfnnydijsxbut.supabase.co/storage/v1/object/public/marketing/homepage/system-diagrams.mp4)*

## Major features

- **See and control what AI builds.** Frontier cloud models, local models, or CLI agents such as Claude Code, Codex and Gemini as nodes on your canvas — working where you can watch, steer and stop them.
- **Workflows that are real programs.** Draw a pipeline, run it in the editor, then deploy it as a webhook API with rollback. Or press Generate Code and take the same pipeline out as production code in thirteen languages, to host yourself. No lock-in.
- **A full IDE underneath.** Breakpoint debugging, Git, and a real editor for every file — in the desktop app or the browser.
- **Everything in one project.** Code, workflows, designs, whiteboards, notebooks and sheets share one canvas, and co-edit live with someone else on any device.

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

## Made in Circuitry

The libraries and demos below were all built in Circuitry Studio, and each one is a working showpiece of what the studio is for:

| | JavaScript | Python |
|---|---|---|
| Draws: 2D and 3D graphics | [pictures.js](https://github.com/johnwylie70/pictures.js) | [Pyctures](https://github.com/johnwylie70/pyctures) |
| Plays: synths, samples, songs | [synths.js](https://github.com/johnwylie70/synths.js) | [synths](https://github.com/johnwylie70/synths-py) |
| Effects on the graphics card | [visualfx.js](https://github.com/johnwylie70/visualfx.js) | [pyvisualfx](https://github.com/johnwylie70/pyvisualfx) |
| Controls: dials, keyboards, scopes | [dials.js](https://github.com/johnwylie70/dials.js) | [pydials](https://github.com/johnwylie70/pydials) |
| Sheet music | [notation.js](https://github.com/johnwylie70/notation.js) | [pynotation](https://github.com/johnwylie70/pynotation) |

And the [Megademo](https://github.com/johnwylie70/megademo) puts all three sound libraries through twelve parts of demo-scene effects, in the style of the C64 and Amiga — the whole IDE demonstrated in three minutes of fun.

[![The Megademo: the title screen over a neon grid](videos/megademo-poster.jpg)](https://youtu.be/6fKMwrOik5k)

*[▶ Watch the Megademo on YouTube →](https://youtu.be/6fKMwrOik5k)*

Maths animations live at [pymations](https://github.com/johnwylie70/pymations), and [openclaw-circuit](https://github.com/johnwylie70/openclaw-circuit) connects Circuitry to the models your Circuit shares.

## Get it

**[Download the desktop app →](https://circuitry.dev/download)** — macOS, Windows and Linux, or open [circuitry.dev](https://circuitry.dev) in a browser and start with nothing to install. Free for non-commercial use.

---

The screenshots and videos on this page are of Circuitry Studio; the libraries above are MIT and live in their own repositories.
