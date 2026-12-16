# Create a model agent

Start with the [local workspace](quickstart.md). Keep `demo-agent` for
checking the queue. Create a separate agent for generated replies, questions
about files or scheduled work. You need an administrator login and a model
server reachable from both the gateway and the worker.

## Connect a provider

If your provider already appears in **Agents → New agent** and lists the
model you want, skip to [Create the agent](#create-the-agent).

For a local Docker example, run the following in a fresh CLI workspace
after setup. Set this entry in the workspace `.env` and run `moira up`
to apply it. The hostname below matches the network alias in the next step.

```dotenv
MOIRA_OLLAMA_URL=http://mw-ollama:11434
```

With the workspace running, use Python 3 to read its Docker network name.
The commands work with both project-specific networks and older workspaces
that use the shared name `moiraweave-net`. Run only one of those older
workspaces at a time.
Run these commands from the workspace in the same shell. This
example publishes no host port. Use a trusted development machine because
other containers on the same network can also access the model server.

```bash
network=$(docker compose config --format json | python3 -c 'import json, sys; print(json.load(sys.stdin)["networks"]["moiraweave-net"]["name"])')
docker run -d --name "$network-ollama" --network "$network" --network-alias mw-ollama \
  -v "$network-ollama-models:/root/.ollama" ollama/ollama
docker exec "$network-ollama" ollama pull gemma4:12b
docker exec "$network-ollama" ollama list
```

The example downloads model weights and runs on CPU. Choose a smaller
installed model if memory is limited. For an existing private server,
use its reachable URL instead. Inside a container, `localhost` points
to that container. For a Linux host with Ollama listening only on loopback,
the [HTTP adapter walkthrough](local-assistant.md) offers a separate way
to chat without exposing the host API.

For a compatible Chat Completions server, see
[provider configuration](https://github.com/moiraweave-labs/moiraweave#create-a-model-agent).
Keep credentials out of instructions and chat messages.

## Create the agent

1. Open **Agents → New agent**, enter `project-reader` and choose **Ollama**.
2. Refresh the model list and select the installed tag. Leave MCP tools
   disabled for the document exercise.
3. Choose **Create agent** and **Start session**.
4. Ask “Our batch had 120 completed jobs, 3 failed and 2 running. How many
   jobs were there?” Then ask “How many failed?” in the same session.

Check for 125 jobs and 3 failures. Open **Inspect** to see the run behind
a reply. If the catalog loads but chat fails, check whether the worker can
reach the same provider URL as the gateway.

![Model selection and instructions in the new agent form](assets/new-model-agent.png)

## Check a reply against a document

Save the following as `release.md`. In your own session, select **Document**
and attach it. Ask “Which region is blocked, and why? Cite the source.”

```text
Release 42
Europe is ready for rollout.
Canada is blocked until the billing export passes review.
```

Expand the source and verify the answer against the excerpt about Canada.
The number in a citation identifies a section. Always check the text.

![A response with numbered excerpts from two attached files](assets/session-library.png)

You can attach up to eight uniquely named UTF-8 text files, Markdown files
or PDFs with selectable text, with 32,000 characters in total. Choosing
a new set replaces the previous files. The gateway sends up to three
matching excerpts per question to the model provider. Removing a document
leaves past run inputs and conversation history intact.

Keyword search works by default. For questions in a different language
from the source, see [multilingual setup](https://github.com/moiraweave-labs/moiraweave-cli#search-documents-across-languages).
You can also [schedule a follow-up](schedules.md).

## Stop the example

If you started the example container, remove it before stopping the
workspace so Docker can release the network. The named volume keeps
the downloaded models.

```bash
docker stop "$network-ollama"
docker rm "$network-ollama"
moira down
```
