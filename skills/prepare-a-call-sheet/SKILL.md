---
name: prepare-a-call-sheet
description: Use when the user wants to prepare, draft, check or update a call sheet in CineFlow, asks who is called on a shoot day and when, or wants a call sheet marked published or completed.
---

# Prepare a call sheet in CineFlow

Start with the **get-started** skill's rules: find the production with `cineflow.projects.list`, read before changing anything, and confirm every change with the user first. Reads need a Pro or Studio CineFlow plan; creating or updating a call sheet needs Studio.

## Read what exists

- `cineflow.callsheets.list` lists a production's call sheets, newest first, with title, status and the shoot day each belongs to.
- `cineflow.callsheets.get` returns one call sheet: address, notes, department blocks, page layout, and the number and publish time of its latest published version. Draft email recipient lists are never shared through these tools.

## Gather what the call sheet needs

For the shoot day the user means (from `cineflow.shoot_days.list`):

1. `cineflow.shoot_days.get` returns the day's general call time, its locations, the scenes and shots on it, and the cast and crew called. On a big day, pass `section` and follow the cursor.
2. `cineflow.people.list` gives the production's cast, crew and contacts with their roles and contact details.
3. `cineflow.locations.get` gives a location's address and where else it is used.

Use these to check a call sheet against the day: is anyone called who has no call time, is a scheduled scene's cast missing, does the call sheet's address match the day's location. Report gaps rather than filling them in silently.

## Create or update (Studio)

- **Create**: `cineflow.callsheets.create` with `project_id` and a `title`, plus the `shoot_day_id`, a general call time, a location name, an address and notes. Create it as a draft: leave `status` unset or pass `draft`. Its departments, layout and recipients are built in the CineFlow app.
- **Update**: `cineflow.callsheets.update` changes one call sheet's title, status, general call time, location, address or notes.
- **Status**: `draft`, `published` or `completed`. Marking a call sheet published only changes its status. It sends nothing: no email and no message goes to anyone.

Before calling either, tell the user exactly what the call sheet will say and wait for them to agree. After creating one, say plainly that nothing was sent.

## What it cannot do

These tools cannot send a call sheet or any email, set its recipients, build its department blocks or layout, or delete a call sheet. Sending and distribution happen in the CineFlow app. If the user asks to email the call sheet to the crew, say that sending is done in CineFlow, and do not change its status as a substitute.
