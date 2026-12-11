---
name: plan-a-shoot
description: Use when the user asks what is being shot on a day, wants to see or build a production's scenes, shot list, shoot days or shooting schedule in CineFlow, wants to add or change a scene, a shot or a shoot day, or wants to put scenes or shots on a shoot day.
---

# Plan a shoot in CineFlow

Start with the **get-started** skill's rules: find the production with `cineflow.projects.list`, read before changing anything, and confirm every change with the user first. Reads need a Pro or Studio CineFlow plan; changes need Studio.

## Read the plan as it stands

- **Scenes**: `cineflow.scenes.list` (board order, with location, time of day, setting, page eighths and story day).
- **Shots**: `cineflow.shots.list`, optionally narrowed to one `scene_id` from `cineflow.scenes.list`. In each returned shot, `shotlist_scene_id` is that board scene; its `scene_id` field is a script scene, so group shots by `shotlist_scene_id`. `cineflow.shots.get` returns one shot with its custom fields and cast.
- **Shoot days**: `cineflow.shoot_days.list` gives each day's date, label and general call time.
- **What is shooting when**: `cineflow.schedule.get` returns every shoot day with the scenes and shots scheduled on it. It reads at most 25 rows, so on a bigger production use `cineflow.shoot_days.get` one day at a time; it returns that day's locations, scenes, shots and the cast and crew called.
- **Locations**: `cineflow.locations.list`, and `cineflow.locations.get` for one location and the scenes and days that use it.

To answer "what are we shooting on day 3?": list the shoot days, take the third by board order (or match the date or label the user gave), read it with `cineflow.shoot_days.get`, and answer with the date, the general call time, and the scenes and shots on it by name and number.

## Build or change the plan (Studio)

Each of these changes one item. Confirm before each call, or once for a listed set.

- **Add a scene**: `cineflow.scenes.create` with `project_id` and `name`, plus any of location, time of day, setting, page eighths and story day. It goes at the end of the board unless `after_scene_id` says otherwise.
- **Change a scene**: `cineflow.scenes.update`. It cannot reorder scenes.
- **Add a shot**: `cineflow.shots.create`. Always pass the `scene_id` from `cineflow.scenes.list`: a shot without a scene does not appear on the shot list board, which groups by scene. Leave `shot_number` empty to get the next free number in that scene, in the production's own numbering style. Durations are `HH:MM:SS`, for example `00:01:30`. Status is `planned`, `in-progress` or `completed`. A production whose shot list has never been opened in CineFlow refuses new shots, and CineFlow's message names the one step that fixes it.
- **Change a shot**: `cineflow.shots.update` (number, type, status, description, camera, lens, angle, movement, notes, cast, frame rate, aspect ratio, sound, VFX). It cannot move a shot to another scene, reorder the list, or mark a shot completed: a day's shots are struck off in the CineFlow app's set view.
- **Add a shoot day**: `cineflow.shoot_days.create` with a `date` in `YYYY-MM-DD` form, and optionally a label, notes and a 24 hour `general_call_time` such as `07:00`. A production holds one shoot day per calendar date, so check `cineflow.shoot_days.list` first.
- **Change a shoot day**: `cineflow.shoot_days.update` changes one day's date, label, notes or general call time. It does not move the production's own start or end date, which no tool can change.
- **Schedule a scene**: `cineflow.schedule.assign_scene` puts one scene at the end of one shoot day's running order. A scene already on that day is refused, not moved.
- **Schedule a shot**: `cineflow.schedule.assign_shot` puts one shot at the end of one shoot day, with an optional call time override, duration override and notes.

To reorder a day's running order, or to take something off a day, point the user to the schedule in the CineFlow app: no tool removes or reorders.

## Breaking a request into calls

"Schedule scenes 4 to 6 on Thursday" is one `cineflow.shoot_days.list` to find Thursday's `shoot_day_id`, one `cineflow.scenes.list` to find the three `scene_id`s, a single confirmation naming all three, then three `cineflow.schedule.assign_scene` calls. Report each result, including any that CineFlow refused and why.

## A new production

`cineflow.projects.create` needs a `workspace_id` from `cineflow.workspaces.list` and a `title`; type (Short Film, Feature Film, Documentary, Commercial, Music Video, Series / Episodic), stage, status, director and director of photography are optional. `cineflow.projects.update` changes those settings later, and only for the production's owner, a project admin or a workspace admin: a member who can add scenes and shots cannot rename someone else's production.
