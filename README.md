# Henrique Ricieri

QA Analyst · Test Automation · C#, Python, TypeScript and Cypress

<a href="https://www.linkedin.com/in/henriquericieri"><img src="https://img.shields.io/badge/LinkedIn-in%2Fhenriquericieri-18181b?style=flat-square&labelColor=26262b" alt="LinkedIn"/></a>
<a href="mailto:henriquericieri.dev@gmail.com"><img src="https://img.shields.io/badge/Email-henriquericieri.dev%40gmail.com-18181b?style=flat-square&labelColor=26262b" alt="Email"/></a>

## About

I test the financial module of an ERP at **Atak Sistemas** in Maringá, Brazil. The product runs food industry companies (meat packers, dairies, tanneries), and my area covers accounts payable and receivable, bank reconciliation, cash flow, boleto payment slips, financial reports, and the bank integrations that run over APIs, including Pix, Brazil's instant payment system.

When a payment flow breaks, I check below the screen: I read what the bank actually returned in the integration log, hit the endpoint from **Postman** to isolate the failure, and query **SQL Server** to confirm that the transaction, the balance and the ledger entries match the business rule.

On the automation side, I configure and maintain **GitLab CI** pipelines (scheduled runs, job grouping, environment and database setup, failure artifacts) and **Cypress** suites covering the ERP as it is rewritten screen by screen from ExtJS to Razor Pages on .NET 8. For each migrated screen I verify it behaves like the screen it replaces and retire the obsolete spec so the suite does not carry dead tests.

Before QA I spent a little over a year in support at the same company, reproducing customer-reported defects and isolating the failing business rules. Outside work I build QA tooling in C# and Python, mostly around desktop tools and block-game servers (Hytale Early Access and modded Minecraft).

## Projects

### [LabelForge](https://github.com/HenriqueRicieri/LabelForge)

C# / .NET 10 · Avalonia UI · MIT

Desktop application to design Zebra labels on a canvas and generate ZPL, paired with a live viewer that renders ZPL offline. Supports millimeter rulers, alignment guides, snapping, groups, undo/redo, barcodes, QR/Data Matrix/PDF417, image dithering, a catalog of 797 Zebra media specs, exact-size PNG/PDF export, and printing over TCP 9100 or the Windows spooler. Over 1,000 automated tests run in CI on every push, including a headless E2E harness (`tools/LabelForge.E2E`) that drives the real UI with simulated pointer input, captures screenshots in both themes, and fails builds by exit code.

### [HytaleQA](https://github.com/HenriqueRicieri/HytaleQA)

C# / .NET 10 · Avalonia UI · Python · GitHub Actions · GitLab CI

Static validator, server/client log analyzer, and desktop workbench for Hytale asset packs and servers. Validated against local Hytale Early Access builds: parses 4.26 MB client NLog files in 84 ms, collapses 1,086 real server `SEVERE` entries into 101 clusters with tick-overrun diagnostics, and checks case-sensitive `Common/` paths alongside real `permissions.json`, `ResourceTypeId` recipes, and polymorphic `Container` drop schemas. Includes a headless Avalonia GUI E2E harness, a Python run-over-run diff and HTML trend dashboard, a reusable GitHub Action, and a 2,300+ file CI scale gate.

### [mc-server-qa-harness](https://github.com/HenriqueRicieri/mc-server-qa-harness)

TypeScript · Mineflayer · PaperMC · Docker · GitHub Actions

Automated multiplayer gameplay regression and load testing against a live PaperMC 1.21.4 server in Docker. Resets a deterministic sky arena over RCON and connects simulated players across 7 checks (roster sync, chat broadcast, block placement/digging chunk sync, teleport and disconnect/reconnect state persistence, and permission boundaries), backed by a `FAULT_INJECT=permission` negative CI gate proving the suite fails on real regressions, plus an 8-bot and 40-NPC stress test sampling real `/tps` and `/mspt` metrics in CI.

### [playwright-firefly-iii](https://github.com/HenriqueRicieri/playwright-firefly-iii)

TypeScript · Playwright · Docker · GitHub Actions

End-to-end, API, and accessibility tests for Firefly III running against a pinned Docker instance. Tests arrange data through the API, act through the UI, and assert the stored result to the cent through the API across Chromium, Firefox, and WebKit. Every API response is checked against a Zod schema, each parallel worker registers its own Firefly user to avoid shared-session flakes, and CI supports on-demand repeat runs.

### [cypress-e2e-saucedemo](https://github.com/HenriqueRicieri/cypress-e2e-saucedemo)

JavaScript · Cypress 15 · GitHub Actions

End-to-end suite for SauceDemo (login, inventory, cart, checkout) using Page Objects, a custom `cy.loginAs()` command, fixtures, and GitHub Actions CI with failure screenshots.

## Tools

<div align="center">

![C#](https://img.shields.io/badge/C%23-18181b?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-18181b?style=flat-square)
![Python](https://img.shields.io/badge/Python-18181b?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-18181b?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-18181b?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright-18181b?style=flat-square)
![Cypress](https://img.shields.io/badge/Cypress-18181b?style=flat-square)
![SQL Server](https://img.shields.io/badge/SQL%20Server-18181b?style=flat-square)
![Postman](https://img.shields.io/badge/Postman-18181b?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-18181b?style=flat-square)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-18181b?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-18181b?style=flat-square)

</div>

At work: Cypress, JavaScript, SQL Server, Postman, Git, GitLab CI, testing an ExtJS front end and Razor Pages on .NET 8. Own projects: C#, .NET 10, Avalonia UI, xUnit, Python, Playwright, TypeScript, Mineflayer, Docker, and GitHub Actions.

## Background

- Undergraduate degree in Systems Analysis and Development, UniCesumar (2022 to 2024)
- English at C1 level, certified by the Michigan English Test (MET)

## Stats

<div align="center">
  <img src="https://github-readme-stats-beta-umber.vercel.app/api?username=HenriqueRicieri&show_icons=true&count_private=true&bg_color=111113&border_color=26262b&title_color=efeff1&text_color=a1a1aa&icon_color=d4892a&ring_color=d4892a&border_radius=3" alt="GitHub stats"/>
  <img src="https://github-readme-stats-beta-umber.vercel.app/api/top-langs/?username=HenriqueRicieri&layout=compact&hide=zimpl,powershell,html&size_weight=0.5&count_weight=0.5&bg_color=111113&border_color=26262b&title_color=efeff1&text_color=a1a1aa&border_radius=3" alt="Top languages"/>
  <img src="https://github-readme-streak-stats-ricieri.vercel.app/?user=HenriqueRicieri&theme=dark&background=111113&border=26262b&ring=d4892a&fire=d4892a&currStreakNum=efeff1&sideNums=efeff1&currStreakLabel=d4892a&sideLabels=a1a1aa&dates=71717a&stroke=26262b&border_radius=3" alt="GitHub streak"/>
</div>
