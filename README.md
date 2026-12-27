# Alexander Petrosyan

**Senior Backend Engineer & AI Agent Engineer** · Saint Petersburg

[Portfolio](https://modernpacifist.dev/en/) · [Résumé (PDF)](https://modernpacifist.dev/cv-en.pdf) · [Резюме на русском](https://modernpacifist.dev/ru/) · [Telegram](https://t.me/modernpacifist) · [Email](mailto:modernpacifist@gmail.com)

I build event-driven backends in Go and Python and develop tools for engineers and AI agents. My current focus is giving coding agents a way to verify their work, from running a single API scenario to checking a merge against both source branches.

## What I’m building

- **Harness Automaton** — A framework for coordinating coding and QA agents. Specialized skills guide each agent through a task, from checking requirements to running tests in Docker via MCP. A Python scheduler resumes interrupted audits.
- **Integration Test Framework** — A Go CLI that turns OpenAPI 3.0 and 3.1 specs into executable YAML tests. It creates prerequisite resources, passes IDs between requests, validates responses against JSON Schema, and replays scenarios locally or in CI.
- **[Closure Table](https://github.com/modernpacifist/closure-table)** — A Go library for trees and directed acyclic graphs (DAGs) in PostgreSQL, MySQL, and SQLite. It stores direct edges and indexes ancestor–descendant pairs so applications can query entire subtrees without recursive SQL.

## Engineering highlights

- **[From issue to merge request](https://modernpacifist.dev/en/#delivery)** — As a tech lead, I built a Python orchestrator that takes issues from a tracker, coordinates implementation and testing, and prepares GitLab merge requests for human review.
- **[RabbitMQ to Kafka](https://modernpacifist.dev/en/#messaging)** — I rewrote producers and consumers across an entire project to use Kafka while preserving the original message routing topology.
- **[Integration testing](https://modernpacifist.dev/en/#python-tests)** — I built a Python testing framework and wrote 900+ scenarios in the first month. The entire backend team adopted the framework.
- **[Automated merge verification](https://modernpacifist.dev/en/#ai)** — I built an agent that compares the merged application with both source branches to detect regressions in API behavior, database schemas, and migrations.
- **[Medical device software](https://github.com/modernpacifist/IEM-verticalizer-controller)** — I designed the control algorithm and wrote the C# software for a medical standing frame.

## Technical expertise

| Area | Technologies and methods |
| --- | --- |
| Languages | Go, Python, SQL, C#, C++, Bash |
| Backend | FastAPI, REST, OpenAPI, domain-driven design, hexagonal architecture |
| AI agents | Multi-agent orchestration, agent harnesses, Codex skills, MCP, Git worktrees |
| Data and messaging | PostgreSQL, MySQL, SQLite, ClickHouse, Redis, Kafka, RabbitMQ |
| Algorithms and databases | Graph traversal, transitive closure, SQL query optimization |
| Developer tools | CLI development, API test generation and replay, Locust |
| Infrastructure | Docker, GitHub Actions, Jenkins, Ansible, Terraform |

## Education and research

**Master’s in Software Engineering** · Ural Federal University, 2025 · Machine Learning Engineering

For my [master’s thesis](https://github.com/modernpacifist/magistracy-diploma/tree/master/notebooks), I worked on binary and multiclass image classification with convolutional neural networks, including EfficientNet and ResNet.

**Bachelor’s in Biotechnical Systems and Technologies** · Saint Petersburg State University of Aerospace Instrumentation, 2022
