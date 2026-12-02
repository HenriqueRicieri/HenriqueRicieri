# Henrique Ricieri

QA Analyst · Test Automation · C#, Python, TypeScript and Cypress

<a href="https://www.linkedin.com/in/henriquericieri"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:henriquericieri.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

## About

I test the financial module of an ERP at **Atak Sistemas** in Maringá, Brazil. The product runs food industry companies (meat packers, dairies, tanneries), and my area covers accounts payable and receivable, bank reconciliation, cash flow, boleto payment slips, financial reports, and the bank integrations that run over APIs, including Pix, Brazil's instant payment system.

When a payment flow breaks, I check below the screen: I read what the bank actually returned in the integration log, hit the endpoint from **Postman** to isolate the failure, and query **SQL Server** to confirm that the transaction, the balance and the ledger entries match the business rule.

On the automation side, I configure and maintain **GitLab CI** pipelines (scheduled runs, job grouping, environment and database setup, failure artifacts) and **Cypress** suites covering the ERP as it is rewritten screen by screen from ExtJS to Razor Pages on .NET 8. For each migrated screen I verify it behaves like the screen it replaces and retire the obsolete spec so the suite does not carry dead tests.

Before QA I spent a little over a year in support at the same company, reproducing customer-reported defects and isolating the failing business rules. Outside work I build QA tooling in C# and Python, mostly around desktop tools and block-game servers (Hytale Early Access and modded Minecraft).

## Projects

### [HytaleQA](https://github.com/HenriqueRicieri/HytaleQA)

C# / .NET 10 · Avalonia UI · Python · GitHub Actions · GitLab CI

Static validator, dedicated server log analyzer, and desktop workbench for Hytale asset packs and server configs. Checks `manifest.json`, `Server/` JSON cross-references, case-sensitive `Common/` paths (catching Linux server failures on Windows), PNG/OGG headers, and world save settings. Parses plain or gzipped `latest.log` files into deduplicated error clusters and Markdown bug reports, includes a headless Avalonia GUI E2E harness, a Python run-over-run diff and HTML trend dashboard, a reusable GitHub Action, and a 2,300+ file CI scale gate.

### [mc-server-qa-harness](https://github.com/HenriqueRicieri/mc-server-qa-harness)

TypeScript · Mineflayer · PaperMC · Docker · GitHub Actions

Automated multiplayer gameplay regression and load testing against a live PaperMC 1.21.4 server in Docker. Resets a flat sky arena over RCON, connects simulated players to verify roster sync, chat broadcast, block placement/digging chunk sync, inventory persistence across teleports, and permission boundaries, then runs an 8-bot plus 40-NPC stress test sampling real `/tps` and `/mspt` metrics in CI.

### [LabelForge](https://github.com/HenriqueRicieri/LabelForge)

C# / .NET 10 · Avalonia UI · MIT

Desktop application to design Zebra labels on a canvas and generate ZPL, paired with a live viewer that renders ZPL offline. Supports millimeter rulers, alignment guides, snapping, groups, undo/redo, barcodes, QR/Data Matrix/PDF417, image dithering, a catalog of 797 Zebra media specs, exact-size PNG/PDF export, and printing over TCP 9100 or the Windows spooler. Over 1,000 automated tests run in CI on every push, including a headless E2E harness (`tools/LabelForge.E2E`) that drives the real UI with simulated pointer input, captures screenshots in both themes, and fails builds by exit code.

### [playwright-firefly-iii](https://github.com/HenriqueRicieri/playwright-firefly-iii)

TypeScript · Playwright · Docker · GitHub Actions

End-to-end, API, and accessibility tests for Firefly III running against a pinned Docker instance. Tests arrange data through the API, act through the UI, and assert the stored result to the cent through the API across Chromium, Firefox, and WebKit. Every API response is checked against a Zod schema, each parallel worker registers its own Firefly user to avoid shared-session flakes, and CI supports on-demand repeat runs.

### [cypress-e2e-saucedemo](https://github.com/HenriqueRicieri/cypress-e2e-saucedemo)

JavaScript · Cypress 15 · GitHub Actions

End-to-end suite for SauceDemo (login, inventory, cart, checkout) using Page Objects, a custom `cy.loginAs()` command, fixtures, and GitHub Actions CI with failure screenshots.

## Tools

<div align="center">

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-69D3A7?style=for-the-badge&logo=cypress&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

At work: Cypress, JavaScript, SQL Server, Postman, Git, GitLab CI, testing an ExtJS front end and Razor Pages on .NET 8. Own projects: C#, .NET 10, Avalonia UI, xUnit, Python, Playwright, TypeScript, Mineflayer, Docker, and GitHub Actions.

## Background

- Undergraduate degree in Systems Analysis and Development, UniCesumar (2022 to 2024)
- English at C1 level, certified by the Michigan English Test (MET)

## Stats

<div align="center">
  <img src="https://github-readme-stats-beta-umber.vercel.app/api?username=HenriqueRicieri&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img src="https://github-readme-stats-beta-umber.vercel.app/api/top-langs/?username=HenriqueRicieri&layout=compact&theme=tokyonight&hide_border=true&hide=zimpl,powershell&size_weight=0.5&count_weight=0.5" alt="Top languages"/>
</div>

<div align="center">
  <img src="https://github-readme-streak-stats-ricieri.vercel.app/?user=HenriqueRicieri&theme=tokyonight&hide_border=true" alt="Contribution streak"/>
</div>
