---
"@code-id-labs/store": patch
---

Optimize `diffSnapshot` for empty-to-populated and bulk array updates: fall back to replacing the whole array as a single `setData` key when transitioning from `[]` or when `>= 8` items and `>= 50%` of the array changed, avoiding dozens/hundreds of indexed path mutations while keeping surgical bracket-path diffs for small edits and pagination appends.
