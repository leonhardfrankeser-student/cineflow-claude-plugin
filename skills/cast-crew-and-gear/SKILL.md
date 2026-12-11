---
name: cast-crew-and-gear
description: Use when the user asks who is on a production's cast or crew, wants to add or update a cast member, crew member or piece of gear in CineFlow, looks up contacts, or wants to check or build a production's gear list, gear packages or a piece of equipment's specs.
---

# Set up cast, crew and gear in CineFlow

Start with the **get-started** skill's rules: find the production with `cineflow.projects.list`, read before changing anything, and confirm every change with the user first. Reads need a Pro or Studio CineFlow plan; changes need Studio.

## People

- `cineflow.people.list` returns a production's cast, crew and production contacts as three lists, with roles and contact details. Archived people are left out unless `include_archived` is true. On a large production pass `section` (`cast`, `crew` or `contacts`) and follow the cursor.
- `cineflow.contacts.list` is the account's own contact library, shared by every production, with its groups. It takes no project id.

Contact details are personal data. Show them when the user asks for them; do not repeat a whole contact list when a name and role answer the question.

### Add or update (Studio)

- **Cast**: `cineflow.people.cast.create` needs a `character_name`, unique within the production, and takes the actor, agent, union status, contact details, notes, deal memo and rate. `cineflow.people.cast.update` changes those for one `cast_id`.
- **Crew**: `cineflow.people.crew.create` needs a `name` and takes a role, a status (`pending`, `confirmed` or `declined`), contact details, notes, deal memo and rate. CineFlow also sets up the new crew member's availability for each shoot day, as the app does. `cineflow.people.crew.update` changes one `crew_id`.

Check `cineflow.people.list` first so the same person is not added twice. Nobody can be archived or removed through these tools; that is done in the CineFlow app.

## Gear

- `cineflow.gear.list` returns a production's gear list and the gear requirements attached to its scenes and shots.
- `cineflow.gear.packages.list` returns the account's own reusable gear packages and their items.
- The gear catalogue search tool (its name ends in `catalog` then `search`) searches CineFlow's shared gear catalogue by brand, model or name, with power, weight and other specs. Use it to answer "how much does this weigh" or "what does this draw" before adding an item.

### Add or update (Studio)

- `cineflow.gear.create` adds one item to the production's gear list, with a category, a status (`needed`, `confirmed` or `missing`), an urgency (`low`, `medium`, `high` or `critical`), a quantity, notes, ownership, where to collect it, and collection and return dates in `YYYY-MM-DD` form.
- `cineflow.gear.update` changes one item by its `equipment_id`.

A gear package cannot be applied to a production through these tools. To add several items, list them, confirm once, and add them one call each.
