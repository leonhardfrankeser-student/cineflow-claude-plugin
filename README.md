# CineFlow for Claude

![CineFlow](.claude-plugin/icon.png)

Plan film and video productions in [CineFlow](https://cineflow.cloud) from a conversation with Claude. Ask what is shooting on day 3, build a shot list scene by scene, put scenes on shoot days, draft a call sheet, add cast, crew and gear, pull a props list from the script breakdown, or keep the production's tasks up to date.

This plugin pairs CineFlow's connector with five skills that teach Claude how to work with a production: find the right production first, read before changing anything, and confirm every change with you before making it.

## What is in the plugin

| Part | What it does |
| --- | --- |
| CineFlow connector | CineFlow's own server at `https://mcp.cineflow.cloud/mcp`, the same server as the CineFlow connector in Claude's directory. You sign in with your CineFlow account through OAuth the first time. |
| `get-started` | Connecting, which CineFlow plan allows what, finding the production, and the rules every change follows. |
| `plan-a-shoot` | Scenes, shots, shoot days and the shooting schedule. |
| `prepare-a-call-sheet` | Checking a shoot day and drafting or updating its call sheet. |
| `cast-crew-and-gear` | Cast, crew, contacts, the gear list, gear packages and the gear catalogue. |
| `script-breakdown-and-tasks` | The script breakdown by element or scene, and the production's task list. |

The skills are plain text instructions. The plugin contains no code, runs nothing on your computer, and adds no hooks.

## Plans

What works depends on the CineFlow plan of the account you sign in with.

| CineFlow plan | Read your productions | Change your productions |
| --- | --- | --- |
| Starter (free) | No | No |
| Pro | Yes | No |
| Studio | Yes | Yes |

On Starter, nothing is read or changed: Claude can only check which account and plan it is connected to. On Pro, every change is refused and nothing is changed. Accounts on an older plan (Solo, Team or Ultra) or on Enterprise can read and change. See [CineFlow's plans](https://cineflow.cloud/pricing).

## Getting started

1. Install the plugin.
2. Connect CineFlow when Claude asks, or from the plugin's **Connectors** section. In Claude Code, run `/mcp` and choose the CineFlow server.
3. Sign in to CineFlow on the page that opens, check the app's name, and press **Approve**. No CineFlow account yet? Create one on that page.
4. Ask something, for example "List my CineFlow productions" or "What are we shooting on the first shoot day of my latest production?"

## What it can and cannot do

Claude acts as you in CineFlow and sees exactly the productions, documents and people your account can see.

It can read a production's scenes, shots, shoot days and schedule, call sheets, cast, crew and contacts, gear, tasks, locations, the script breakdown, documents and folders, and the text on whiteboards, diagrams and slides. On Studio it can add or update productions, scenes, shots, shoot days, call sheets (always created as drafts), cast, crew, gear and tasks, and put a scene or a shot on a shoot day, one item per request.

It cannot delete anything, archive anyone, change sharing, billing or permissions, send email or call sheets (marking one published sends nothing), reorder scenes or shots, or change a production's start or end date. CineFlow refuses any change your account could not make in the app.

## Data and privacy

The plugin sends data to one place only: CineFlow's server at `mcp.cineflow.cloud`, operated by CineFlow. The plugin itself stores nothing. CineFlow records every change made through it, including refused ones, against your account for 400 days, or until you close your account if that comes first, and records how the connector is used as part of the app's usage analytics. The details are in [Connect CineFlow to AI assistants](https://help.cineflow.cloud/guides/connect-ai-assistants/) and the [privacy policy](https://cineflow.cloud/privacy).

### Feature requests

When you ask for something CineFlow cannot do yet, Claude may offer to tell CineFlow. It sends only after you say yes, and it sends one short line naming the missing feature, never your conversation or personal details. It changes nothing in your account.

To disconnect, remove CineFlow in Claude's **Connectors** settings, or sign out everywhere from CineFlow's **Settings**, **Account**, **Danger zone**.

CineFlow accounts are for people aged 16 or older.

## Support

- Help: [help.cineflow.cloud](https://help.cineflow.cloud/guides/connect-ai-assistants/)
- Support: [cineflow.cloud/support](https://cineflow.cloud/support)
- Terms: [cineflow.cloud/terms](https://cineflow.cloud/terms)

## License

MIT. See [LICENSE](LICENSE).
