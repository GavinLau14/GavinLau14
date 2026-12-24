# Hi, I'm Gavin Lau.

**Computer Science @ Guangdong University of Technology**  
Java Backend · AI Agent Engineering

<p>
  <a href="https://github.com/tandpfun/skill-icons">
    <img src="https://skillicons.dev/icons?i=java,spring,mysql,redis,python,vue,react,docker,git&amp;theme=light&amp;perline=9" alt="Java, Spring, MySQL, Redis, Python, Vue, React, Docker and Git" />
  </a>
</p>

## Selected projects

### RehaMind · Sports rehabilitation

*Huawei ICT Competition · Team project · Synthetic demo data*

RehaMind turns an injury description into a structured record and tracks recovery through follow-ups. The demo below holds the pain score constant and changes one variable — whether movement felt easier or harder after training.

![RehaMind follow-up comparison with a mobile training preview](https://raw.githubusercontent.com/GavinLau14/GavinLau14/main/assets/rehamind-follow-up.png)

<details>
<summary>Architecture · How the agent and the rules engine work together</summary>

```mermaid
flowchart TD
    UI[React app] --> API[Spring Boot]
    API --> AI[Python gateway and Nexent]
    AI -->|Candidate facts| API
    AI -->|Retrieve evidence| DB[(ChromaDB)]
    API --> Rules[Triage rules]
    Rules --> Store[(MySQL)]
    API -->|Approved plans| Store
```

Nexent extracts candidate facts and their sources. Spring Boot applies the triage rules and checks permissions. The MCP tool can only read the assessment tied to the current message and case. A designated reviewer must approve a plan before it takes effect.

</details>

### ProcureGuard · Procurement reconciliation

*Java backend · Demo orders and receipts*

ProcureGuard matches purchase orders against deliveries across multiple shipments. In the example below, one order is ten units short, another has two extra units, and a receipt has no matching order.

![ProcureGuard comparing ordered and received quantities for seven demo rows](https://raw.githubusercontent.com/GavinLau14/GavinLau14/main/assets/procureguard-results.png)

<details>
<summary>Architecture · How imports, reconciliation and review work</summary>

```mermaid
flowchart TD
    UI[Vue workbench] --> API[Spring Boot]
    API --> CSV[CSV validation]
    CSV --> Write[Transactional import]
    Write --> DB[(MySQL)]
    API --> Rules[Reconciliation rules]
    Rules --> DB
    API --> Review[Review and audit history]
    Review --> DB
    API -.-> Explain[Optional AI explanation]
    Explain -.-> Cache[(Redis cache)]
```

The service parses CSV files before opening a write transaction. It skips identical records and flags conflicting data for the same business key. MyBatis writes each batch and its revision together. Reviewers resolve discrepancies, and the system records their decisions.

</details>

## What I'm working on

- **AI engineering:** agent orchestration, RAG evaluation, tool calling and observability.
- **Backend engineering:** concurrency, transaction consistency, API design and integration testing.
- **Engineering practice:** [Experimental lab roadmap](https://github.com/GavinLau14/GavinLau14/blob/main/docs/engineering-lab-roadmap.md).

## Education & recognition

- Undergraduate in Computer Science and Technology, Guangdong University of Technology.
- Provincial Second Prize, Computer Design Competition.
- Huawei ICT Competition project team member.

<sub>Technology icons by <a href="https://github.com/tandpfun/skill-icons">Skill Icons</a>.</sub>
