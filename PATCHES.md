# planet-game patches

Branch `planet-game` = upstream tag `v1.7` + these commits, one fix each, shaped so each can go upstream unchanged.
This file is fork-only (not for upstream). Build: see the game project's notes; tests need `voxel_tests=yes`.

| Commit subject | Why | Upstream status |
|---|---|---|
| Fix raycast distance on scaled terrains | `raycast()` distance was off by the terrain scale (squared ratio instead of ratio) | not reported |
| Fix raycast normal on scaled terrains | hit normal kept the scale (length != 1), wrong direction with non-uniform scale | not reported |
| Report island label overflow instead of crashing | `separate_floating_chunks` hard-crashed past 256 provisional labels; now errors and returns empty | not reported |

Known upstream issue, not patched: `test_voxel_buffer_metadata_gd` fails (fatal) in the GDExtension build at v1.7.
