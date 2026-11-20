# PATTERN_ADOPTION

Pattern relationships for invoice-kit, declared against the WyattAu
pattern canon per references/adoption-format.md. Rows claim what the
code shows; patterns with no relationship here are omitted.

| Pattern | Status | Evidence |
|---|---|---|
| P11 | adopted | src/allocation.rs:108 (allocation gives the rounding residue to the last reference so allocations sum to the received amount; everything is i64 minor units per src/allocation.rs:17) |
| T27 | partial | src/allocation.rs:28 (amounts and currencies are double_entry types; the ledger itself is owned downstream, this crate only posts against it) |
| P64 | adopted | tests/properties.rs:36 (an inclusive split always accounts for the gross; lossy downscaling is refused at tests/properties.rs:97) |
| X4 | partial | README.md:3 (written against primary sources rather than another implementation: EN 16931, Peppol BIS 3.0, and the Australian GST rounding rules; hand-encoded, not generated from the specs) |
