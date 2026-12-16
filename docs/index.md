# Run AI workloads on your own infrastructure

MoiraWeave connects agent conversations, pipeline runs and model services
to a shared dashboard. Pick a message to see what the worker ran, when it
finished and which artifacts it produced.

[Start the demo](quickstart.md){ .md-button .md-button--primary }
[Create a model agent](model-agent.md){ .md-button }

![A two-turn conversation with an Ollama model and links to both runs](assets/conversation.png)

## Choose a starting point

| What you want to do | Guide |
| --- | --- |
| Test a local stack without model credentials | [First message and run history](quickstart.md) |
| Ask questions about your files | [Create a model agent](model-agent.md) |
| Automate a follow-up and investigate late runs | [Schedule a message](schedules.md) |
| Use an existing model on a Linux workstation | [Local assistant with Ollama](local-assistant.md) |
| Give the runtime its own tools and workspace | [Deploy Hermes](deploy-hermes.md) |
| Integrate a custom agent | [Agent runtime integrations](agent-runtime-integrations.md) |
| Prepare a deployment for a team | [Security hardening](security-hardening.md) |

## How a run works

The API gateway creates a run and stores its history in Postgres. Redis
delivers work to the worker, which calls the configured runtime. The runtime
owns its model, tools and memory. MoiraWeave tracks the execution and
connects its events and outputs to the original request.

[Core concepts](concepts.md) · [Architecture](architecture.md) · [Agent operations](agent-ops-architecture.md) · [Repository map](repo-structure.md)
