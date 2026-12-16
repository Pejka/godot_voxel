# planet-game patches

Branch `planet-game` = upstream tag `v1.7` + these commits, one fix each, shaped so each can go upstream unchanged.
This file is fork-only (not for upstream). Build: see the game project's notes; tests need `voxel_tests=yes`.

| Commit subject | Why | Upstream status |
|---|---|---|
| Fix raycast distance on scaled terrains | `raycast()` distance was off by the terrain scale (squared ratio instead of ratio) | not reported |
| Fix raycast normal on scaled terrains | hit normal kept the scale (length != 1), wrong direction with non-uniform scale | not reported |
| Report island label overflow instead of crashing | `separate_floating_chunks` hard-crashed past 256 provisional labels; now errors and returns empty | not reported |
| Expose regenerate_area on VoxelLodTerrain | binds the existing `post_edit_modifiers` path: drops cached generated blocks in an area and re-meshes it on all LODs, so generator input changes (e.g. a heightmap image) show without stale LODs; edited blocks are kept. Checked by the planet game's melt probe (method missing on the unpatched build) | not reported |
| Walk loaded blocks when regenerating large areas | `clear_cached_blocks_in_voxel_area` and `process_changed_generated_areas` visited every block position in the box; for a whole-planet box that's hundreds of millions of empty slots (15 s + a 7 s frame). Now they walk the loaded blocks when there are fewer of them than positions: ~0 ms | not reported |

Known upstream issue, not patched: `test_voxel_buffer_metadata_gd` fails (fatal) in the GDExtension build at v1.7.
