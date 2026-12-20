# Changelog

## [0.8.0] - 2026-12-20

### Added
- Next-level hybrid path optimizations
- Enhanced rotation and remaining helpers
- Improved status reporting for quantum readiness
- New docs for upgrade path
- Contribution markers for tracking
- Version bump to 0.8.0

### Changed
- Package version and description
- README status and what's new section

## [0.7.1] - 2026-11-11

### Added
- `commitment_bytes()` helper on HybridKeyManager
- remaining count in export_public
- CLI prints commitment, remaining, and status on generate
- BITCOIN_INTEGRATION.md
- SPHINCS_SKETCH.md
- Edge case tests
- pretty_public() helper
- format_commitment() in utils
- get_version() classmethod
- sign_count() tracker
- reset_sign_count() educational helper
- get_status() summary helper
- export_status_json() helper
- is_hybrid_capable() helper
- leaf_count property
- used_leaves_estimate() helper
- remaining_percent() helper
- is_low_remaining() helper
- needs_rotation() helper
- Version bump to 0.7.1

### Changed
- Export version string
- Package version
- Better error messages on exhausted keys

## [0.7.0] - 2026-11-11

### Added
- Improved WOTS: size estimation helper, clearer constants, better checksum docs
- MerkleLamport: stronger index validation, better error handling, proof checks
- CLI v0.7: improved error handling, updated help, try/except guards
- Persistence sketches module (`persistence.py`) — educational public export only
- Tests for WOTS size, Merkle validation, hybrid version (`tests/test_v07.py`)
- New example `examples/v07_demo.py`
- Expanded API.md, PERFORMANCE.md, SIDECHANNEL.md
- Side-channel resistance guidance

### Changed
- HybridKeyManager exports version 0.7.0
- Package __init__ exports persistence helpers
- README, ROADMAP, SECURITY updated for next level

## [0.6.0] - 2026-11-07

### Added
- Full CLI: generate / sign / verify
- `sign_hybrid()` / `verify_hybrid()` requiring both classical + quantum
- Benchmark example (`examples/benchmark.py`)
- Dockerfile for quick demo
- docs/ROADMAP.md, COMPARISON.md, INTEGRATION.md
- Enhanced serialize helpers
- Hybrid signing tests
- Version bump and packaging polish

### Changed
- HybridKeyManager export version 0.6.0
- Better CLI argument handling

## [0.5.0] - 2026-11-04

### Added
- CLI entry point (`quantumarmor generate`)
- Expanded pytest suite (`tests/test_advanced.py`)
- Bitcoin OP_RETURN commitment example
- SECURITY.md, ARCHITECTURE.md, CONTRIBUTING.md, PERFORMANCE.md
- GitHub Actions CI (Python 3.9–3.12)
- .gitignore and packaging improvements
- `export_commitment()` helper
- Version export in public info

### Changed
- Bumped version to 0.5.0
- Updated README structure and quick start

## [0.4.0] - 2026-10-21

### Added
- WOTS (Winternitz) support for smaller signatures
- `use_wots=True` option

## [0.3.0] - 2026-10-19

### Added
- Merkle-Lamport multi-use under single root
- Proper src/ package layout

## [0.2.0] / earlier

- Initial Lamport + hybrid ECDSA reference
