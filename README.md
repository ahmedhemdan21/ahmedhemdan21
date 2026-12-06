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

```mermaid
flowchart TD
    A["Next.js · Customer websites"] --> C
    B["React · Admin dashboard"] --> C
    subgraph C[".NET modular monolith"]
        direction TB
        M["Domain modules · CQRS · Explicit contracts"]
        N["Architecture tests · Module boundary enforcement"]
        N -. verifies .-> M
    end
    C --> T["Tenant resolution and data access"]
    T --> S[("Shared tenant database")]
    T --> D[("Dedicated tenant databases")]
    classDef front fill:#e0e7ff,stroke:#6366f1,color:#312e81
    classDef core fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    classDef data fill:#d1fae5,stroke:#10b981,color:#064e3b
    class A,B front
    class M,N,T core
    class S,D data
```

**Design decisions:** clear module boundaries, architecture tests to guard against unintended cross-module dependencies, and a hybrid tenancy model that allows shared and dedicated databases to coexist behind the same application. The architecture is designed to support selective service extraction when scale or operational requirements justify it.

<br />

## How I work

> **Clear requirements · Maintainable architecture · Tests · Thoughtful code reviews · Reliable delivery**
>
> I use AI-assisted development tools when useful, while remaining accountable for engineering decisions and quality.

<br />

## Professional focus

Backend engineering and API integrations · SaaS architecture and multi-tenancy · Application modernization · Technical leadership and architecture consulting · AI-assisted software delivery

## GitHub activity

<div align="center">

| GitHub member since | Professional experience | 2026 contributions (YTD) | Contributions since 2021 |
| :---: | :---: | :---: | :---: |
| **2014** | **8+ years** | **5,025** | **10,849** |

</div>

| Year | GitHub contributions |
| --- | ---: |
| 2021 | 286 |
| 2022 | 1,099 |
| 2023 | 1,364 |
| 2024 | 792 |
| 2025 | 2,283 |
| 2026 (YTD) | 5,025 |

*Contribution snapshot as of December 6, 2026, based on my recorded GitHub profile counts. These figures exclude Azure DevOps and other platforms; contribution volume measures activity, not code quality.*

Most of my professional work lives in private repositories. GitHub's native contribution graph provides the ongoing activity view without revealing proprietary source code.

<br />

<img src="./assets/footer.svg" width="100%" alt="" />
