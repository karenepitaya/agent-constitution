# Testing

What plausible defect could still pass this check? <!-- R2 -->

- Derive expectations from a requirement, independent example or domain fact. Label a record of current behavior as characterization. It cannot by itself establish intended behavior. <!-- P13 -->
- For a bug, reproduce the original failure when feasible. Check that it fails for the relevant reason and passes after the fix. Otherwise use a discriminating case or comparison and explain the limit. Never damage shared work to manufacture a failing run. <!-- P13, P15 -->
- Exercise the behavior at issue. Doubles can isolate a dependency, but cannot verify the dependency they replace. Distinguish local checks from authorized integration and user-facing acceptance. <!-- P13, P18 -->
- Isolate fixtures and clean up test state. Use synthetic or approved sanitized data. Keep credentials and private payloads out of fixtures, recordings and reports. Live changes need separate authority. <!-- P14, P17 -->
- Investigate intermittent failures. Keep the original observation visible even if a retry passes. Give any quarantine an owner and a review point. <!-- P13, P18 -->
