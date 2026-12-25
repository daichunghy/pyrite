- **Saving a task no longer deletes `metadata: null`** from its file. Other
  non-mapping values of `metadata:` were already written back; `null` now is
  too, as it is for custom entry types. (#2751)
