# Integrate upstream 4.1.8
Preserve fork behavior while integrating upstream 28a51a9100380a7fc53848a17604cebc0d2cf364.
Baseline: 34cc849. Delivery: local integration branch only; no push or main merge.

## Specs
S1. "bien implementa cambios sin romper los mios"

## Tasks
T1 [S1] Integrate upstream and resolve conflicts preserving fork OMP/Pi, provenance, security fixes and ignored local knowledge. Route: parent merge + bounded writer. Commit: pending. Status: in_progress.
T2 [S1] Run suite and preservation checks, independent security verification and native review; commit verified integration. Route: parent + verifier. Commit: pending. Status: pending.

## Log
L1. User: "verifica upstream si hay actualizaciones"
L2. User: "bien implementa cambios sin romper los mios"
L3. origin/main equals HEAD; upstream has 37 exclusive commits, fork 30. Read-only merge-tree detects 18 conflicting paths. Preserve fork distribution identity, OMP 19, Pi context precedence, trusted risk-policy behavior and local knowledge ignores. Risk: items 2, 3, 5 (guards, shared contracts and distribution). Existing upstream commits are imported, not rewritten; one coherent merge unit exceeds 400 lines and cannot be split without changing ancestry. Delivery strategy: ask-on-risk, no publishing authorized.
L4. No meaningful new-rule RED for importing existing upstream behavior: use merge conflict reproduction plus existing regression suites; add regression tests only for integration bugs found.
L5. Writer resolved 18 textual conflict paths; 58 focused tests pass, 13 JS/MJS syntax checks pass, git diff --check passes. Substantive changes relative to fork are README, CLI guidance and Orca reference; fork already contains equivalents of most upstream changes. Manifest generation initially failed due missing ajv; parent launched npm ci --ignore-scripts, generation and suite.
L6. Independent static audit favorable: no demonstrated candidate-caused functional blocker. Independent executable verification unavailable: setup rejected unmerged index, then the single allowed setup correction failed on linked input. Zero independent probes ran. No more verifier retries authorized by current cycle. Native assessment unavailable due untracked task document; review run likewise unavailable before native collection. Full-suite and coherence checks launched separately; pending.
