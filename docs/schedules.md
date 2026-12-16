# Schedule a message

Use an administrator login and a session you own. Start with a one-time
message to the [demo agent](quickstart.md) to check delivery without
calling a model. Each session has one schedule.

## Send a test message

1. Open the chat and select **Schedule**.
2. Enter `Check delivery`, choose a time a few minutes ahead in the displayed
   time zone and leave **Repeat** set to **Once**.
3. Select **Save schedule**. You can close the browser. Keep the gateway,
   worker and agent running.
4. Open **Schedules** and inspect **Last run**. A completed schedule means
   the message entered the queue. The run shows whether the agent answered.

![A scheduled message with an hourly repeat interval](assets/schedule.png)

For recurring work, choose a repeat interval. A 24-hour interval can move
by one local hour when daylight saving time changes. Scheduled prompts use
the conversation history, available tools and any session documents.

## Pause or change the next delivery

Choose **Pause** on an active row. A delivery already in progress may
still finish. Choose **Resume…**, set a future time and select **Resume**
to keep the original message and interval. To replace them, select
**Edit message or repeat interval** and **Save and resume**.

A deliberate pause skips missed deliveries. If an active schedule became
overdue while the gateway was offline, it sends one message on restart and
skips the other missed intervals. Pause before shutdown to prevent this.

## Investigate a notification

The bell and browser tab show how many of your schedules need attention.
The console checks every 30 seconds while open. Select the bell to open
**Needs attention**. Each schedule appears once.

![Two schedules needing attention and the reason for each alert](assets/schedule-alerts.png)

| What happened | What to check |
| --- | --- |
| Dispatch failed | Check session access and agent availability. |
| Delivery is unconfirmed | Check chat history before resending to avoid a duplicate. |
| Delivery is overdue | Check whether the gateway is running. |
| Run is stuck in the queue | Check the worker and Redis in **Operations**. |
| Last run failed or was lost | Open the last run and inspect its events before retrying. |

Overdue, stalled dispatch and queued alerts normally appear after five
minutes. A failed last run can still appear after you pause future sends.

## Check from the terminal

Run these commands from the workspace. Personal schedules require an
administrator login. API keys cannot read them.

```bash
moira schedule check --json
moira schedule list --attention
moira schedule list --json
```

The check runs once. Exit code 0 means no alerts, 3 means at least one
incident, and 1 means the check failed. A monitor should check the exit
code before parsing JSON. The list omits the message body.

Use the agent name and session ID from the list. Replace the example time
with a future timestamp including a UTC offset or `Z`.

```bash
moira schedule pause demo-agent "$SESSION_ID"
moira schedule resume demo-agent "$SESSION_ID" --at 2030-01-03T09:00:00+01:00
```
