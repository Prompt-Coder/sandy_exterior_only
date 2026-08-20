# Sandy Shores — Exterior-Only Add-On

A free drag-and-drop patch that strips interiors from the Prompt Studios Sandy Shores map collection. The exteriors stay fully intact — only interior rooms, doors, and windows are removed.

Great for:
- Servers that don't use interiors and want to save performance
- Players on lower-end hardware
- Anyone who prefers a lighter map footprint without giving up the exterior rework

## Download

Grab the latest `sandy-no-interior.zip` from the **[Releases](../../releases/latest)** page.

## How it works

The archive mirrors the resource folder structure of each supported map. When you drop it into your `resources/` folder (or into each individual resource), Windows will ask to replace matching files — say yes. That's it. No config changes, no extra `ensure` lines, no dependencies.

Each replaced file is an "empty" or interior-less variant of the original asset, so the map still loads normally — it just no longer streams interior geometry.

## Install

1. Download `sandy-no-interior.zip` from [Releases](../../releases/latest)
2. Extract it
3. Drag the extracted folders into your server's `resources/` directory
4. When Windows prompts, choose **Replace the files in the destination**
5. Restart the affected resources (or restart the server)
<img width="1920" height="1080" alt="2026-04-17 15-42-59" src="https://github.com/user-attachments/assets/4a8b7554-d6f3-452b-b267-4562bea56b68" />

To revert: re-install the original map resources from Tebex/Keymaster.

## Supported maps (22)

- cfx_prompt_sandy_shores_fire_department
- prompt_gym
- prompt_hornys
- prompt_sandy_apts
- prompt_sandy_bank
- prompt_sandy_beaches
- prompt_sandy_church
- prompt_sandy_cityhall
- prompt_sandy_classic_car_dealership
- prompt_sandy_corner
- prompt_sandy_downtown
- prompt_sandy_fire2
- prompt_sandy_hospital
- prompt_sandy_hospital2
- prompt_sandy_houses_part1
- prompt_sandy_illegal_garage
- prompt_sandy_market
- prompt_sandy_mechanic
- prompt_sandy_motel
- prompt_sandy_sheriff
- prompt_sandy_train_station
- prompt_sandy_university

## Notes

- You must own the original Prompt Studios maps for this add-on to do anything — it only modifies files that exist in those resources.
- Only apply the folders for maps you actually have installed. Extra folders are harmless (they just sit unused).
- If you hit an issue, open an [issue](../../issues) on this repo or reach out on Discord.

## Updates

This archive is maintained in one place. When new map versions are released or fixes are needed, a new release will be published here — the [latest](../../releases/latest) link always points to the newest version.
