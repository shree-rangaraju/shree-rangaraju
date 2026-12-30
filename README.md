<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="Shree Rangaraju, full-stack developer building agentic and generative AI systems" src="assets/banner-light.svg" width="100%">
  </picture>

  <p>
    <a href="https://github.com/shree-rangaraju"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-shree--rangaraju-181717?style=for-the-badge&logo=github&logoColor=white"></a>
    <img alt="Focus: Agentic AI" src="https://img.shields.io/badge/Agentic%20AI-6d5df6?style=for-the-badge">
    <img alt="Focus: Generative AI" src="https://img.shields.io/badge/Generative%20AI-0f9d8f?style=for-the-badge">
    <img alt="Focus: Full-stack engineering" src="https://img.shields.io/badge/Full--stack-3178C6?style=for-the-badge">
  </p>
</div>

<img src="assets/divider.svg" alt="" width="100%">

## About

I build full-stack systems and the agentic workflows around them. My recent work is about making AI agents do reliable, reviewable work: small single-purpose skills, clear vendor-neutral instructions, guardrails that are enforced in code, and human approval wherever a decision matters. I also build generative pipelines that run locally on open-weights models and procedural generation, with the origin of every asset recorded.

## At a glance

| Topic | Summary |
| :--- | :--- |
| **Focus** | Agentic AI, generative AI, full-stack engineering |
| **Agentic AI** | Skill-based workflows, guardrails, human-in-the-loop approval, regression checks |
| **Generative AI** | Local open-weights models, procedural generation, provenance and fact-checking |
| **Languages** | TypeScript, Go, Python, JavaScript, SQL |
| **Way of working** | Clear interfaces, versioned migrations, tests, written design notes |

## Agentic AI

I treat an agent like a capable new colleague: give it a clear brief, small well-scoped tools, firm boundaries and a reviewer. The workflow below is how I structure agent work.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agentic-flow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/agentic-flow-light.svg">
  <img alt="How I structure agent work: brief, plan, draft, verify, review and approve, with a retry loop from verify back to draft. Humans define the brief, review and approve. Guardrails sit under every step: scoped permissions, gated writes, provenance records and regression checks." src="assets/agentic-flow-light.svg" width="100%">
</picture>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>What I build</h3>
      <ul>
        <li><b>Skill-based workflows.</b> A multi-step job is split into small, single-purpose skills behind a router, so an agent loads only what the current step needs.</li>
        <li><b>Vendor-neutral instructions.</b> Plain Markdown that works across coding agents, not tied to one tool.</li>
        <li><b>Human checkpoints.</b> Previews at review points and explicit approval before anything consequential.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>How I keep it safe</h3>
      <ul>
        <li><b>Guardrails in code.</b> Scoped permissions, contained commands and gated writes, backed by tests that prove the boundaries hold.</li>
        <li><b>Regression checks.</b> Deterministic outputs and fixed checksums, so an agent's change cannot silently alter finished work.</li>
        <li><b>Clear provenance.</b> A record of where every asset came from and under what licence.</li>
      </ul>
    </td>
  </tr>
</table>

## Generative AI

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Local and reproducible</h3>
      <ul>
        <li>Generation runs offline on open-weights models, with no external service required.</li>
        <li>Procedural and code-authored media built from fixed seeds, so results can be reproduced exactly.</li>
        <li>Pinned versions and documented baselines for portable, repeatable runs.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>Trustworthy output</h3>
      <ul>
        <li>Fact-check passes that verify generated text against sources and record confidence.</li>
        <li>Automated quality checks on generated media, alongside human review.</li>
        <li>Licence and provenance tracking for everything that ships.</li>
      </ul>
    </td>
  </tr>
</table>

## Currently building

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Agent-assisted production</h3>
      A human-in-the-loop pipeline where agents do the legwork and people approve the result.
      <ul>
        <li>Skill-routed multi-step workflows</li>
        <li>Local generative components</li>
        <li>A review console and enforced guardrails</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>Developer infrastructure</h3>
      Systems-oriented tooling, built backend first.
      <ul>
        <li>Backend services written in Go</li>
        <li>A web console in React and TypeScript</li>
        <li>Reliability and clear interfaces ahead of features</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>Web application</h3>
      A content-driven product with a focus on readability.
      <ul>
        <li>Built with React and TypeScript</li>
        <li>Careful attention to accessibility and motion</li>
        <li>Lightweight, fast and easy to host</li>
      </ul>
    </td>
  </tr>
</table>

<sub>All three projects live in private repositories, so only the broad strokes are shared here.</sub>

## Engineering approach

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/principles-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/principles-light.svg">
  <img alt="Engineering approach: contracts first, safe migrations, tested boundaries, living docs, and accessible, secure defaults." src="assets/principles-light.svg" width="100%">
</picture>

<details>
<summary>The same principles in text</summary>

- **Contracts first.** Interfaces between components are specified before they are built.
- **Schemas that evolve safely.** Database changes ship as versioned migrations, never as manual edits.
- **Tested boundaries.** Unit and integration tests cover the critical paths.
- **Living documentation.** Architecture notes and API references live next to the code they describe.
- **Accessible, secure defaults.** Strict security headers, keyboard support and reduced-motion handling from the start.

</details>

## Tech stack

| Area | Technologies |
| :--- | :--- |
| **AI engineering** | ![Agent workflows](https://img.shields.io/badge/Agent_workflows-6d5df6?style=flat-square) ![Skills and instructions](https://img.shields.io/badge/Skills_and_instructions-8b7bff?style=flat-square) ![Guardrails](https://img.shields.io/badge/Guardrails-0f9d8f?style=flat-square) ![Human in the loop](https://img.shields.io/badge/Human--in--the--loop-0f766e?style=flat-square) ![Local generative models](https://img.shields.io/badge/Local_generative_models-3b2fc9?style=flat-square) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) |
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **Backend and data** | ![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white) ![REST](https://img.shields.io/badge/REST_APIs-0F766E?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| **Testing** | ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white) ![Go test](https://img.shields.io/badge/Go_test-00ADD8?style=flat-square&logo=go&logoColor=white) ![Regression checks](https://img.shields.io/badge/Regression_checks-6d5df6?style=flat-square) |
| **Platform and tools** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white) ![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=flat-square&logo=netlify&logoColor=white) |

<img src="assets/divider.svg" alt="" width="100%">

## Connect

<a href="https://github.com/shree-rangaraju"><img alt="Follow on GitHub" src="https://img.shields.io/badge/Follow%20on%20GitHub-181717?style=for-the-badge&logo=github&logoColor=white"></a>

<sub>Most of my current work is private. If you would like to talk about it or collaborate, follow me on GitHub and get in touch from there.</sub>

<img src="assets/footer-wave.svg" alt="" width="100%">
