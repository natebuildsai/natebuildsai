# Nate Builds AI

**Human-led. AI-powered.**

I'm an independent AI engineer. I build the systems that let AI agents do real engineering work under human authority:
- runtimes with permission boundaries and cost guards;
- infrastructure that keeps inference costs honest;
- a written methodology for directing a fleet of AI agents without losing control of quality.

I'm preparing to bring that practice to practical AI integration and automation for small businesses.

## Flagship

**OpenAgent** — an owner-controlled agent runtime.
- One runtime serves a local Web interface, a CLI and an interactive Senior agent.
- A Headless worker mode for other agent systems is implemented on an unpromoted development candidate.
- The runtime is designed to hold authority, routing, cost and evidence itself, instead of trusting the model with them.

*Status: pre-release, private. Accepted version 0.5.1; later work on unpromoted candidates; engineering currently paused.*

## How the work is run

**TDC — The Director's Contract (1.0.0)** is the governance method behind everything here.
- An owner directs.
- A Director writes bounded contracts.
- Senior agents design and review.
- Workers implement only already-designed changes.
- An independent reviewer challenges every material result.
- Acceptance is evidence-based, and missing authority fails closed.

*Status: in daily use. A portable public edition is in preparation.*

## Engineering and research programs

| Project | What it is | Status |
| --- | --- | --- |
| The People's Inference (TPI) | Inference infrastructure that keeps one exact model intent while choosing among a changing market of qualified providers, with nanodollar accounting and honest handling of unknown cost. | Private, in active use · write-up planned |
| Delegates | A delegation system: a senior AI engineer hands bounded implementation tasks to lower-cost worker models, under admission control, runaway guards and a strict set of terminal outcomes. Its behavior is the model for OpenAgent's Headless mode. | Private, in active use · write-up planned |
| Feather | Research into running mixture-of-experts models locally on modest hardware (8 GB GPU, 16 GB RAM): expert caching, streaming and measurement tooling. | Research · no model run yet |

## Showcases in development

| Project | What it is | Status |
| --- | --- | --- |
| Kinthra | A local-first world of AI residents with their own plans, memory and continuity, built on world truth rather than scripted behavior. | In development |
| Worlds of Ascension | A strategy game (Godot) built with AI-assisted engineering under the same governance method. | In development · internal pre-1.0 |

## Released

| Project | What it is |
| --- | --- |
| [Tether](https://github.com/natebuildsai/tether) | A cross-platform desktop physics toy for GNOME Shell and Windows: grab, throw, snap, reattach and launch a tethered object through hoops. GPL-3.0-or-later. |

## Working principles

- **Human direction and review.** AI agents do substantial engineering, always under written contracts and independent review.
- **Honest status.** Released, pre-release, research and in-development work are labelled as exactly that.
- **Honest numbers.** Costs are measured where possible, and estimates are labelled as estimates.

**Contact:** [natebuildsai.com](https://natebuildsai.com)
