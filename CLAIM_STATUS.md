# CLAIM_STATUS

**Repository:** sunder-cleanroom-vsa-adapter  
**Classification:** RESEARCH  
**Claim Cap:** ≤1 (MODULE_SURFACE)  
**Lifecycle:** RESEARCH  
**Termination:** MET for RESEARCH class (name-only contract, tests, CI, documentation)  
**Date:** 2026-11-27  

## Summary

Claim-capped name-only surface contract (v0.1.1) between sunder `VSAMemory` (DEFAULT_DIM=4096, locked c7d4596) and sovereign-clean-room `CleanRoomVSAEngine` (DEFAULT_DIM=8192, names locked 4878918).

Does not import either package, bind vectors, or claim algebraic isomorphism. The contract records the dim mismatch (4096 ≠ 8192) and maps shared names `bind`/`unbind`/`similarity` as NAME_ONLY. `register`/`query` remain unmapped.

Closes Q-FUNC-002 from adl-function-census.

## Evidence

- Deterministic contract in `adapter/contract.py` and `adapter/surfaces.py`.
- Validation and tests in `tests/` (pytest).
- CI workflow `.github/workflows/ci.yml` runs engine + pytest.
- README documents claim boundaries and forbidden claims.
- No runtime interop, no production claims.

## Forbidden Claims

runtime_import_of_sunder, runtime_import_of_clean_room_vsa, vector_isomorphism_proven, default_dim_equivalence, agent_cross_repo_works, codebook_seed_equivalence.

## Related

sunder, sovereign-clean-room (not dependencies), adl-function-census, ADL-Governance.

Governing source: https://github.com/beyond-repair/ADL-Governance
