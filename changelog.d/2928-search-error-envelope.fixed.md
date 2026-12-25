- **A failed `pyrite search` in a machine format now answers the standard error
  shape.** It adds `error_code: INTERNAL_ERROR`, `retryable: false` and a
  `suggestion`; `error`, `error_type`, `query`, `count` and `results` are
  unchanged. (#2928)
