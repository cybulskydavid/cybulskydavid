<p align="center">
  <a href="#about-me">About</a> &ensp;
  <a href="#selected-projects">Projects</a> &ensp;
  <a href="#experience">Experience</a> &ensp;
  <a href="#microsoft-certifications">Certifications</a> &ensp;
  <a href="#engineering-journal">Journal</a> &ensp;
  <a href="#currently-exploring">Learning</a> &ensp;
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

I'm Dawid, a software engineer with **3+ years of experience** at AXA IT Solutions and Bosch Polska. At AXA, I build .NET applications for customer service teams and investigate production incidents.

I have a master's degree in Applied Computer Science from **Warsaw University of Technology**, with a focus on machine learning and data engineering.

I'm open to **backend engineering roles, consulting, and startup collaborations**. [Get in touch](#lets-work-together).

## Selected projects

`01 / DISTRIBUTED SYSTEMS`

### [AnomalyGuard](https://github.com/cybulskydavid/AnomalyGuard)

A .NET API saves a simulated transaction and its analysis request in a single database transaction. If the service crashes before publishing the request, the outbox keeps it available for delivery. A Python worker checks the transaction against predefined rules.

![The .NET API saves the transaction and outbox message in one database transaction. A dispatcher publishes the request through Dapr Pub/Sub to a Python worker.](./assets/analysis.svg)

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

How much can a small change to a photo alter the results of a visual search? VisionGuard extends my master's research into that question.

I compare CLIP and DINO on clean and deliberately altered images. I also test whether compressing the vectors that represent each image makes the rankings more sensitive to those changes. The experiments report Recall@1 and mean average precision across multiple random seeds.

![CLIP or DINO encodes an original image and its altered copy. VisionGuard compares the ranked results for both queries.](./assets/vision.svg)

`Python` `PyTorch` `PyTorch Lightning`

---

`04 / REINFORCEMENT LEARNING`

### [RLflow](https://github.com/cybulskydavid/RLflow)

RLflow trains a simulated robot to walk. I compare how quickly two reinforcement learning algorithms, PPO and SAC, learn the task and how stable their performance is over time.

![A PPO or SAC agent controls four joints of a simulated walker. The simulation returns the next observation and reward to the agent.](./assets/walker.svg)

`Python` `PyTorch` `Gymnasium` `BipedalWalker-v3`

## Engineering focus

- **Backend and cloud** · C#, .NET, ASP.NET Core, SQL Server, PostgreSQL, Azure
- **Distributed systems** · Asynchronous messaging, transactional outbox, Dapr, OpenTelemetry
- **Applied AI** · Agent tools, MCP, human approval workflows, image retrieval with PyTorch

## Experience

`CURRENT / SOFTWARE ENGINEERING`

### AXA IT Solutions · Customer Service

I build features and integrate external APIs across applications running on .NET 8, .NET 10, and .NET Framework. I work independently and involve architects when a change affects the wider system. I write unit tests with xUnit for every new feature I implement.

I use Elasticsearch, Dynatrace, and Azure Application Insights to investigate incidents. I also work with Azure App Service, App Configuration, and Key Vault.

`.NET` `xUnit` `Angular 22` `SQL Server` `Azure`

---

`PREVIOUS / DATA ENGINEERING`

### Bosch · Data warehousing

I was part of an international team of five that built a data warehouse. We ingested external data in batches and continuous streams, then used a medallion architecture to turn raw records in a data lake into curated tables in the warehouse.

`Microsoft Fabric` `.NET 6` `Azure`

## Microsoft certifications

| Certification | Credential |
| --- | --- |
| Azure AI Cloud Developer Associate | [AI-200](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/896A827D4668EF47?sharingId=BC952DBCB85F27C4) |
| Azure Fundamentals | [AZ-900](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/CD0A9E10A5A0F5EB?sharingId=BC952DBCB85F27C4) |
| Azure Data Fundamentals | [DP-900](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/816082D5A6CC7CA6?sharingId=BC952DBCB85F27C4) |

## Engineering Journal

[Engineering Journal](https://cybulskydavid.github.io/) is where I share my projects and the engineering decisions behind them. I'm preparing a series on how language models work, how they request actions through function calls, and how MCP connects them to external tools.

## Currently exploring

- How concurrent requests affect memory, threads, and database connections in .NET and Python
- How distributed systems recover when a service fails halfway through an operation
- How to give AI agents useful tools while keeping people in control of changes

### Currently reading

- **Technical** · *Designing Data-Intensive Applications* by Martin Kleppmann
- **Business** · *The Lean Startup* by Eric Ries

## Let's work together

I like working in small, international teams where I can talk directly to customers and test ideas quickly. I'm as comfortable digging into a slow API as I am talking through the problem with the person who reported it.

If you're hiring a backend engineer, planning an integration, or exploring how AI could help your team, I'd like to hear about the problem you're working on.

[Message me on LinkedIn](https://www.linkedin.com/in/dawidcybulski) &emsp; [Visit my website](https://cybulskydavid.github.io/)
