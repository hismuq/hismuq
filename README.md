<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/hero-mobile-dark.svg">
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img src="assets/hero-dark.svg" alt="Animated Hismuq identity console showing an abstract particle mark, AI and healthcare systems metadata, and a live runtime state." width="100%">
</picture>

### Bounded AI for high-stakes work

<samp>HEALTHCARE&nbsp;AI&nbsp;ENGINEERING</samp>

[Portfolio](https://hismuq.vercel.app) &nbsp;·&nbsp; [Research](https://hismuq.vercel.app/research) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/hismuq) &nbsp;·&nbsp; [Email](mailto:hismuq@gmail.com)

<br>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/runtime-trace-mobile-dark.svg">
  <source media="(prefers-color-scheme: light) and (max-width: 640px)" srcset="assets/runtime-trace-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/runtime-trace-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/runtime-trace-light.svg">
  <img src="assets/runtime-trace-dark.svg" alt="Hismuq reliability runtime trace from request through grounding, action and boundary checking to answer or escalation.">
</picture>

<sub>The reliability trace I design around. This page follows the same five steps.</sub>

</div>

## What I build
<samp>01 · REQUEST · INTENT</samp>

**AI systems for healthcare workflows where authorization, tools, evaluation and escalation matter as much as the model itself.**

I work on production healthcare software and EHR workflows, and on assistants that have to stay inside an authorized scope. Alongside that, I run small research experiments on how clinical assistants should stop, refuse and hand off.

<table>
  <tr>
    <td valign="top"><samp>HEALTHCARE&nbsp;AI</samp></td>
    <td>Production healthcare software and AI-assisted workflows across EHR experiences.</td>
  </tr>
  <tr>
    <td valign="top"><samp>AGENT&nbsp;SYSTEMS</samp></td>
    <td>Assistants that combine tools, authorization boundaries and bounded outcomes.</td>
  </tr>
  <tr>
    <td valign="top"><samp>RELIABILITY</samp></td>
    <td>Evaluation, guardrails, failure handling and escalation for systems that need clear boundaries.</td>
  </tr>
</table>

## Selected work
<samp>02 · GROUND · EVIDENCE</samp>

<table>
  <tr>
    <td valign="top" width="34%">
      <b>Sparkle AI</b><br>
      <samp>PATIENT-FACING ASSISTANT<br>BEHAVIORAL-HEALTH EHR<br>PROPRIETARY</samp>
    </td>
    <td valign="top">
      Bounded booking and care-navigation workflows, with authorization bound to the signed-in patient and explicit stop and escalation paths.
      <br><br>
      <a href="https://hismuq.vercel.app/work/sparkle-ai">Case study →</a>
    </td>
  </tr>
  <tr>
    <td valign="top" width="34%">
      <b>HealthVision</b><br>
      <samp>BEHAVIORAL-HEALTH EHR<br>FOUR ROLE-BASED PORTALS<br>PROPRIETARY</samp>
    </td>
    <td valign="top">
      Production engineering where the screen, the saved record and downstream state have to agree, checked across roles, viewports and accessibility audits.
      <br><br>
      <a href="https://hismuq.vercel.app/work/healthvision">Case study →</a>
    </td>
  </tr>
  <tr>
    <td valign="top" width="34%">
      <b>Refusal Without Abandonment</b><br>
      <samp>RESEARCH INSTRUMENT<br>PUBLIC · PRELIMINARY</samp>
    </td>
    <td valign="top">
      A deterministic benchmark of how an assistant's refusal and escalation contracts keep scope, context and next action visible. 12 synthetic scenarios; tests the interface contract, not a model.
      <br><br>
      <a href="https://hismuq.vercel.app/lab/refusal-benchmark">Benchmark →</a> &nbsp;·&nbsp; <a href="https://hismuq.vercel.app/lab/refusal-benchmark/methods">Methods →</a>
    </td>
  </tr>
</table>

<sub>Some production healthcare systems I work on are proprietary, so this profile focuses on engineering patterns rather than internal implementation details.</sub>

## Stack
<samp>03 · ACT · TOOLS</samp>

<table>
  <tr>
    <td valign="top"><samp>LANGUAGES</samp></td>
    <td><code>Python</code> <code>TypeScript</code> <code>C#</code></td>
  </tr>
  <tr>
    <td valign="top"><samp>ML&nbsp;+&nbsp;DATA</samp></td>
    <td><code>PyTorch</code> <code>scikit-learn</code> <code>pandas</code> <code>DuckDB</code></td>
  </tr>
  <tr>
    <td valign="top"><samp>PRODUCT&nbsp;+&nbsp;PLATFORM</samp></td>
    <td><code>React</code> <code>Next.js</code> <code>ASP.NET&nbsp;Core</code> <code>Vitest</code> <code>Azure&nbsp;DevOps</code></td>
  </tr>
  <tr>
    <td valign="top"><samp>DOMAIN</samp></td>
    <td><code>EHR</code> <code>patient&nbsp;workflows</code> <code>clinical&nbsp;AI&nbsp;safety</code></td>
  </tr>
</table>

<sub>ML tooling is from my public repositories: [MedGAN](https://github.com/hismuq/B.E-Major-Project) (synthetic medical imaging, university project) and [FlyRank ML](https://github.com/hismuq/flyrank-ml-internship) (internship coursework on anonymized search data).</sub>

## Approach
<samp>04 · CHECK · SCOPE</samp>

1. **Scope before generation.** Know what the system must not answer, and who takes over when it stops.
2. **Evidence before confidence.** Trust in healthcare software comes from tests, traces and human review, not from assertion.
3. **Failure gets a bounded outcome.** Every stop has a designed path: a refusal, a redirect or an escalation, never a catch-all answer.

### Research direction

I'm interested in making healthcare AI systems more reliable under real workflow constraints. These are open research questions, not published results, and none implies clinical validation.

<table>
  <tr>
    <td valign="top"><samp>AUTHORIZATION</samp></td>
    <td>How do we evaluate whether a clinical assistant stays inside its authorized scope?</td>
  </tr>
  <tr>
    <td valign="top"><samp>UNCERTAINTY</samp></td>
    <td>How should retrieval, tools and guardrails interact when an agent encounters uncertainty or conflicting evidence?</td>
  </tr>
  <tr>
    <td valign="top"><samp>SAFE&nbsp;FAILURE</samp></td>
    <td>How can healthcare AI systems fail safely instead of merely producing more confident answers?</td>
  </tr>
</table>

Working notes: [research brief](https://hismuq.vercel.app/research).

## Escalation path
<samp>05 · OUTCOME · ANSWER / ESCALATE</samp>

Anything this page can't answer, escalate to a human: **[Email](mailto:hismuq@gmail.com)** &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/hismuq)

<div align="center">
<br>

**Answer when you can. Escalate when you can't.**

<samp>■ END OF TRACE</samp>

</div>
