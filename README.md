# Skill Forge

**Personalized onboarding for manufacturing employees**

## Executive summary

New operators need to learn site procedures and build confidence before working independently. Skill Forge gives them a training workspace where they can ask questions, practice with quizzes and track their own progress. The assistant can look up relevant passages from indexed training material and adjust explanations to the learner’s language preference and experience level.

**Verified engineering result:** The local retrieval check found the expected first source in **4 of 4** scripted queries. The historical staging-to-production workflow also completed both deployment jobs. The former public hostname failed HTTPS certificate validation on **December 7, 2026**. See the [two-minute local demo](docs/DEMO.md).

## Problem and intended users

Small and midsize manufacturing teams often rely on written procedures and repeated one-to-one explanations. New hires may need a different level of detail, and training leads need a consistent way to reinforce the same material across shifts.

- **New operators** can ask a follow-up question about a training module in their preferred language and practice with a scored quiz.
- **Cross-training employees** can use modules such as Machine Setup and Quality Control to review terminology before a supervised session.
- **Training leads** can prepare source material for ingestion and use the module and quiz flow in guided onboarding. The analytics screen shows the signed-in learner’s own results and progress.

## Evaluation

| Engineering check | Result | Conditions |
| --- | --- | --- |
| Retrieval | **4/4** expected sources ranked first | Four scripted queries against four training snippets, using an in-memory index and hash embeddings. The blocking CI threshold is 3/4 with at least four cases. |
| AI guardrails | **1/1** sanitization fixture and **2/2** moderation examples passed | One crafted context fixture and one safe plus one unsafe output example. |
| Backend tests | **24/24** tests across five suites passed | Local run covering API, chat, resilience, safety and vector-store behavior. |
| Delivery | **2/2** deployment jobs passed in the cited run | Historical GitHub Actions run on March 2, 2026, covering staging and production. |

The AI checks cover fixed fixtures. They measure source ranking and rule behavior in those cases. Learner outcomes, hosted model quality and production reliability require their own evidence. [Evaluation setup](docs/EVALUATION.md) · [Historical deployment run](https://github.com/jasonjlcl/Skill-Forge-/actions/runs/22578711484)

## How it works

```mermaid
flowchart LR
    Worker["Employee"] --> Web["React app: chat, quizzes and progress"]
    Web --> Edge["NGINX in container deployments"]
    Edge --> API["Express API"]
    API --> Content[("ChromaDB training index")]
    API --> AI["Gemini or OpenAI when configured; local fallback"]
    API --> Progress[("PostgreSQL accounts and learning progress")]
    API --> Signals["Logs, traces and metrics"]
    API -->|"Streamed answer and source details"| Web
```

The API looks for material from the current module, screens the retrieved text and passes relevant excerpts to the model. This pattern is called **retrieval-augmented generation (RAG)**. Chat returns source details and streams the answer to the browser. Quiz responses update scores and module progress. Local development can run with memory-backed stores and deterministic responses.

## Engineering choices and trade-offs

| Choice | Why it matters |
| --- | --- |
| React and Express | Separates the employee experience from authentication, retrieval and reporting. Server-sent events deliver incremental updates over HTTP and require proxy buffering and idle connections to be handled deliberately. |
| PostgreSQL and ChromaDB | PostgreSQL stores learner records and pending chat requests. ChromaDB searches training excerpts. Two services add operating overhead. Low-cost hash embeddings trade semantic matching quality for predictable spend. |
| Model resilience and AI safety | Timeouts, bounded retries and circuit breakers limit disruption during provider problems. Provider fallback depends on configuration, and local responses keep the workflow available with more limited output. Context and output rules add protection and require broader testing as training content grows. |
| Security and delivery | Cookie sessions, protections against forged requests, rate limits, login lockout, and data export and deletion endpoints support the account lifecycle. GitHub Actions defines code, secret and image scans, staged delivery, post-deploy smoke tests and a production rollback path. Deployment scripts support Docker Compose on a Linux VM, including Google Compute Engine. |
| Observability | Request IDs, structured logs and OpenTelemetry instrumentation cover request and provider latency, errors and stream progress. Exporting telemetry and applying cloud alerts depend on the runtime profile. |

## Individual contributions

- **Academic team project.** The original NUS BTech project credited Jason Lim, Syafiq, Desiree, Bushra, Gerard and Afiq. The onboarding prototype is shared team work.
- **Subsequent enhancements.** Commits recorded under `jasonjlcl` document work on [cookie and session controls](https://github.com/jasonjlcl/Skill-Forge-/commit/8b6cfda), [retrieval and output guardrails](https://github.com/jasonjlcl/Skill-Forge-/commit/9b991db), [CI/CD security gates](https://github.com/jasonjlcl/Skill-Forge-/commit/174d46e), and [streaming and observability](https://github.com/jasonjlcl/Skill-Forge-/commit/46d01e7).
- **Confirm before publication.** Jason’s specific responsibilities in the academic team, and whether the later enhancements involved collaborators or shared ownership.

## Demo

[Two-minute walkthrough and local screenshots](docs/DEMO.md)

## Engineering documentation

[Architecture](Architecture.md) · [Configuration and local development](docs/CONFIGURATION.md) · [Deployment and operations](docs/DEPLOYMENT.md) · [API reference](docs/API.md) · [Evaluation evidence](docs/EVALUATION.md) · [License](LICENSE)
