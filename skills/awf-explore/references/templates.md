# Exploration Map Template

Keep it tight and scannable. Omit empty sections instead of writing "N/A".

````markdown
## Overview — `<repo / module / feature>`
- **Purpose:** <1–2 crisp lines>
- **Stack / Key deps:** <e.g. React, TypeScript, Vite, Zustand>
- **Location:** `<path>`

## Architecture / Data Flow
```mermaid
flowchart LR
    A["Entry point (path)"] --> B["Core logic / state"]
    B --> C["API / DB / Storage"]
    C --> D["Output / UI"]
```

## Entry Points & Key Files
| Path | Role |
| :--- | :--- |
| `<file>` | <1-line responsibility> |
| `<file>` | <1-line responsibility> |

## Conventions & Patterns
- **State / Data:** <pattern>
- **API / IO:** <pattern>
- **Flags / Analytics / i18n:** <if present>
- **Tests:** <framework + where tests live + command>

## Boundaries & Dependencies
- **Called by:** `<callers or "Top-level entry">`
- **Depends on:** `<internal modules / external services>`

## Gotchas & Risks
- <implicit coupling, missing test coverage, legacy path, or "None notable.">

## Suggested Next Steps
- Want to **drill deeper** into any module above?
- Ready to **plan a change** (`awf-task-generator`), **write an RFC** (`awf-rfc`), or **refactor** (`awf-refactor`)?
````
