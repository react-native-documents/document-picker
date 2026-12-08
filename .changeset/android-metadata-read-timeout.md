---
"@react-native-documents/picker": patch
---

fix(android): time out the metadata read of picked files, so a provider that never answers does not block later `pick()` calls with `ASYNC_OP_IN_PROGRESS`
