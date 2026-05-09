# electronics-skills

Claude Code skills for electronics hardware projects. Two complementary specialists — one for wiring, one for parts — that read your project files and produce structured Markdown + CSV output ready for bench use and ordering.

## Skills

### `wiring` — Wiring Assistant

Reads your BOM, pin map, and hardware config files, then generates a complete per-component wiring reference:

- One 8-column table per component (FROM / TO / Notes / Wire Gauge)
- Each wire appears in two tables — both ends fully self-contained
- Passive component recommendations (pull-ups, bypass caps, ferrite beads, fuses) written into the Notes column
- Wire gauge assigned to every connection based on current load
- Gap detection: missing pin assignments, incomplete buses, voltage mismatches, ground topology warnings
- Power architecture section with ASCII block diagram, rail summary, and load/power budget

Produces `docs/wiring/wiring.md` and `docs/wiring/wiring.csv`.

### `inventory` — Inventory Assistant

Reads the same project files and produces a shopping list with feature coverage analysis:

- Detects intended features from README, TODO, config files, and component names
- Checks BOM coverage for each feature; flags gaps with alternative implementation options
- Applies reference rules to suggest implied components (pull-up resistors, bypass caps, motor noise suppression, connectors, LiPo safety gear, etc.) and consumables (solder, heat shrink, conformal coat, etc.)
- Cross-references a user-maintained on-hand parts list (`docs/inventory/on-hand.md`) to mark items ✅ Have or 🛒 Buy
- Asks one targeted question per genuine gap before writing

Produces `docs/inventory/checklist.md` and `docs/inventory/checklist.csv`.

## Recommended workflow

```
inventory  →  wiring  →  bench
```

Run **inventory** first to confirm your BOM covers all intended features and get a shopping list. Run **wiring** after to generate per-component connection tables. Both skills work standalone; if you run wiring first it will prompt you to run inventory.

The wiring skill can hand off its identified gap list to the inventory skill to produce a more precise checklist.

## Install

```bash
npx skills add crazyswedishguy/electronics-skills@wiring
npx skills add crazyswedishguy/electronics-skills@inventory
```

Or install both at once by pointing at the repo root (the CLI will find both `SKILL.md` files):

```bash
npx skills add crazyswedishguy/electronics-skills
```

## Usage

Mention the skill name naturally in conversation — the triggers are broad:

> "Can you wire up these components?"
> "What parts do I need to buy?"
> "Generate a wiring table for my project."
> "Check my BOM for missing components."

Or invoke directly with `/wiring` or `/inventory`.

## Project file conventions

The skills discover project files by name pattern — no configuration required. They look for:

| What | File names / patterns |
|---|---|
| Bill of materials | `hardware.md`, `bom.md`, `schematic.md`, `components.md`, `**/bom*.md`, `**/hardware*.md` |
| Pin assignments | `pinmap.md`, `pinout.md`, `pins.md` |
| Hardware defines | `**/config.h`, `**/config.hpp`, `**/pins.h`, `**/pinout.h` |
| Project overview | `README.md` |
| Planned features | `TODO.md`, `ROADMAP.md` |

Any project that follows common conventions will be picked up automatically.

## Tracking parts you already own

Create `docs/inventory/on-hand.md` in your project with a plain list:

```markdown
# On-Hand Inventory

- 4.7kΩ resistors (qty 20)
- Heat shrink assortment
- XT60 connectors (qty 4)
- Solder (60/40, 0.8mm)
- Isopropyl alcohol
```

The inventory skill matches loosely — "4.7k resistor" matches "4.7kΩ pull-up resistor". Items found on-hand are marked ✅ Have; everything else is 🛒 Buy. Quantities are checked when specified.

## Customising the reference files

The knowledge bases that drive component suggestions, consumable rules, and feature detection live in `references/` alongside each `SKILL.md`. Edit them to add project-specific trigger rules, vendor preferences, or additional features relevant to your domain.

| File | Purpose |
|---|---|
| `wiring/references/passives.md` | Rules for placing passives (pull-ups, bypass caps, ferrites, fuses) into wiring table Notes |
| `wiring/references/wire-gauge.md` | Current-to-gauge lookup table and substitution guidelines |
| `inventory/references/components.md` | BOM trigger → implied electronics component rules |
| `inventory/references/consumables.md` | Activity trigger → consumable rules (solder, heat shrink, conformal coat, etc.) |
| `inventory/references/features.md` | Feature keyword → BOM coverage check + implementation alternatives |

## Output files

| Skill | File | Contents |
|---|---|---|
| wiring | `docs/wiring/wiring.md` | Power architecture, per-component tables, rationale blockquotes |
| wiring | `docs/wiring/wiring.csv` | Flat CSV of all connections (each wire appears twice) |
| inventory | `docs/inventory/checklist.md` | Feature coverage table, parts list, consumables list |
| inventory | `docs/inventory/checklist.csv` | Flat CSV of all parts and consumables |

## License

MIT
