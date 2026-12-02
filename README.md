# Cornell AI Strategy · New Member Education

A curriculum and interactive course site that teaches members of a student AI consulting club to scope problems, build and test useful software with AI, and make responsible recommendations for real client engagements.

[Live NME hub](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/) · [Start with Week 1](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-1/) · [Closing discussion: AI Companies & Ethics](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-9/)

![Week 1 desktop hero with the lesson introduction and chapter navigation](docs/screenshots/week-1-hero-desktop.png)

## About the project

Cornell AI Strategy (CAIS) is a student consulting club that delivers workflow automation, research, and go-to-market analysis through real client engagements. New members arrive with different backgrounds, some technical and some business-focused, and need a shared foundation.

Designed and built by **Salloni Kapoor, Co-founder and Director of Technology & New Member Education at CAIS** for **17 new members** in Fall 2026. Eight lessons are published: Weeks 1–7 and Week 9. The semester closes with the December 2 discussion on AI companies and ethics. Lessons remain available as references after the live sessions.

## The approach

- **Start with judgment.** LLMs generate plausible text, so members learn to recognize predictable failures and assign workflow steps to an LLM, code, or a person, with a check attached.
- **Define the problem before choosing a tool.** Discovery, measurable success criteria, scope, and prompting establish what a useful result should look like.
- **Learn by testing.** Members probe model failures, inspect structured outputs, question predictions, reconcile messy data, and observe successful and failed API requests.
- **Build a portfolio in stages.** Five portfolio pieces cover a workflow blueprint, a scoping brief, and three stages of a personal software project: a published first version, data cleaning and validation, and a live API feature. Practice and discussion sessions do not all require submissions.
- **Use invented or public material.** Portfolio work excludes information from real client engagements, including prompts and screenshots. The lessons address confidentiality, secret keys, provider policies, and failure handling.

## Fall 2026 curriculum

The table below mirrors the titles and dates in [the site's schedule data](src/data/weeks.json). The original schedule has ten numbered slots, but only eight lesson pages are published. Week 9 explicitly closes the semester. Weeks 8 and 10 remain unpublished entries in the hub; they are not promised future releases.

| Week | Date | Topic | Publication status |
| --- | --- | --- | --- |
| 1 | September 30 | LLMs & the AI Landscape | [Available](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-1/) |
| 2 | October 7 | Scoping the Engagement | [Available](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-2/) |
| 3 | October 14 | Prompting & Structured Outputs | [Available](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-3/) |
| 4 | October 21 | Machine Learning Fundamentals | [Available](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-4/) |
| 5 | October 28 | AI-Assisted Coding | [Available](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-5/) |
| 6 | November 4 | Data Cleaning & Validation | [Available](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-6/) |
| 7 | November 11 | APIs & Automation | [Available](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-7/) |
| 8 | November 18 | Retrieval & Grounding | Not published |
| 9 | December 2 | AI Companies & Ethics | [Available](https://sallonikapoor.github.io/Cornell-AI-Strategy-NME/week-9/) |
| 10 | December 9 | Portfolio Review | Not published |

**No session on November 25 (Thanksgiving break).**

## Inside the published lessons

- **Week 1: LLMs & the AI Landscape.** An illustrative token-prediction demo, grounding and citation probes, consistency and math checks, and a six-step capability sort connect model behavior to workflow design. Portfolio piece #1 is an **AI Workflow Blueprint**.
- **Week 2: Scoping the Engagement.** A click-through worked example and an interactive discovery activity teach members to turn a requested solution into a defined problem, measurable outcome, and manageable scope. Portfolio piece #2 is a **Scoping Brief**. Separate facilitator notes and printable client cards are documented in the [support-page guide](README-live-session.md).
- **Week 3: Prompting & Structured Outputs.** Progressive prompt examples, output checks, and practice exercises show how context, tasks, rules, formats, and examples affect results. Members test consistency and distinguish valid formatting from correct content. No deliverable is required.
- **Week 4: Machine Learning Fundamentals.** Classification, regression, clustering, training and held-back data, feature choices, and evaluation are taught through quizzes and a call-list exercise. Members compare machine learning with rules, language models, and human judgment. No deliverable is required.
- **Week 5: AI-Assisted Coding.** Members define requirements, set up their tools, build in small tested steps, document a debugging example, and publish with GitHub Pages. Portfolio piece #3 is **version 1 of a personal project**, with a README, test table, and build log.
- **Week 6: Data Cleaning & Validation.** Downloadable raw and clean CSV examples support a problem log, documented manual decisions, repeatable cleaning code, row reconciliation, a data contract, and tests written before validation code. Portfolio piece #4 extends the project with **validated CSV imports and a live tests page**.
- **Week 7: APIs & Automation.** Copyable code samples and a live Open-Meteo demo expose request URLs, JSON, status codes, and failures. The lesson covers timeouts, response checks, caching, keys, rate limits, CORS, and automation. Portfolio piece #5 adds **a live API feature with failure handling and response tests**; automation is optional.
- **Week 9: AI Companies & Ethics.** Sourced timelines and discussion questions cover training data, open and closed models, company governance, safety, and military use. The closing discussion connects those choices to provider recommendations. There is no deliverable.

## Built with

**HTML / CSS / JavaScript · Node · GitHub Actions · Claude · Codex**

The site uses dependency-free HTML, CSS, and JavaScript. A Node 22 build script assembles registered pages from shared partials, versions assets, and validates local links, anchors, and duplicate IDs. GitHub Actions builds and deploys the generated site to GitHub Pages. Claude and Codex supported development; the course site makes no AI model API calls.

The hub and lessons share a header, sidebar, footer, typography, and responsive styles. Each lesson loads its own additional CSS and JavaScript. Semantic HTML, keyboard-navigable controls, visible focus states, native accordions, and reduced-motion support make the material usable across devices.

The site has no accounts or tracking code and does not store practice answers or lesson progress. Week 7 sends weather requests to Open-Meteo only when a reader clicks a demo button. Other model exercises run in members' own tools; portfolio submissions use linked Google Drive folders. The site uses Google Fonts with system-font fallbacks.

## Screenshots

These screenshots document the site's design and Week 1 interactions. The hub image is an earlier snapshot; the curriculum table above reflects the current published lessons.

### Hub

![Earlier desktop NME hub snapshot with session information and the fall schedule](docs/screenshots/hub-desktop.png)

### Failure modes

![Week 1 failure explanations connecting examples, causes, and defenses](docs/screenshots/week-1-failures-desktop.png)

### Capability sort

![Week 1 workflow capability sort with a selected answer and its explanation](docs/screenshots/week-1-sort-desktop.png)

### Mobile

![Week 1 on mobile with the club header, horizontal chapter navigation, and lesson introduction](docs/screenshots/week-1-mobile.png)

## Run locally and extend the site

With Node 22 and Python 3 installed, run from the repository root:

```sh
node scripts/build.mjs
python -m http.server 4174 --directory dist
```

Open the [local preview](http://localhost:4174/). No dependency installation is required. Authored content lives in `src/`; `dist/` is disposable build output and is not committed.

To add a lesson, start from `src/weeks/_template.html`, register the page and its assets in `src/pages.json`, and update `src/data/weeks.json`. Shared layout components live in `src/partials/`; lesson-specific assets live in `src/assets/css/` and `src/assets/js/`. The Week 6 example CSV files live in `src/assets/data/week-6/`.

See the [development guide](docs/DEVELOPMENT.md) for build, preview, publishing, and maintenance instructions. GitHub Pages must use **GitHub Actions** as its publishing source. When lesson availability changes, update this README's curriculum table and lesson summaries as well as the hub data.

## Contact

Salloni Kapoor · [sk3482@cornell.edu](mailto:sk3482@cornell.edu) · [LinkedIn](https://www.linkedin.com/in/sallonikapoor/)
