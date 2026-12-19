<p align="center">
  <a href="https://cybulskydavid.github.io/">Website</a> &ensp;
  <a href="#about-me">About</a> &ensp;
  <a href="#experience">Experience</a> &ensp;
  <a href="#selected-projects">Projects</a> &ensp;
  <a href="#how-i-like-to-work">Work&nbsp;style</a> &ensp;
  <a href="#where-im-headed">Goals</a> &ensp;
  <a href="#microsoft-certifications">Certifications</a> &ensp;
  <a href="#lets-work-together">Contact</a>
</p>

<h1>
  <a href="https://cybulskydavid.github.io/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-dark.png">
      <img src="./assets/profile-light.png" width="100%" alt="Dawid Cybulski — Software Engineer | .NET, Python, Azure &amp; Applied AI">
    </picture>
  </a>
</h1>

## About me

I'm Dawid, a software engineer at AXA IT Solutions. I work on customer service applications, from building new features to investigating incidents in production. My own projects explore distributed systems and applied AI.

I'm open to **backend engineering roles, consulting, and startup collaborations**. I'm especially interested in building products that can serve millions of people worldwide. [Get in touch](#lets-work-together).

## Experience

`CURRENT / SOFTWARE ENGINEERING`

### AXA IT Solutions · Customer Service

I build features and integrate external APIs across applications running on .NET 8, .NET 10, and .NET Framework. I work independently and involve architects when a change affects the wider system. I write unit tests with xUnit for every new feature I implement.

I also resolve production incidents. My day-to-day tools include Elasticsearch, Dynatrace, and Azure Application Insights. On Azure, I also use App Service, App Configuration, and Key Vault.

`.NET` `xUnit` `Angular 22` `SQL Server` `Azure`

---

`PREVIOUS / DATA ENGINEERING`

### Bosch · Data warehousing

I was part of an international team of five that built a data warehouse. We ingested external data in batches and continuous streams, then used a medallion architecture to turn raw records in a data lake into curated tables in the warehouse.

`Microsoft Fabric` `.NET 6` `Azure`

## Selected projects

`01 / DISTRIBUTED SYSTEMS`

### [AnomalyGuard](https://github.com/cybulskydavid/AnomalyGuard)

A .NET API saves a simulated transaction and its analysis request in a single database transaction. If the service crashes before publishing the request, the outbox keeps it available for delivery. A Python worker checks the transaction against predefined rules.

![Analysis request flow from the .NET API through the transactional outbox and Dapr Pub/Sub to the Python worker](./assets/analysis.svg)

`.NET` `Python` `PostgreSQL` `Dapr` `Redis Streams`

---

`02 / APPLIED AI`

### [Linear MCP Gateway](https://github.com/cybulskydavid/linear-mcp-gateway)

An AI agent proposes a Linear issue. A person reviews the exact text before the gateway can create it. The audit trail records the request, the decision, and the outcome.

![An agent submits a proposal to the MCP gateway. A person must approve it before the gateway creates the Linear issue.](./assets/approval.svg)

`Python` `FastAPI` `PostgreSQL` `MCP` `OpenID Connect`

---

`03 / COMPUTER VISION`

### [VisionGuard](https://github.com/cybulskydavid/vision-guard)

VisionGuard tests how small, deliberate changes to a query image affect the images a retrieval model returns.

`Python` `PyTorch`

---

`04 / REINFORCEMENT LEARNING`

### [RLflow](https://github.com/cybulskydavid/RLflow)

RLflow trains a simulated robot to walk. I compare how quickly two reinforcement learning algorithms, PPO and SAC, learn the task and how stable their performance is over time.

`Python` `PyTorch` `Gymnasium` `BipedalWalker-v3`

## How I like to work

I like small, international teams where we can talk directly to customers, test an idea quickly, and decide what to change ourselves. I'm as comfortable digging into a slow API as I am talking through the problem with the person who reported it.

I value teams that use AI to test ideas and catch mistakes early, and that put as much care into internal tools as they do into customer features.

## Where I'm headed

**Now** · I'm studying system design and asynchronous programming in .NET and Python. I'm particularly interested in what happens to memory usage, threads, and database connections as more requests arrive at once.

**Next** · I plan to study algorithms and data structures in depth and write about what I learn [on my website](https://cybulskydavid.github.io/).

**Long term** · I want to lead the technical direction of a product as an engineer, architect, or engineering manager. I want to make those decisions together with the team, informed by customer feedback and business goals.

## Microsoft certifications

| Certification | Credential |
| --- | --- |
| Azure AI Cloud Developer Associate | [AI-200](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/896A827D4668EF47?sharingId=BC952DBCB85F27C4) |
| Azure Fundamentals | [AZ-900](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/CD0A9E10A5A0F5EB?sharingId=BC952DBCB85F27C4) |
| Azure Data Fundamentals | [DP-900](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/816082D5A6CC7CA6?sharingId=BC952DBCB85F27C4) |

## Let's work together

If you're hiring a backend engineer, planning an integration, or exploring how AI could help your team, I'd like to hear about the problem you're working on.

[Message me on LinkedIn](https://www.linkedin.com/in/dawidcybulski) &emsp; [Visit my website](https://cybulskydavid.github.io/)
