# Asset Register

This register is the index of canonical visual assets. Add one entry per asset and preserve version history. Empty categories are intentional; they do not imply that assets have been created.

## Register fields

| Field | Meaning |
|---|---|
| Asset ID | Stable unique identifier |
| Name | Human-readable asset name |
| Category | Character, environment, prop, creature, vehicle, effect, material or graphic |
| Version | Immutable version identifier |
| State | CONCEPT, APPROVED or PRODUCTION_READY |
| Source | Reference or originating file |
| Storage locator | Git path or approved media-storage location |
| Approval | Approver and approval date |
| Used in | Episodes, scenes and shots |
| Notes | Continuity constraints and change history |

## Principal characters

| Asset ID | Name | Current visual authority | State | Production package |
|---|---|---|---|---|
| [CHAR-BOBO](characters/bobo/MODEL_SHEET_BRIEF.md) | Bobo | Accepted five-character reference board | APPROVED baseline only | v0.2 visual specification; orthographic artwork, numeric palette and technical validation pending |
| [CHAR-ZIG](characters/zig/MODEL_SHEET_BRIEF.md) | Zig | Accepted five-character reference board | APPROVED baseline only | v0.2 visual specification; orthographic artwork, numeric palette and technical validation pending |
| [CHAR-MOMO](characters/momo/MODEL_SHEET_BRIEF.md) | Momo | Accepted five-character reference board | APPROVED baseline only | v0.2 visual specification; orthographic artwork, numeric palette and technical validation pending |
| [CHAR-LUMA](characters/luma/MODEL_SHEET_BRIEF.md) | Luma | Accepted five-character reference board | APPROVED baseline only | v0.2 visual specification; orthographic artwork, numeric palette and technical validation pending |
| [CHAR-BRAMBLE](characters/bramble/MODEL_SHEET_BRIEF.md) | Bramble | Accepted five-character reference board | APPROVED baseline only | v0.2 visual specification; orthographic artwork, numeric palette and technical validation pending |

**Important:** “APPROVED baseline only” means the character's hero appearance in the accepted reference board is the approved visual direction. It does not mean a complete orthographic turnaround, numeric palette, production model, rig or production-ready asset exists.

## Environments

| Asset ID | Name | State | Notes |
|---|---|---|---|
| ENV-WONDERWILD | Wonderwild world | CONCEPT | World overview and geography package pending |
| ENV-CLOUDHAVEN | Cloudhaven | CONCEPT | Floating town; detailed geography and visual design pending |
| [ENV-CLOUDHAVEN-EXPRESS](environments/cloudhaven/ENVIRONMENT_BRIEF.md) | Cloudhaven Express exterior | CONCEPT | Episode 1 opening location; brief and Flow prompt prepared; generated design and spatial layout pending |
| ENV-WHISPERING-WOODS | Whispering Woods | CONCEPT | Environment package pending |
| ENV-CRYSTALDEEP | Crystaldeep | CONCEPT | Environment package pending |
| ENV-GREAT-MOUNTAIN | Great Mountain | CONCEPT | Bramble's home; package pending |
| ENV-STARFALL-EXPANSE | Starfall Expanse | CONCEPT | Dragon ruins; package pending |
| ENV-HEART-OF-WONDERWILD | Heart of Wonderwild | CONCEPT | Destination reveal and environment package pending |

## Story-critical props

| Asset ID | Name | State | Notes |
|---|---|---|---|
| PROP-HEARTLINE-CRYSTAL | Heartline Crystal | CONCEPT | Design package pending |
| PROP-SEALED-PACKAGE | Sealed delivery package | CONCEPT | Design package pending |
| PROP-ZIG-GADGETS | Zig's inventions | CONCEPT | Individual recurring props to be registered separately |

## Model sheet standard

All principal-character specifications follow [MODEL_SHEET_STANDARD.md](characters/MODEL_SHEET_STANDARD.md). The five v0.2 character documents record the visible approved hero-design attributes and continuity invariants extracted from the accepted board. Orthographic turnarounds, hidden anatomy, exact measurements, numeric palette values and production rigs remain separate approval tasks.

## Register maintenance

When a concept is approved, update its state, version, approval record and source. Add supporting files under the matching category folder. Do not mark an item production-ready until technical validation is complete.
