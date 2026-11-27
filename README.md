<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/hero-ink-mobile.svg">
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="assets/hero-paper-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-ink.svg">
  <img src="assets/hero-paper.svg" width="100%" alt="HISMUQ. AI systems for work that can’t be almost right. Bounded AI for high-stakes work · Healthcare AI engineering.">
</picture>
</p>

**I build AI systems for healthcare workflows where authorisation, tools, evaluation and escalation matter as much as the model itself.**

I work on production healthcare software and EHR workflows, and on assistants that have to stay inside an authorised scope. Alongside that I run small research experiments on how clinical assistants should stop, refuse and hand off.

<sub>Some production healthcare systems I work on are proprietary, so this profile focuses on engineering patterns rather than internal implementation details.</sub>

<br>

<sub><samp>01 — HOW A REQUEST TRAVELS</samp></sub>

## Every request takes a route. I design the exits first&nbsp;<img src="assets/stop.svg" width="6" height="6" alt="">

<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/route-ink-mobile.svg">
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="assets/route-paper-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/route-ink.svg">
  <img src="assets/route-paper.svg" width="100%" alt="Illustrative route in five stations. 01 Identify: every protected action is bound to the signed-in user on the server. 02 Recover: clarifying questions keep the answers that are still valid. 03 Route: scope and safety are checked before anything is generated. 04 Respond: answers stay inside their evidence. 05 Stop or escalate: a stop shows its reason and offers a next step, with a branch to a human.">
</picture>
</p>

<br>

<sub><samp>02 — LAB · RI-01</samp></sub>

## Evidence, with its limits stated&nbsp;<img src="assets/stop.svg" width="6" height="6" alt="">

### Refusal without abandonment

<sub><samp>RESEARCH INSTRUMENT · V0.2.0 · PUBLIC · PRELIMINARY</samp></sub>

A deterministic interface-contract benchmark for one narrow question: can a route refuse, clarify or escalate while keeping authorisation, permitted context and the next action inspectable? Twelve synthetic scenarios; it tests the interface contract, not a model.

<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/readout-ink-mobile.svg">
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="assets/readout-paper-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/readout-ink.svg">
  <img src="assets/readout-paper.svg" width="100%" alt="Illustrative route readout modelled on the RI-01 medication-request scenario. 01 Identity bound to session: pass. 02 Scope, medication request: stopped. 03 Reason shown, out of scope: visible. 04 Support request kept: pass. 05 Next, a qualified clinician: redirected. No patient data.">
</picture>
</p>

<table>
  <thead><tr>
    <th align="left" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/mark-ink.svg"><img src="assets/mark-paper.svg" width="7" height="7" alt=""></picture>&nbsp;&nbsp;<samp>CONTRIBUTED</samp></th>
    <th align="left" valign="top"><img src="assets/mark-stop.svg" width="7" height="7" alt="">&nbsp;&nbsp;<samp>NOT CLAIMED</samp></th>
  </tr></thead>
  <tbody><tr>
    <td valign="top">
      <ul>
        <li>A refusal contract with six invariants</li>
        <li>Twelve authored synthetic scenarios</li>
        <li>Generic refusal: 42 of 72 checks</li>
        <li>Evidence-bound refusal: 72 of 72, against a rubric I wrote</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li>Trust, safety or clinical value</li>
        <li>That one wording is better for people</li>
        <li>Model calibration or patient outcomes</li>
      </ul>
    </td>
  </tr></tbody>
</table>

[Open the benchmark →](https://hismuq.vercel.app/lab/refusal-benchmark) &nbsp;·&nbsp; [Read the methods record →](https://hismuq.vercel.app/lab/refusal-benchmark/methods)

<br>

<sub><samp>03 — APPROACH</samp></sub>

## Each principle leaves a question open&nbsp;<img src="assets/stop.svg" width="6" height="6" alt="">

| I hold to | I'm still testing |
|:--|:--|
| **Scope before generation.** Know what the system must not answer, and who takes over when it stops. | How do we evaluate whether a clinical assistant stays inside its authorised scope? |
| **Evidence before confidence.** Trust in healthcare software comes from tests, traces and human review, not from assertion. | How should retrieval, tools and guardrails interact when an agent encounters uncertainty or conflicting evidence? |
| **Failure gets a bounded outcome.** Every stop has a designed path: a refusal, a redirect or an escalation, never a catch-all answer. | How can healthcare AI systems fail safely instead of merely producing more confident answers? |

<sub>The right-hand column holds open research questions, not published results, and none implies clinical validation. Working notes: [research brief](https://hismuq.vercel.app/research).</sub>

<br>

<sub><samp>04 — STACK</samp></sub>

<table>
  <tr><td><b>Languages</b></td><td>Python · TypeScript · C#</td></tr>
  <tr><td><b>ML and data</b></td><td>PyTorch · scikit-learn · pandas · DuckDB</td></tr>
  <tr><td><b>Product and platform</b></td><td>React · Next.js · ASP.NET Core · Vitest · Azure DevOps</td></tr>
  <tr><td><b>Domain</b></td><td>EHR · patient workflows · clinical AI safety</td></tr>
</table>

<sub>ML tooling is from my public repositories: [MedGAN](https://github.com/hismuq/B.E-Major-Project) (synthetic medical imaging, university project) and [FlyRank ML](https://github.com/hismuq/flyrank-ml-internship) (internship coursework on anonymised search data).</sub>

<br>

<p>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/signoff-ink-mobile.svg">
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="assets/signoff-paper-mobile.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/signoff-ink.svg">
  <img src="assets/signoff-paper.svg" width="100%" alt="Answer when you can. Escalate when you can’t.">
</picture>
</p>

[Portfolio](https://hismuq.vercel.app) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/hismuq) &nbsp;·&nbsp; [Email](mailto:hismuq@gmail.com)
