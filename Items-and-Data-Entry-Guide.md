# Items and Data Entry Guide

This guide focuses on practical data entry for common item types.

## Core Workflow

1. Create or import item entries.
2. Drag items onto actors from compendiums or directories.
3. Verify calculated fields and chat output behavior.
4. Adjust values and test once before live play.

## Species

- Use species items to initialize base attributes and starting profile values.
- After applying species, confirm min/max and derived values look correct.

## Packages

- Apply package items after species.
- Confirm expected skills/bonuses are present.
- Resolve conflicts manually if multiple packages are intentionally used.

## Weapons and Magazines

- Ensure weapon firing modes are configured as intended.
- Add matching magazines/ammo to the actor inventory.
- Test one shot per mode to validate usage and recoil behavior.

## Drugs and Consumables

- Set quantity and descriptive effect text.
- Use consume actions during play to decrement stock and post chat context.
- For mechanical effects, prefer embedded Active Effects where possible.

## Active Effects Data Entry

- Prefer bonus channels over overwriting base values.
- Use additive changes for temporary buffs/debuffs.
- Keep naming clear so GMs can identify source and duration quickly.

## Data Entry QA Checklist

- Every rollable item has a tested roll path.
- Every consumable has quantity behavior verified.
- Every effect has a clear source name and expected expire/disable behavior.
