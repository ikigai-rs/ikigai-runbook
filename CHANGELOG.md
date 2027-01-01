# Changelog

## 0.6.2

- Selection and Domain & range now use `match=fitted` to show only actions that fit the
  supplied types. Selection also shows the default list for a Person (ledger #4809).
- Raised the minimum ikigai-core version to 0.5.19 because older kernels reject the
  `match` argument on `urn:kernel:actions`. No data migration is needed.

## 0.6.0

- Moved to ikigai-core 0.5.7, which enables clean reuse by default.
