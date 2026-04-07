# Troubleshooting FAQ

## Effects are not changing stats

- Confirm the effect is enabled.
- Confirm you are viewing Play mode instead of Edit mode.
- Confirm key path and change mode are correct (prefer `*.bonus` with Add).

## A roll result seems wrong

- Re-check selected firing mode and current ammo.
- Verify temporary modifiers and conditions are still active/valid.
- Confirm target defense/manual inputs were entered as intended.

## Item button does nothing

- Verify item type supports that action in the current context.
- Ensure required linked data exists (for example, magazine/ammo pairing).
- Re-open sheet once after item edits to ensure latest data context.

## Sheet values differ between users

- Check GM/player permissions and ownership.
- Ensure both users are on the same world and system version.

## Migration concerns after update

- Review [Migration Notes](./Migration-Notes.md).
- Back up world data before major updates.

## Where to report issues

Open an issue in the project repository with:

- World Foundry version
- System version
- Actor/item type involved
- Reproduction steps
- Screenshots or chat log excerpts when available
