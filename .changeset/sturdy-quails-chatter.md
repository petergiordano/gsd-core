---
type: Fixed
pr: 1729
---
**Phase state verbs no longer return `found:false` when a ROADMAP phase header places a parenthetical tag between the phase number and the colon** (e.g. `### Phase 26 (Cluster B): Engine-adapter caveats`). The header regexes built `Phase\s+<num>` immediately followed by `:` with no tolerance for a `(...)` group before the colon, so `roadmap get-phase`, `phase complete`, and checkbox/section detection silently failed on a tagged header while the same title with the tag moved after the colon resolved fine. A shared `(?:\s*\([^)\n]*\))?` fragment is now spliced in immediately before the colon at every `Phase\s+<num> ... :` builder across `roadmap`, `roadmap-parser`, `phase`, and `verify` (mirroring the `(?:\[[^\]]+\]\s*)?` prefix tolerance that already preceded `Phase`), so a tagged header resolves identically to an untagged one. Closes #1729.
