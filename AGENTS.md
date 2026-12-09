# AGENTS.md — invoice-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Accounts-receivable invoicing for an SME ledger: three orthogonal document states, Peppol/EN 16931 arithmetic, per-jurisdiction rounding policy, integer-minor-unit allocation, gapless hash-chained numbering. Published 2026-10-06 with an estate-integration suite in the same loop. Uses the CreditNote convention so direction is the document type and no amount is negative; see ROADMAP.md round 17. Round 18: the tax vocabulary moved to vat-rules and 0.2.1 fixed the three rounding regimes being one algorithm.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `invoice-kit` |
| site | https://invoice-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->
