<div align="center">

<img src="banner.svg" width="100%" alt="Balyam Tilak — Full-Stack & AI Developer" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A0A0C?style=for-the-badge&logo=linkedin&logoColor=FFFFFF&labelColor=FF334B)](https://www.linkedin.com/in/tilakbalyam/)
[![Email](https://img.shields.io/badge/tilak2276%40gmail.com-0A0A0C?style=for-the-badge&logo=gmail&logoColor=FFFFFF&labelColor=24242B)](mailto:tilak2276@gmail.com)
[![GitHub](https://img.shields.io/badge/%40tilak2276-0A0A0C?style=for-the-badge&logo=github&logoColor=FFFFFF&labelColor=24242B)](https://github.com/tilak2276)

</div>

<br/>

I'm **Balyam Tilak**, a full-stack JavaScript developer building reliable web and AI-powered applications end to end — from responsive React interfaces to hardened Node.js APIs, streaming LLM/RAG pipelines, and MongoDB data models.

| Focus | Primary Stack | Featured Work | Status |
| :--- | :--- | :--- | :--- |
| Full-Stack & AI Web | MERN · SSE · RAG · AST Tooling | [BuilderAI](https://github.com/tilak2276/Builder) · [SourceQuery](https://github.com/tilak2276/SourceQuery) · [Prescripto](https://github.com/tilak2276/Prescripto) | Open to opportunities |

<br/>

<img src="rule.svg" width="100%" alt="" />

### Selected Work

<table width="100%" border="0" cellpadding="0" cellspacing="12">
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/tilak2276/Builder">
        <img src="card-builder.svg" width="100%" alt="BuilderAI — Full-Stack AI Website Builder" />
      </a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/tilak2276/SourceQuery">
        <img src="card-sourcequery.svg" width="100%" alt="SourceQuery — Local-First RAG & Live GitHub Q&A" />
      </a>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <a href="https://github.com/tilak2276/Prescripto">
        <img src="card-prescripto.svg" width="50%" alt="Prescripto — Full-Stack MERN Doctor Appointment Platform" />
      </a>
    </td>
  </tr>
</table>

<p align="center">
  <sub><b>Live demos:</b> <a href="https://builder-six-fawn.vercel.app">BuilderAI ↗</a> · <a href="https://prescripto-psi-orpin.vercel.app">Prescripto ↗</a></sub>
</p>

<details>
<summary><b>Engineering highlights across flagship projects</b></summary>

<br/>

**BuilderAI** ([repo](https://github.com/tilak2276/Builder) · [live](https://builder-six-fawn.vercel.app))
- **AST-validated codegen & self-healing** — checks every generated JS/JSX file with `@babel/parser`, feeding exact line/column errors back to the LLM for targeted auto-repair (up to 2 attempts)
- **JSX-aware void-element scanner** — fixed regex corruption on arrow functions (`=>` → `= />`) by tracking brace depth, strings, template literals, and comments
- **Streaming, versioning & safety** — real-time SSE build events with `AbortController` cancellation, 25-snapshot version diffs and one-click rollback, Helmet + Zod + hourly rate limiting, `GenerationLog` telemetry, runnable Vite ZIP export, and GitHub Actions CI

**SourceQuery / Grounded** ([repo](https://github.com/tilak2276/SourceQuery))
- **Dual-mode RAG** — local PDF/TXT/MD indexing (`Xenova/all-MiniLM-L6-v2` embeddings, SHA-256 deduplication, Atlas `$vectorSearch` with cosine fallback) plus zero-clone live GitHub repository Q&A with clickable line-range citations
- **Endless Interview Mode** — grounded mock interviews (`Foundations` / `Intermediate` / `Senior`) with `0–10` grading, probing follow-ups, and model answers
- **Multi-provider & tested** — switches between Gemini/OpenAI-compatible, Ollama, and Anthropic via env config; `crypto.scrypt` auth with `httpOnly` sessions, live Pipeline Inspector over SSE, and 25 `node --test` unit tests

**Prescripto** ([repo](https://github.com/tilak2276/Prescripto) · [live](https://prescripto-psi-orpin.vercel.app))
- **Atomic slot booking** using MongoDB `findOneAndUpdate` to prevent double-booking race conditions, with automatic slot release on patient, doctor, or admin cancellation
- **Role-based auth & hardening** — JWT with 7-day expiry (`authUser`, `authDoctor`, `authAdmin`), bcrypt hashing, custom security headers, sliding-window rate limiting, and centralized error handling
- **Payments, media & docs** — lazy-initialized Stripe & Razorpay clients, Cloudinary uploads, OpenAPI 3.0 spec with Swagger UI at `/api-docs`, printable PDF receipts, SVG analytics dashboards, Docker Compose, and a `node --test` suite

</details>

<br/>

<img src="rule.svg" width="100%" alt="" />

### Toolbox

| Layer | Technologies |
| :--- | :--- |
| **Languages** | JavaScript (ES6+), HTML5, CSS3 |
| **Frontend** | React 18, Vite, Tailwind CSS, React Router, Axios, Sandpack |
| **Backend & APIs** | Node.js (ESM), Express 4 / 5, REST APIs, SSE Streaming, Zod, Helmet, JWT, bcrypt / `crypto.scrypt`, OpenAPI 3.0 |
| **AI & RAG** | OpenRouter, Gemini / Ollama / Anthropic APIs, `Xenova/all-MiniLM-L6-v2`, Atlas `$vectorSearch`, `@babel/parser` AST |
| **Data & Integrations** | MongoDB, Mongoose, Cloudinary, Stripe, Razorpay |
| **Tooling & CI** | Docker, Docker Compose, Git, GitHub Actions, Vercel, Postman, `node --test` |

<div align="center">
<br/>
<img src="https://skillicons.dev/icons?i=js,react,vite,tailwind,nodejs,express,mongodb,docker,git,githubactions,vercel,postman&theme=dark" alt="Tech Stack Icons" />
</div>

<br/>

<img src="rule.svg" width="100%" alt="" />

### Right Now

- Building **AI-powered developer tools & RAG workflows** — AST self-healing, grounded retrieval, and inspectable streaming pipelines
- Strengthening **backend reliability** — strict validation, rate limiting, automated `node --test` suites, and GitHub Actions CI
- Polishing **UI craft** — responsive layouts, clear loading/error states, and subtle motion that stays out of the user's way

<br/>

<img src="rule.svg" width="100%" alt="" />

### Activity

<div align="center">

<table border="0" cellpadding="0" cellspacing="8">
  <tr>
    <td>
      <img
        height="165"
        src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=tilak2276&theme=github_dark"
        alt="Balyam Tilak's GitHub stats"
      />
    </td>
    <td>
      <img
        height="165"
        src="https://streak-stats.demolab.com/?user=tilak2276&theme=dark&background=0A0A0C&border=24242B&ring=FF334B&fire=FF334B&currStreakLabel=FAFAFA&sideLabels=A1A1AA&dates=71717A"
        alt="Balyam Tilak's GitHub streak"
      />
    </td>
  </tr>
</table>

</div>

<br/>

<img src="rule.svg" width="100%" alt="" />

<div align="center">
<sub><b>Balyam Tilak</b> · Always happy to chat about full-stack engineering, AI/RAG apps, or interesting collaborations · <a href="mailto:tilak2276@gmail.com">tilak2276@gmail.com</a></sub>
</div>
