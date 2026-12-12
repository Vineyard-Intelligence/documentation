# Tasks & runs

The **Tasks** panel (bottom-right) tracks every plugin run you start and every [AI agent](ai-agent.md) conversation (one row per conversation). Starting a plugin run automatically opens the panel if you closed it (**View ▸ Tasks**).

Plugin runs launched by the AI agent do not get their own Tasks rows — each appears as a change set inside its conversation and stops if you stop or delete that conversation.

<figure class="vy-shot" markdown="span">
  ![Tasks panel](../assets/guide/tasks-panel.webp){ width="279" loading=lazy }
  <figcaption>A plugin run waiting for review, and an AI conversation whose changes were applied.</figcaption>
</figure>

## Task states

| State | Meaning |
|---|---|
| `running` | Actively executing (shows a progress bar when reported and a **Stop** button for plugin runs). |
| `succeeded` | Completed normally. |
| `failed` | Ended with an error or timeout. |
| `cancelled` | Stopped by you, or cut short by a reload/crash (*Cut short by a reload*). |
| `incomplete` | **AI agent only:** turn stopped early (step limit, app close, or user stop on reopen). Open the conversation and click **Continue**. |

Click any row to open it (review dialog for a plugin run, conversation for an AI task). Once a run stages changes, its badge shows the review state (**needs review**, **applied**, or **discarded**); stopped runs keep `cancelled` but still reopen their staged changes.

- **Stop is cooperative:** Clicking **Stop** signals the plugin to unwind (3-second grace period before termination) and **keeps** any changes already staged for review.
- **Failures discard staged work:** Errors, startup failures, and wall-clock timeouts (10 minutes default, 60 max) discard staged changes.

## Ephemeral by default {#ephemeral-by-default}

- **Plugin tasks** live only in the current tab's memory and clear when you switch projects or close the tab — **except** runs still waiting for review, which stay on this device per account for **7 days** after their last change (never sent to the server).
- **AI conversations**, plans, session scopes, and project memory are stored on this device per project and per account, so they survive reloads and never touch the Vineyard server. Only applied graph changes are written to the project.
- **Leaving mid-run:** Leaving a project, reloading, or closing the desktop app while a plugin run or AI turn is active asks for confirmation first; changes already staged before stopping stay waiting for review on this device.

## See also

- [Running plugins](running-plugins.md) · [AI agent](ai-agent.md) · [SDK, `ctx` & lifecycle](../develop/sdk.md#lifecycle)
