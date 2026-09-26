# Compatibility Matrix

Track tested compatibility across Foundry and common module combinations.

## Core Compatibility

| Component               | Version                  | Status         | Notes                                        |
| ----------------------- | ------------------------ | -------------- | -------------------------------------------- |
| Foundry VTT             | 14.367                   | Supported      | Primary target version                       |
| `sla-industries` system | Current repository state | In development | Validate against release tags for stable use |

## Optional Module Notes

| Module                         | Status     | Notes                                                 |
| ------------------------------ | ---------- | ----------------------------------------------------- |
| Tokenizer                      | Compatible | Optional quality-of-life for portrait/token workflows |
| Autocomplete Inline Properties | Compatible | Useful for Active Effects key discovery               |

## Test Policy

- Record tested versions after each release candidate.
- Mark unverified combinations as unknown instead of assuming compatibility.
- Prefer short notes with known caveats over broad compatibility claims.