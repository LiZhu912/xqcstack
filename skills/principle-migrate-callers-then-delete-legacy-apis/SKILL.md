---
name: principle-migrate-callers-then-delete-legacy-apis
description: "Migrate callers and delete the old API in the same wave instead of preserving compatibility layers."
disable-model-invocation: true
---

# MIGRATE CALLERS THEN DELETE LEGACY APIS

new API? move EVERY caller and delete the old one in the same wave. no zombie APIs.

- Update tests to assert the new contract. delete tests that only protect old implementation details.

Applies when no external users depend on backward compatibility, the project can absorb a coordinated breaking change, and the new API is part of a simplification.
