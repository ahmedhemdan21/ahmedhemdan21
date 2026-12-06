<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Ahmed Hemdan — Technical Lead · Senior .NET Engineer · SaaS &amp; FinTech" />

<br />

<a href="https://www.linkedin.com/in/ahmedhemdan21"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:ahmedhemdan211@gmail.com"><img src="https://img.shields.io/badge/Email-6366F1?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

<br />

## About

I build and lead the delivery of **secure, maintainable software**—from backend architecture and integrations to production deployment. I have **8+ years of experience** across financial technology, multi-tenant SaaS, and enterprise applications.

I care about choosing the simplest architecture that will still hold up in production. That's why I favor a well-structured **modular monolith** over premature microservices, and I add complexity only where the domain demands it.

**Currently:** evolving a production-deployed multi-tenant SaaS platform through its pilot phase.

<br />

## GitHub activity

<img src="./assets/contribution-insights.svg" width="100%" alt="GitHub contribution history: 286 in 2021, 1,099 in 2022, 1,364 in 2023, 792 in 2024, 2,283 in 2025, and 5,025 in 2026 year-to-date. Total since 2021: 10,849." />

<sub>Snapshot as of December 6, 2026, based on my recorded GitHub profile counts. Excludes Azure DevOps and other platforms. Contribution volume measures activity, not code quality.</sub>

Most of my professional work lives in private repositories. The native contribution graph below provides the ongoing activity view without exposing proprietary code.

<br />

## Tech stack

<table>
  <tr>
    <td width="170"><b>Backend</b></td>
    <td><img src="https://skillicons.dev/icons?i=dotnet,cs,postgres,redis&theme=dark" height="44" alt=".NET, C#, PostgreSQL, Redis" /></td>
  </tr>
  <tr>
    <td><b>Frontend &amp; mobile</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,nextjs,ts,tailwind&theme=dark" height="44" alt="React, Next.js, React Native, TypeScript, Tailwind CSS" /></td>
  </tr>
  <tr>
    <td><b>Cloud &amp; DevOps</b></td>
    <td><img src="https://skillicons.dev/icons?i=azure,docker,linux,githubactions,cloudflare&theme=dark" height="44" alt="Azure, Docker, Linux, GitHub Actions, Cloudflare" /></td>
  </tr>
</table>

<sub>Also: ASP.NET Core · EF Core · Marten · WolverineFx · Carter · SQL Server · OpenID Connect · Turborepo · shadcn/ui · React Native + Expo · Azure OpenAI · Azure AI Speech</sub>

<br />

## Engineering principles

| Area | Approach |
|---|---|
| **Architecture** | Start with a modular monolith; enforce module boundaries and explicit contracts so services can be extracted when justified. |
| **Multi-tenancy** | Support shared and dedicated tenant databases within a hybrid deployment model, balancing isolation, cost, and operational needs. |
| **Security** | Design for authorization, tenant data isolation, and secure transaction workflows from the outset. |
| **Quality** | Use architecture tests, unit and integration tests, and code reviews to protect maintainability. |
| **Scalability** | Measure bottlenecks and introduce distributed infrastructure when business requirements justify it. |
| **Leadership** | Stay hands-on while mentoring developers, shaping technical decisions, and owning delivery. |

## AI-assisted engineering

I use AI as part of a disciplined software engineering workflow, not as a replacement for engineering judgment.

<img src="./assets/engineering-workflow.svg" width="100%" alt="Four stages of AI-assisted engineering: specify, design, implement, validate, with human accountability throughout." />

- **Specification-driven development:** establish requirements, acceptance criteria, and project-wide engineering standards before implementation.
- **Architecture decisions:** document trade-offs through ADRs and review decisions with the team.
- **Development and review:** use tools such as Claude Code, GitHub Copilot, Codex, and GitHub Spec Kit for implementation, exploration, and automated review.
- **Quality and ownership:** validate generated changes through testing, code review, and human oversight.
- **Team enablement:** introduce repeatable workflows, mentor developers, and share effective AI-assisted engineering practices.

<br />

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏗️ <a href="https://primeready.net">Prime Ready</a></h3>
      <p><img src="https://img.shields.io/badge/Multi--tenant%20SaaS-6366F1?style=flat-square" alt="Multi-tenant SaaS" /> <img src="https://img.shields.io/badge/B2C%20%26%20B2B%20commerce-334155?style=flat-square" alt="B2C &amp; B2B commerce" /> <img src="https://img.shields.io/badge/Production%20pilot-10B981?style=flat-square" alt="Production pilot" /></p>
      <p>Independently architected, developed, and deployed a multi-tenant commerce platform for B2C and B2B businesses.</p>
      <ul>
        <li>Modular monolith backend with CQRS and event-driven modules</li>
        <li>Next.js storefront and React admin built on shared, themeable UI packages</li>
        <li>Per-tenant branding, RTL and multi-language support</li>
        <li>Self-service custom domains with automated TLS</li>
        <li>Drag-and-drop form builder and AI-assisted marketing tools</li>
        <li>Subscriptions, authentication, and CI/CD</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>💳 FinTech &amp; payment systems</h3>
      <p><img src="https://img.shields.io/badge/FinTech-A855F7?style=flat-square" alt="FinTech" /> <img src="https://img.shields.io/badge/Mobile%20payments-334155?style=flat-square" alt="Mobile payments" /> <img src="https://img.shields.io/badge/Production-0EA5E9?style=flat-square" alt="Production" /></p>
      <p>Hands-on technical leadership and backend engineering for production financial applications.</p>
      <ul>
        <li>Payment and wallet integrations with partner systems</li>
        <li>Transaction workflows</li>
        <li>Mobile FinTech delivered against payment-industry and regulatory requirements</li>
        <li>Secure service delivery</li>
      </ul>
      <p><sub>Proprietary source code is not public.</sub></p>
    </td>
  </tr>
</table>

<br />

## Architecture spotlight — Prime Ready

A high-level illustration of the platform's architectural approach. The logical capabilities shown below are illustrative, not an exact inventory of production modules.

<img src="./assets/prime-ready-architecture.svg" width="100%" alt="Logical Prime Ready architecture: Next.js and React connect to a .NET modular monolith with CQRS and architecture tests, then tenant resolution routes access to shared or dedicated tenant databases." />

**Design decisions:** clear module boundaries, architecture tests to guard against unintended cross-module dependencies, and a hybrid tenancy model that allows shared and dedicated databases to coexist behind the same application. The architecture is designed to support selective service extraction when scale or operational requirements justify it.

<br />

## How I work

> **Clear requirements · Maintainable architecture · Tests · Thoughtful code reviews · Reliable delivery**
>
> I use AI-assisted development tools when useful, while remaining accountable for engineering decisions and quality.

<br />

## Professional focus

Backend engineering and API integrations · SaaS architecture and multi-tenancy · Application modernization · Technical leadership and architecture consulting · AI-assisted software delivery

<img src="./assets/footer.svg" width="100%" alt="" />
