---
name: script-breakdown-and-tasks
description: Use when the user asks what props, wardrobe, vehicles, cast or other elements a script or scene needs in CineFlow, wants a breakdown sheet scene by scene, asks where an element appears, or wants to see, add or update tasks and deadlines on a CineFlow production.
---

# Script breakdown and tasks in CineFlow

Start with the **get-started** skill's rules: find the production with `cineflow.projects.list`, read before changing anything, and confirm every change with the user first. Reads need a Pro or Studio CineFlow plan; changes need Studio.

## The script breakdown (read only)

CineFlow breaks a script down when a markup is made from it: it marks cast, background, props, wardrobe, makeup and hair, set dressing, production design, locations, stunts, animals, special effects, visual effects, sound and music, and vehicles, and people correct or add marks by hand. These tools read that breakdown; they cannot change it.

- **Every element**: `cineflow.breakdown.elements.list` lists the production's elements by category and name, with how often and in how many scenes each is marked. Pass `category` (for example `props`, `wardrobe` or `vehicles`) to narrow it.
- **One element**: `cineflow.breakdown.get` with an `element_id` returns every place it is marked: the scene number and heading, the script's own words, and whether the exact matcher, the AI pass or a person marked it.
- **Scene by scene**: `cineflow.breakdown.scenes.list` needs a `script_id`. Get it from `cineflow.documents.list` with the production's `project_id` and `type` set to `script`. It returns each scene's number, heading, interior or exterior, time of day, length in eighths of a page, and how many elements of each category are marked.

The breakdown is as it was last analysed, not checked against the live script: say so if the user has just edited the script. An empty result means the production has no breakdown yet, or the account cannot see it; it is not an error. To create or correct a breakdown, point the user to the script's markup in the CineFlow app.

Good answers from the breakdown: a props list for the art department grouped by scene, every scene a given character appears in, or the wardrobe changes across a story day.

## Tasks

- `cineflow.tasks.list` returns a production's task list, soonest due first, with each task's title, status, priority, assignee and due date.

### Add or update (Studio)

- `cineflow.tasks.create` needs a `title` and takes a status (`todo` or `done`), a priority (`low`, `normal` or `high`), an assignee name, a due date in `YYYY-MM-DD` form, and a kind (`todo` or `deadline`).
- `cineflow.tasks.update` changes one task by its `task_id`. Marking a task done is an ordinary status update.

Tasks cannot be deleted through these tools. Turning a breakdown into tasks, for example one task per prop to source, is several `cineflow.tasks.create` calls: list them all first and confirm once.
