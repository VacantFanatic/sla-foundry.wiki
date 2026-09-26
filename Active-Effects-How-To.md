# Active Effects How-To

Use Active Effects for temporary modifiers and condition-linked changes.

## Edit vs Play Mode

- **Edit mode** shows base scores configured on the sheet.
- **Play mode** shows effective values after enabled effects are applied.

## Preferred Stat Keys

For core stats, use:

- `system.stats.str.bonus`
- `system.stats.dex.bonus`
- `system.stats.know.bonus`
- `system.stats.conc.bonus`
- `system.stats.cha.bonus`
- `system.stats.cool.bonus`

Use **Add** mode with positive or negative integer values.

## Other Supported Key Patterns

- Damage reduction style modifiers: `system.wounds.damageReduction` with **Add** mode.
- Persistent roll modifier: `system.rollModifier.bonus` applies a standing modifier to every roll
  type (skill, stat check, weapon, explosive, Ebb). Unlike the core stats, this field has no
  player-editable base value, so an Active Effect is the only way to set it.

## Best Practices

- Use `*.bonus` fields for temporary changes instead of overwriting base `*.value`.
- Name effects with source and intent (for example, `Drug: Shatter (+DEX)`).
- Keep one effect focused per rule source when possible.
- Test enable/disable behavior on a throwaway actor before session use.

## Optional Tools

- [Autocomplete Inline Properties](https://foundryvtt.com/packages/autocomplete-inline-properties/) helps discover key paths during setup.