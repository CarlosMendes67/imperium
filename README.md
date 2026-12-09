<h1 align="center">🏗️ IMPERIUM</h1>

<p align="center">
  <a href="https://carlosmendes67.github.io/imperium">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=C2410C&center=true&vCenter=true&width=600&lines=Know+if+a+job+makes+money+before+it+ends;Jobs%2C+quotes%2C+costs+and+collections;The+AI+proposes%2C+a+person+decides;Every+number+shows+its+source" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-MVP_in_development-C2410C?style=for-the-badge" alt="Status: MVP in development"/>
  <img src="https://img.shields.io/badge/Built_with-Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Built with Claude Code"/>
  <img src="https://img.shields.io/badge/Market-Portugal-1B1F23?style=for-the-badge" alt="Market: Portugal"/>
</p>

---

## 🧠 About

**AI-assisted business management for construction and trade companies**

IMPERIUM brings jobs, quotes, costs, supplier invoices, the site diary and collections into one place, and tells the manager in time when a job is losing margin, and why.

- 🔹 For technical companies with 5 to 50 people: construction and renovation, electrical, plumbing, carpentry and metalwork
- 🔹 The AI reads invoices and site notes and proposes records; a person confirms every write
- 🔹 Margin per job is calculated deterministically from real costs, and every AI number cites its source

> This repository only publishes the presentation page (GitHub Pages). The app's source code is in a private repository. IMPERIUM does not issue invoices: that stays in the company's certified invoicing software.

---

## 🌟 Progress

**✅ Done (foundation)**
- 🏢 **Companies and roles** — 4 roles, invitations and an audit log
- 👥 **Clients and suppliers** — Portuguese tax ID (NIF) validation and CSV/Excel import
- 🏗️ **Jobs** — Statuses and team; site managers only see their own jobs
- 🧾 **Quotes** — By chapter, with a price book, versions and extra works, exported to PDF

**🔜 Next**
- 📄 AI reading of supplier invoices, with confirmation
- 🎙️ Site diary by voice and photos
- 📉 Projected margin per job, with alerts and the cause
- 💶 Collections and export to certified invoicing software

---

## 🛠️ Tech Stack

<p align="left">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/PostgreSQL_RLS-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL with RLS"/>
  <img src="https://img.shields.io/badge/Anthropic_API-191919?style=for-the-badge&logo=anthropic&logoColor=white" alt="Anthropic API"/>
  <img src="https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white" alt="Zod"/>
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest"/>
  <img src="https://img.shields.io/badge/pgTAP-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgTAP"/>
  <img src="https://img.shields.io/badge/gitleaks-1B1F23?style=for-the-badge&logo=git&logoColor=white" alt="gitleaks"/>
</p>

**How it is built**
- 🔐 **Per-company data isolation** — Access rules in the database (RLS), tested with pgTAP using two companies
- 🔑 **Secrets out of the code** — Keys only on the server, configuration by environment variables, secret scanning before each commit
- 📚 **Documentation first** — Vision, requirements, architecture, security policy and decision log written before the code
- ♻️ **Reuse** — Started from the foundation of [Assistente de Orçamentos](https://github.com/CarlosMendes67/assistente-orcamentos)

---

## 🚀 Links

<table>
  <tr>
    <td align="center" width="50%">
      <a href="https://carlosmendes67.github.io/imperium"><img src="https://img.shields.io/badge/Presentation_page-GitHub_Pages-C2410C?style=for-the-badge&logo=github&logoColor=white" alt="Presentation page"/></a><br/>
      <sub><b>What IMPERIUM does (in Portuguese)</b></sub>
    </td>
    <td align="center" width="50%">
      <a href="https://github.com/CarlosMendes67/assistente-orcamentos"><img src="https://img.shields.io/badge/Related-Assistente_de_Orçamentos-EA580C?style=for-the-badge&logo=github&logoColor=white" alt="Assistente de Orçamentos"/></a><br/>
      <sub><b>The quote app it grew from</b></sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <i>💡 Built by <a href="https://github.com/CarlosMendes67">Carlos Mendes</a> · All screens use fictional data</i>
</p>
