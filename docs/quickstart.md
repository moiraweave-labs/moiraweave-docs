# Quickstart

This guide gets you from an empty directory to a local MoiraWeave stack with a
working demo agent, dashboard, runs, events, and artifacts.

## 1. Install the CLI

Use Git, uv and Docker with Compose. The command below replaces an existing
uv tool installation of the CLI with the revision used in this guide.

```bash
uv tool install --force --python 3.13 git+https://github.com/moiraweave-labs/moiraweave-cli.git@60015bacf13474d8241f83fa4dbe8d924d9350ba
moira up --help
```

If your shell cannot find `moira`, run `uv tool update-shell` and open a new terminal.

## 2. Start the local stack

```bash
moira setup my-moiraweave-workspace --defaults
cd my-moiraweave-workspace
```

Setup selects free ports and writes the workspace. Use the URL it prints
if port 3000 is busy. Pulling the images first avoids starting an old cached
build. On first startup, `moira up` checks prerequisites, starts the services
and registers the demo agent. No model or provider credentials are required.

To reproduce the tested build, set these three entries in the new workspace
`.env` **before** the pull and startup commands. Otherwise the workspace uses
the latest images. Keep the rest of the generated file intact.

```dotenv
MOIRAWEAVE_API_GATEWAY_IMAGE=ghcr.io/moiraweave-labs/moiraweave/api-gateway:sha-fe6ccb1
MOIRAWEAVE_WORKER_IMAGE=ghcr.io/moiraweave-labs/moiraweave/worker:sha-fe6ccb1
MOIRAWEAVE_UI_IMAGE=ghcr.io/moiraweave-labs/moiraweave-ui:sha-76a0f3e
```

Pull and start the platform from inside the workspace.

```bash
docker compose pull api-gateway worker ui
moira up
```

The generated workspace contains:

```text
.moiraweave/
  workloads/
  artifacts/
  deploy/
moiraweave.yaml
.env
docker-compose.yml
```

The generated Compose stack includes API Gateway, worker, Postgres, Redis,
Qdrant, and the Ops dashboard.

Open `http://localhost:3000/agents`, then sign in with:

```text
admin / demo-password
```

## 3. Send your first message

Select **demo-agent** in **Agents**, start a session and send “hello”.
The demo echoes your message. It exercises dispatch and artifact tracking
without downloading a model. Choose **Inspect** on the reply, then **Open Run**
to view its timeline.

For generated answers, [create a model agent](model-agent.md).
The screenshot also shows an optional [host-based Ollama adapter](local-assistant.md).

![Workloads with the echo service and an optional local assistant](assets/workloads.png)

For a terminal-only smoke test, use one command that creates a session when
needed, sends the message, and watches the associated run:

```bash
moira agent chat demo-agent "hello from the CLI" --watch
```

## 4. Explore the dashboard

| Task | Where to go |
| --- | --- |
| Register an agent or pipeline | **Workloads → New workload** |
| Continue a conversation | **Agents → Sessions** |
| Schedule a follow-up or inspect a late delivery | [Schedules](schedules.md) |
| Check the result of a request | **Runs** and the linked run ID |
| Find the output of a run | **Artifacts**, filtered by session or run |
| Diagnose a stalled message | **Operations → Health** and **Alerts** |
| Manage access | **Security → Users**, **Teams** or **API keys** |

![Run IDs, workloads and completion states in the run history](assets/runs.png)

Check the selected environment before changing a deployment. Local Compose
uses `local`. In **Operations**, verify worker availability and storage health
before investigating the agent endpoint.

![System health and environment status in Operations](assets/operations.png)

## 5. Run a second workspace

Keep the first stack running while you create the second. Setup can then
choose free ports. From the parent directory, run the setup and startup
steps again with a different path. Check the URL printed for each workspace.

Each new workspace gets a unique Compose project name, network and data
volumes, even if both directories are named `demo`. Leave
`COMPOSE_PROJECT_NAME` unset to use these generated names. Existing
workspaces keep their original settings.

To copy data, use [backup and restore](https://github.com/moiraweave-labs/moiraweave-cli#back-up-and-recover-a-local-workspace).
A direct directory copy also copies the project name. Restore generates a
new name for workspaces created by this CLI. Check the restored ports in
`.env` before starting both copies together.

## 6. Stop or restart

From the same directory, run `moira down`. This removes the workspace
containers and keeps your data. Run `moira up` to return. Stop any external
model servers you started separately.

If startup fails, run `moira doctor` in the workspace. See
[troubleshooting](operations.md#troubleshooting) for specific errors or
[workspace operations](operations.md) for user accounts and Kubernetes.
