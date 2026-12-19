# Hi, I'm Dawid 👋

[About me](#about-me) · [Goals](#where-i-want-to-grow) · [Projects](#selected-projects) · [Certifications](#microsoft-certifications)

## About me

I'm a software engineer interested in backend development, distributed systems, and how AI fits into everyday work.

I'm especially curious about what happens when software gets something wrong. A developer debugging a failed transaction and a person reviewing an AI agent's work both need a way to retrace the steps that led to the result.

## Where I want to grow

I want to take more responsibility for how a service behaves after it goes live. That means getting better at tracing failures across services, finding performance bottlenecks, and understanding what happens to data when only part of an operation succeeds.

I'm also interested in where automation makes sense. My goal is to build tools that handle routine work while giving people a clear view of what will change before they approve an important action.

## Selected projects

### [AnomalyGuard](https://github.com/cybulskydavid/AnomalyGuard)

What happens if a service saves a transaction but fails to notify the next service?

AnomalyGuard processes simulated financial transactions and flags unusual activity using a set of rules. It uses a transactional outbox to keep track of events waiting to be sent. OpenTelemetry traces show how a transaction moves between .NET and Python services.

### [Linear MCP Gateway](https://github.com/cybulskydavid/linear-mcp-gateway)

Which actions should an AI agent be allowed to take in Linear on its own?

The gateway lets a person review and approve an agent's proposed actions. An audit trail makes it possible to look back at what the agent requested and what actually ran.

### [VisionGuard](https://github.com/cybulskydavid/vision-guard)

Can a small, deliberately chosen change to a query image alter which images a search engine returns?

VisionGuard explores this question by testing image retrieval models against adversarial attacks using Python and PyTorch.

### [RLflow](https://github.com/cybulskydavid/RLflow)

How do different reinforcement learning algorithms learn to control a walking robot?

RLflow compares custom PyTorch implementations of PPO and SAC in the BipedalWalker-v3 environment, looking at how quickly they learn and how their performance changes during training.

## Microsoft certifications

- [Azure AI Cloud Developer Associate — AI-200](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/896A827D4668EF47?sharingId=BC952DBCB85F27C4)
- [Azure Fundamentals — AZ-900](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/CD0A9E10A5A0F5EB?sharingId=BC952DBCB85F27C4)
- [Azure Data Fundamentals — DP-900](https://learn.microsoft.com/api/credentials/share/en-us/cybulskydavid/816082D5A6CC7CA6?sharingId=BC952DBCB85F27C4)
