<p align="center">
  <img src="./header.svg" alt="Abhyudai Singh Bais — Agent engineer, AI/ML enthusiast, late-night builder, morning sleeper" width="100%">
</p>

<p align="center">
  <i>I build agents. Mostly at night.</i>
</p>

### what i build

Software that has to earn trust instead of asking for it. Most of my projects
start from something that annoyed me, and end with a system that can show its
evidence, admit what it cannot prove, or refuse to act when it is not sure.
I am an AI/ML student at SRM University-AP.

### the main ones

**[Pawse](https://github.com/asingh1192/Pawse)** · Windows app, C# / WPF

I wanted something to keep me off distracting tabs, like a friend watching
over my shoulder. The apps I found did not fit, and the ones that came close
wanted a subscription. So I built Milo, a pixel dog who lives on the desktop,
warns me when I drift, and eventually slaps the tab closed. He runs 100%
locally, only ever clicks a tab's real close button, and aborts if he cannot
find it with certainty. Closing the wrong tab to prove a point would be a
bug, not a feature.

**[NightLedger](https://github.com/asingh1192/nightledger)** · TypeScript, SonarQube, Omega

An agent that fixes technical debt overnight sounds great until you ask who
checks its homework. NightLedger splits the job: Scout classifies SonarQube
issues, Fixer patches one at a time on its own branch, Verifier runs the
proof checks, Reporter writes the morning report. A draft pull request opens
only after verification passes. Issues that are unsafe or ambiguous, like a
duplicate `case` where the intended value is unknowable, go into a refusal
ledger with the reason recorded. Built for the WeMakeDevs Night Shift
hackathon, tested on
[debt-orchard](https://github.com/asingh1192/debt-orchard), a codebase I
seeded with deliberate mess.

**[Vestige](https://github.com/asingh1192/Vestige)** · Java

Deleting a file is easy. Proving it was destroyed, to someone who does not
trust the person who ran the tool, is the actual problem. Vestige is a
library and CLI for verifiable secure data destruction with immutable audit
trails and cryptographic evidence. It also says its limits out loud:
user-space Java can verify logical-level destruction, not physical flash.
Every claim in the README points to a test or an experiment.

**[ClinicalTriageEnv](https://github.com/asingh1192/clinical-triage-env)** · Python, OpenEnv

An emergency-department environment where an agent assigns ESI triage
levels, orders interventions, and decides who gets discharged, admitted, or
escalated to ICU. The reward function is the point: contraindicated
medication and unsafe discharge cost more than a slow correct answer earns.
All patients are synthetic.

### other work

**[kolma](https://github.com/LangerSword/kolma)** is our team's compression
engine: eight methods behind one interface, and an Analyzer that samples a
file and measures before choosing. My part was the Analyzer integration,
including vetoing already-compressed files like JPEG and MP4, plus the
benchmark design. **[Low-code-agent](https://github.com/asingh1192/Low-code-agent)**
turns a goal written in plain language into an Observer → Analyst →
Decision-Maker pipeline over FastAPI, Streamlit, MySQL, and Gemini.

### how i work

Reproduce first, then fix. Verify the claim, not the summary. Keep the diff
small enough to explain. When a tool tells me something is done, I check the
diff before I believe it.

Right now I am working toward my first merged pull request in a major
open-source agent project, learning how real projects run from the inside:
issues, claiming, setup, tests, review.

### toolbox

Java · Python · TypeScript · C# · C/C++ · .NET / WPF · FastAPI · Docker ·
MySQL · SonarQube · GitHub Actions

### contribution graph

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/asingh1192/asingh1192/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/asingh1192/asingh1192/output/github-contribution-grid-snake.svg">
    <img alt="A snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/asingh1192/asingh1192/output/github-contribution-grid-snake.svg">
  </picture>
</p>

<p align="center"><sub>The snake eats what I commit. Mostly at night.</sub></p>

---

[linkedin](https://www.linkedin.com/in/abhyudai-singh-bais-070216360/) ·
[github](https://github.com/asingh1192)

<sub>Built in public, one verified claim at a time.</sub>
