---
name: get-started
description: Use when the user wants to connect CineFlow, asks which CineFlow account or plan is connected, asks what CineFlow can do from here, or names a CineFlow production, project or shoot for the first time in a conversation. Covers connecting, the plan rules, finding the right production, and the rules every CineFlow change follows.
---

# Getting started with CineFlow

CineFlow is a production planning app for film and video teams. The CineFlow tools act as the signed in CineFlow account and see exactly the productions, documents and people that account can see in the app, and nothing else.

## Connecting

The tools come from CineFlow's server at `https://mcp.cineflow.cloud/mcp`. The first time, the user signs in with their CineFlow account in the browser page that opens and presses **Approve**. There is no key or token to copy. Someone without a CineFlow account can create one on that same sign in page.

If no CineFlow tool is available, tell the user to connect CineFlow: on claude.ai and in the desktop and mobile apps it is under **Connectors** on this plugin's page (or **Settings**, **Connectors**); in Claude Code, run `/mcp` and choose the CineFlow server to sign in.

## What the plan allows

The plan of the CineFlow account that signed in decides what works. Say this plainly when it matters, and never promise more.

| CineFlow plan | Read productions | Change productions |
| --- | --- | --- |
| Starter (free) | No | No |
| Pro | Yes | No |
| Studio | Yes | Yes |

- On **Starter**, nothing is read or changed. The only production request that answers is the account check, `cineflow.whoami`, which reports the account, its plan and what that plan allows.
- On **Pro**, every read works and every change is refused with a message that changing data through an AI assistant is part of Studio. Nothing is changed.
- On **Studio**, reads and changes both work. Accounts on an older plan (Solo, Team or Ultra) or on Enterprise can also read and change.

When a tool refuses because of the plan, pass on CineFlow's message as it was given, do not retry, and point the user to `https://cineflow.cloud/pricing` if they want to compare plans. When a call answers that CineFlow could not check the plan right now, that is a temporary problem, not a plan limit: suggest trying again shortly.

To answer "which CineFlow account am I connected as?" or "what can I do on my plan?", call `cineflow.whoami`. It works on every plan.

## Find the production first

Almost every tool needs a `project_id`. Never guess one.

1. Call `cineflow.projects.list` and match the production the user named. If two could match, or none does, ask which one they mean.
2. `cineflow.projects.get` returns one production's details and how many scenes, shots, shoot days, call sheets, cast and crew it holds.
3. `cineflow.workspaces.list` lists the workspaces the account belongs to. A new production needs a `workspace_id` from it.

Use the ids the tools return (a `scene_id`, a `shoot_day_id`, a `callsheet_id`) in the next call, never numbers or names from the conversation. Lists are paged and most return at most 25 rows: when a result carries a cursor and the user needs the rest, call again with it.

## Rules for every change

The tools that change data are the `create`, `update` and `assign` tools. Before calling one:

1. Read the current state first, so the change is based on what CineFlow holds now.
2. Tell the user exactly what will change, in which production, and wait for them to agree.
3. Each call changes one item. A request that touches several items is several calls: list them all, confirm once for the whole set, then make the calls.

After a change, report what CineFlow returned. If CineFlow refuses a change, pass on its reason and do not retry the same call.

## What the tools cannot do

They cannot delete anything, archive anyone, change sharing, billing or permissions, send email or call sheets, reorder scenes or shots, or change a production's start or end date. When the user asks for one of these, say so plainly and point them to the CineFlow app. Do not try to reach the same result another way.

When the user asks for something CineFlow cannot do, you may offer to tell CineFlow it was asked for. Call `report_missing_capability` only after the user says yes, with one short line naming the missing feature (for example "reorder shots"). Never include the conversation, its history, a summary of it, or names, emails or other personal details. It reads and changes nothing in their account.

## Where to go next

- Scenes, shots, shoot days and the schedule: the **plan-a-shoot** skill.
- Call sheets: the **prepare-a-call-sheet** skill.
- Cast, crew, contacts and gear: the **cast-crew-and-gear** skill.
- The script breakdown and the task list: the **script-breakdown-and-tasks** skill.
- Documents, whiteboards, diagrams and slides: `cineflow.documents.list` and `cineflow.documents.folders.list` list them; for a whiteboard, diagram or slides document, `cineflow.canvas.describe` gives its structure and `cineflow.canvas.get` reads the text on it. The content of other document types cannot be read through these tools.

Help for people: `https://help.cineflow.cloud/guides/connect-ai-assistants/`.
