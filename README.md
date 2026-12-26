# SearchSlotReceipt

[配布ZIPをダウンロード](./SearchSlotReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Audit sorted ranks versus physical row indices when using NumPy searchsorted with a sorter.** Free offline Python CLI · MIT · standard-library planner, optional NumPy consumer.

日本語（配布ZIP内: `README.ja.md`） · Technical evidence（配布ZIP内: `VALIDATION.md`）

## Why

A synthetic stock table has keys in physical order [40,10,20,30]. Its ascending sorter is [1,2,3,0]. An inclusive range 15..35 yields ranks [1,3). Taking physical indices 1 and 2 selects keys 10 and 20; taking sorter[1:3] selects physical indices 2 and 3, keys 20 and 30. Even equal visible keys and values can hide a different stable row ID when a sorted tie order changes. A cached sorter may also be a stale permutation after a physical row reorder.

SearchSlotReceipt compares two immutable row snapshots and explicit numeric range queries. It checks the old sorted-range result, candidate actual selection and protected observations, finds the smallest authorized change to the shared sorter strategy, lower/upper boundary sides and address mapping, and exports a deterministic NumPy-consumable manifest without reordering or rewriting rows. Invalid sorters are diagnosed without passing them to NumPy.

## Try

Planner requires Python 3.10+. The optional consume_numpy.py uses an already installed NumPy (tested 2.2.4 and 2.3.5). No network, package installation or account is needed for the planner. Use new output paths:

    python search_slot.py plan examples/01-rank-versus-physical/contract.json --output review.json
    python search_slot.py check examples/01-rank-versus-physical/contract.json review.json
    python search_slot.py emit examples/01-rank-versus-physical/contract.json review.json g --output handoff.json
    python consume_numpy.py handoff.json --output native-review.json

The example selects the indirect mapping with one change, and the native consumer actually calls numpy.searchsorted with the exported sorter and int64 keys. It verifies the sorted ranks, physical indices and original candidate rows against the manifest. Source snapshots are never modified.

Exit codes: plan 0 matches/repair, 2 hold, 1 invalid input/I/O. Plan prints a full receipt, and on hold saves no ready receipt/manifest, even if another group is locally feasible. Check rederives the entire ready receipt, ignoring only JSON formatting/key order. Emit rechecks it and saves one group manifest in a new file. The native consumer returns 0 if its actual NumPy result agrees, 1 for invalid input or mismatch (missing NumPy means optional consumer unavailable). Existing file paths are refused; shell redirection can itself overwrite files, and interruption may leave partial output.

## Contract

    {
      "groups": [{
        "id": "g",
        "old": {
          "rows": [{"id":"a","key":40,"value":7},{"id":"b","key":10,"value":2},
                   {"id":"c","key":20,"value":3},{"id":"d","key":30,"value":4}],
          "sorter":[1,2,3,0], "lower":"left", "upper":"right"
        },
        "candidate": {
          "rows": [{"id":"a","key":40,"value":7},{"id":"b","key":10,"value":2},
                   {"id":"c","key":20,"value":3},{"id":"d","key":30,"value":4}],
          "sorter":[1,2,3,0]
        },
        "profile":{"sorter":"given","lower":"left","upper":"right","mapping":"direct"},
        "allowed":{"mapping":["indirect"]},
        "queries":[{"id":"q","lo":15,"hi":35,"target":"restore","match":"records"}]
      }]
    }

Each group has an old and candidate physical-order row list and one shared candidate profile. IDs are stable user-declared identities and unique within each table; old/candidate may differ in row values, keys, membership and physical order. Each row has an id, signed 64-bit integer key and value (signed 64-bit integer or Unicode text of at most 64 code points, no lone surrogate). No float coercion or ID inference. The old sorter must be valid: a permutation of all physical indices whose referenced keys are nondecreasing. Null means the identity order and valid only when physical keys are sorted. Candidate given sorter can be invalid; malformed type is rejected, stale length/permutation/order is diagnosed and not used for native search.

Each group profile has:

- sorter: given (candidate supplied permutation or identity for null), stable (ascending keys with ties in candidate physical order), old-ties (sort by candidate key; within each key retain the relative old sorted rank of common IDs, then new IDs in physical order), key-id (ascending candidate key then ASCII ID). Existing IDs with changed keys use the new key and old rank only to break equal-new-key ties. No arbitrary tie permutations are searched.
- lower, upper: left inserts before equal keys, right after equal keys. Lower left includes the lower bound, right excludes it; upper right includes the upper bound, left excludes it. Null lower is rank zero, null upper is rank N. The result is the half-open rank slice [L,R); if L>=R it is empty. N is a boundary, not a physical row position. Old always uses its declared lower/upper sides and indirect mapping.
- mapping: indirect selects candidate indices sorter[L:R], normal use of searchsorted with a sorter. direct intentionally models a consumer interpreting ranks as physical indices L:R. It is an observed legacy candidate behavior, not a general correct interval implementation. A direct selection may coincidentally satisfy the supplied contract; choose/lock indirect where required by your actual protocol.

Queries have id, lo and hi (signed 64-bit ints or null; non-null lo<=hi), target restore (old result), protect (baseline candidate result), or free (no result equality required but still valid search). A protect query on an invalid given sorter has no valid baseline and cannot be silently repaired. Match records compares the exact ordered (id,key,value) sequence, ids compares ordered ID sequence, set compares unordered ID membership (IDs are unique). Weaker matching deliberately allows order and/or payload changes. When differing keys/values or order matters, use records.

The current setting is always included even if absent from allowed; missing/empty options lock it. Each changed profile setting costs 1 (not per-row swaps). IDs 1..40 ASCII letters/digits/dot/underscore/hyphen, start alphanumeric; group/query IDs unique within their scopes. Groups 1..32, rows 0..512 per snapshot, queries 1..64/group, total old+candidate row count <=4096, total queries <=128, sum of query-count × (old+candidate row count) <=4096. Supplied sorter indices are bounded signed 32-bit integers (candidate length up to1024 allowed solely to diagnose stale lengths). JSON <=24MB. Duplicate/unknown keys, invalid data and invalid old sorter are rejected.

## Exact finite profile selection

For each group enumerate all allowed combinations of four settings, at most 4×2×2×2 = 32. Validate the sorter before every use, create its sorted keys, use binary insertion rank for each bound, and compare declared target observations against selected physical rows. Select the feasible profile with fewest changed settings; on ties use the named order in each domain above, with priority sorter, lower, upper, mapping (indirect before direct). Independent group minima add. Holds mean no feasible profile in this finite authorized family for the supplied snapshots; no arbitrary sort changes or query rewrites are attempted.

The receipt records old/candidate/reviewed rank bounds, neighbors (or null at edges), actual physical indices, selected rows, correctly indirect sorted-range IDs, added/removed IDs, same key/value sequences and changed payloads. mapping_differs is true when direct physical indices differ from the appropriate sorter slice, even if a weaker target comparison allows the result. Equal keys or equal values are insufficient to establish row identity. A ready result is specific to the finite declared snapshots and queries; do not generalize finite sample success to arbitrary future lookups.

The manifest includes the immutable candidate rows and their SHA-256 of canonical JSON, selected valid sorter, profile and expected result for each query. The native consumer revalidates the row hash, sorter validity and actual NumPy queries, but cannot independently establish that a claimed old target was correct. Check against the trusted original contract. SHA-256 provides consistency, not authentication.

## Verify and scope

In a fresh extraction move examples aside to regenerate them. The pure oracle needs only Python; the full oracle/fixtures/guards also need NumPy.

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

36 entirely synthetic contracts and actual exported/native-consumed JSON examples are included. Scope is 1D signed int64 ordered intervals only: no NaN, floats, complex/string keys, multi-column comparison, descending sort, arbitrary Python callbacks, approximate/nearest lookups, SQL, data modification or row identity inference. No files are uploaded or shared by the CLI. Actual production data, other NumPy builds and business demand are unverified.
