# Chat with a local model using Ollama

Turn the [quickstart](quickstart.md) into a two-agent workspace. Keep
`demo-agent` for connectivity checks and use `local-assistant` for
model-generated replies. Both appear in **Workloads**.

![The demo and local assistant registered side by side](assets/workloads.png)

## 1. Check the host

This example uses Linux with Docker Engine, Bash, Python 3, Git and Ollama
on the same machine. Start MoiraWeave with `moira up` and leave it running.
Run `ollama serve` in a separate terminal if Ollama is stopped. Keep its API
on `127.0.0.1:11434`.

```bash
ollama list
```

Choose an installed local chat model by its exact tag. The example uses
`gemma4:12b`. If it is missing, choose a model that fits your hardware or
download the example with `ollama pull gemma4:12b`.

## 2. Start the chat adapter

Clone the runtime repository beside your workspace. Adjust the paths if
you used another directory in the quickstart.

```bash
git clone https://github.com/moiraweave-labs/moiraweave.git
cd my-moiraweave-workspace
MODEL=gemma4:12b ../moiraweave/examples/workloads/ollama/start.sh
```

Leave this terminal open. The script creates the workspace manifest and
starts a Python adapter on the Docker bridge. The worker sends messages to
the adapter over HTTP. The adapter sends them to the local model.

!!! warning "For local testing"
    Use a trusted, single-user host. The adapter filters client IPs and
    has no authentication or TLS. Keep port 18765 private. The assistant
    only receives chat messages. It cannot inspect your machine or run commands.

## 3. Register and test

In a second terminal, enter the same workspace. Registration refreshes
deployment records for all local manifests.

```bash
moira deploy local --register
moira workload status local-assistant
moira agent chat local-assistant "Our batch had 120 completed jobs, 3 failed and 2 running. How many in total?" --watch
```

Look for `healthy` in the status output. Open
[Agents](http://localhost:3000/agents?agent=local-assistant) and select the
same session. Ask “What percentage failed?” A correct answer is 2.4% of
125 jobs. Choose **Inspect** under a response to trace that turn.

![The local assistant uses the previous turn to calculate the failure rate](assets/conversation.png)

## What is retained

The adapter keeps up to six turns per session in memory for 32 recent
sessions. Restarting it clears this context. MoiraWeave retains the
conversation and run history in Postgres. Start a new session to test
without prior context.

## Troubleshooting

| Symptom | Action |
| --- | --- |
| Workload status is unknown | Run `moira deploy local --register` from the workspace. |
| Health check fails | Check the model tag with `ollama list` and confirm both processes are running. |
| Docker recreated the worker or gateway | Restart the adapter to refresh the allowed IPs. Check the generated manifest if the bridge changed. |
| A second request returns 503 | Wait for the active turn to finish. This example handles one generation at a time. |

Stop the adapter with Ctrl+C. If you started Ollama for the trial, use `ollama stop gemma4:12b` with your model tag, then stop the foreground server with Ctrl+C. Run `moira down` in the workspace. See the [adapter source and manifest](https://github.com/moiraweave-labs/moiraweave/tree/main/examples/workloads/ollama) for the HTTP contract.
