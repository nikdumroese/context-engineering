# Context Tree

<!--
  Loaded via static track at session start (~200 tokens).
  Maps the repo's knowledge chunks so Claude routes to the right one
  without scanning directories.

  Format rules:
  - One section per top-level domain dir
  - List chunk IDs (not file paths) — IDs map to _memory-scores.json if used
  - Max 2 levels of nesting
  - Keep total file ≤50 lines / ~200 tokens
  - Update whenever a new chunk is added
-->

root/
  identity: [repo-name]-identity, [repo-name]-summary
  live: state-of-repo, canonical-terminology

[domain-A]/
  [subdomain-1]: [chunk-a1], [chunk-a2]
  [subdomain-2]: [chunk-a3], [chunk-a4]

[domain-B]/
  [subdomain-1]: [chunk-b1], [chunk-b2]
  [subdomain-2]: [chunk-b3]

[domain-C]/
  [chunk-c1], [chunk-c2], [chunk-c3]

scripts/
  queries: [query-a], [query-b]
  schemas: [schema-a], [schema-b]

context/
  (catch-all for unclassified docs)
