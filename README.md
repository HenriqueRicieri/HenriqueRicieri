# Henrique Ricieri

QA Automation & Tooling · Playwright, Cypress, TypeScript, C# and Python

<a href="https://www.linkedin.com/in/henriquericieri"><img src="https://img.shields.io/badge/LinkedIn-in%2Fhenriquericieri-18181b?style=flat-square&labelColor=26262b" alt="LinkedIn"/></a>
<a href="mailto:henriquericieri.dev@gmail.com"><img src="https://img.shields.io/badge/Email-henriquericieri.dev%40gmail.com-18181b?style=flat-square&labelColor=26262b" alt="Email"/></a>

## About

I test the financial module of an ERP and its multi-tenant cloud platform (**Atak Sistemas**, Maringá, Brazil) serving food industry companies (meat packers, dairies, tanneries). My scope covers accounts payable and receivable, bank reconciliation, cash flow, boleto payment slips, user permissions, financial reports, and API bank integrations including Pix (Brazil's instant payment system).

- Investigate failures below the UI: read bank responses in integration logs, isolate requests in **Postman**, and query **SQL Server** to verify transactions, balances, and ledger entries against the business rule.
- Maintain **GitLab CI** pipelines (scheduled runs, job grouping, database setup, failure artifacts) running 17 **Cypress** projects and 2,574 active tests across 319 screens, alongside **Playwright** and **TypeScript** specs on migrated **.NET 8** Razor Pages flows as the ERP moves off ExtJS (roughly 120 migrated screens covered, retiring obsolete specs once replaced).
- Document requirements, acceptance criteria, and data mappings across UI, SQL tables, and bank payloads, and maintain internal **Claude Code** workflows to trace screens through controllers, services, database tables, and tenant permissions.
- Built this domain over more than a year in technical support at the same company before moving into QA, reproducing customer-reported defects and isolating failing financial rules.

Outside work I build QA tooling, desktop utilities, automated test harnesses, and game projects in C#, TypeScript, Python, and Lua, including a cross-platform Android game (Conspiracy Inc.) and local C#/.NET dedicated server bot AI and gameplay systems.

## Projects

### [playwright-firefly-iii](https://github.com/HenriqueRicieri/playwright-firefly-iii)

TypeScript · Playwright · Docker · GitHub Actions

End-to-end, API contract, and accessibility suite for Firefly III running against a pinned Firefly III 6.7.21 + MariaDB 12.3 LTS Docker stack (51 tests: 34 UI, 8 API contract, and 9 unit tests; 110 runs across Chromium, Firefox, and WebKit). Tests arrange state through the REST API, act through the UI, and assert stored balances to the cent through the API. Every response is checked against a Zod schema, each parallel worker registers its own Firefly user to avoid shared-session flakes, an axe baseline guards WCAG 2 A/AA, MariaDB deadlocks retry once with report annotations, and the suite caught an upstream transfer-form crash across Firefly upgrades.

### [LabelForge](https://github.com/HenriqueRicieri/LabelForge)

C# / .NET 10 · Avalonia UI · MIT

Desktop application to design Zebra labels on a canvas and generate ZPL, paired with a live viewer that renders ZPL offline. Supports millimeter rulers, alignment guides, snapping, groups, undo/redo, barcodes, QR/Data Matrix/PDF417, image dithering, a catalog of 797 Zebra media specs, exact-size PNG/PDF export, and printing over TCP 9100 or the Windows spooler. Over 1,000 automated tests run in CI on every push, including a headless E2E harness (`tools/LabelForge.E2E`) that drives the real UI with simulated pointer input, captures screenshots in both themes, and fails builds by exit code.

### [HytaleQA](https://github.com/HenriqueRicieri/HytaleQA)

C# / .NET 10 · Avalonia UI · Python · GitHub Actions · GitLab CI

Static validator, server/client log analyzer, and desktop workbench for Hytale asset packs and servers. Validated against local Hytale Early Access builds: parses 4.26 MB client NLog files in 84 ms, collapses 1,086 real server `SEVERE` entries into 101 clusters with tick-overrun diagnostics, and checks case-sensitive `Common/` paths alongside real `permissions.json`, `ResourceTypeId` recipes, and polymorphic `Container` drop schemas. Includes a headless Avalonia GUI E2E harness, a Python run-over-run diff and HTML trend dashboard, a reusable GitHub Action, and a 2,300+ file CI scale gate.

### [mc-server-qa-harness](https://github.com/HenriqueRicieri/mc-server-qa-harness)

TypeScript · Mineflayer · PaperMC · Docker · GitHub Actions

Automated multiplayer gameplay regression and load testing against a live PaperMC 1.21.4 server in Docker. Resets a deterministic sky arena over RCON and connects simulated players across 7 checks (roster sync, chat broadcast, block placement/digging chunk sync, teleport and disconnect/reconnect state persistence, and permission boundaries), backed by a `FAULT_INJECT=permission` negative CI gate proving the suite fails on real regressions, plus an 8-bot and 40-NPC stress test sampling real `/tps` and `/mspt` metrics in CI.

### [Conspiracy Inc.](https://github.com/HenriqueRicieri/conspiracy-inc-releases)

TypeScript · Three.js · Capacitor 8 (Android) · Vitest · Cloudflare Workers

Cross-platform mobile and web game heading to Google Play, with 15 signed Android release builds up to `v1.10.0` (Android 16 ready). Features localization across 6 languages (EN, PT-BR, ES, FR, DE, IT), virtual currency/shop economy, card-album collection, rewarded ads (AdMob), Google Play Billing with server-side receipt verification on Cloudflare Workers, cloud-save sync, and 3 graphics/battery quality tiers. Backed by 650+ automated Vitest tests covering gameplay simulation, economy balance, ad and purchase flows, localization, and adversarial persistence recovery.

## Tools

<div align="center">

![Playwright](https://img.shields.io/badge/Playwright-18181b?style=flat-square)
![Cypress](https://img.shields.io/badge/Cypress-18181b?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-18181b?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-18181b?style=flat-square)
![C#](https://img.shields.io/badge/C%23-18181b?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-18181b?style=flat-square)
![Python](https://img.shields.io/badge/Python-18181b?style=flat-square)
![SQL Server](https://img.shields.io/badge/SQL%20Server-18181b?style=flat-square)
![Postman](https://img.shields.io/badge/Postman-18181b?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-18181b?style=flat-square)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-18181b?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-18181b?style=flat-square)

</div>

At work: Cypress, Playwright, TypeScript, JavaScript, SQL Server, Postman, Git, GitLab CI, testing an ExtJS front end and Razor Pages on .NET 8. Own projects: C#, .NET 10, Avalonia UI, xUnit, Vitest, Capacitor (Android), Python, Lua, Mineflayer, Docker, and GitHub Actions.

## Background

- Undergraduate degree in Systems Analysis and Development, UniCesumar (2022 to 2024)
- English at C2 level, certified by Cambridge C2 Proficiency (CPE, Grade B, score 216/230)
- Based in Brazil (UTC-3), available for US and European remote overlap

## Stats

<div align="center">
  <img src="https://github-readme-stats-beta-umber.vercel.app/api/top-langs/?username=HenriqueRicieri&layout=compact&hide=zimpl,powershell,html&size_weight=0.5&count_weight=0.5&bg_color=111113&border_color=26262b&title_color=efeff1&text_color=a1a1aa&border_radius=3" alt="Top languages"/>
  <img src="https://github-readme-streak-stats-ricieri.vercel.app/?user=HenriqueRicieri&theme=dark&background=111113&border=26262b&ring=d4892a&fire=d4892a&currStreakNum=efeff1&sideNums=efeff1&currStreakLabel=d4892a&sideLabels=a1a1aa&dates=71717a&stroke=26262b&border_radius=3" alt="GitHub streak"/>
</div>
