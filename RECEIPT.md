# RECEIPT: how `3dskinlayers-1.0.0.hmod` was built

**Package:** `3dskinlayers-1.0.0.hmod`, 13,581 bytes,
SHA-256 `d2c8566077a50b0708bf7b66f24a819f767d5ddd7877a78ef8fde82a7b825c28`, unsigned,
pinned to Horizon `f00125f61f794aaa3d4e950d301f353b35b6ee3d`, mixins `e59da9094f0c2fdda6c627fe9eff22dec6a906f0`,
mod API 0.2, game 26.3.

**Source revision:** `main` at `48321749e54622b1ba289a03a0503c78a8bdb667`. Every file the package carries is byte-identical to this tree
(verified after the build). The package's `Cargo.lock` is the dependency resolution the build itself
wrote (8845 B, horizon-mod-api and its dependency tree included).

**Toolchain:** rustc/cargo 1.99.1 (58cf8f9c3 2026-10-13), the SDK's pinned toolchain; the SDK staged
into `.horizon/sdk/api` at the pinned revision.

**Commands and result**

```text
cargo build -j 1   # BUILD_EXIT=0
cargo test  -j 1   # TEST_EXIT=0, 16 passed; 0 failed
```

Tests green on the packaged tree:

```text
layers::tests::empty_face_is_absent
layers::tests::face_rects_match_atlas_layout
layers::tests::full_face_is_one_quad
layers::tests::horizontal_runs_merge
layers::tests::opaque_all_merges_to_one_quad_per_face
layers::tests::quad_count_counts_merged_quads
layers::tests::separate_rows_of_different_widths_do_not_merge
layers::tests::transparent_part_has_no_geometry
tests::animation_gated_by_config
tests::default_config_matches_upstream_defaults
tests::empty_overlay_yields_no_parts
tests::every_part_spec_present_once
tests::first_person_default_hidden
tests::full_skin_produces_geometry_for_all_parts
tests::master_switch_disables_everything
tests::per_part_toggle_gates_rebuild
```

**Contents of the package** (SHA-256 of every file inside the archive):

| file | bytes | sha256 |
| --- | --- | --- |
| `Cargo.lock` | 8845 | `511c74c05c0cddce3bc25968786e43d4729974bf4d1181954d538fd398faa0a6` |
| `Cargo.toml` | 379 | `58ed5750735d128728230a8b603f34b8fbde4f7d8a0f56836dd4092047a338a7` |
| `LICENSE` | 7048 | `a2010f343487d3f7618affe54f789f5487602331c0a8d03f49e9a7c547cf0499` |
| `README.md` | 2013 | `57280a1a83ecb6e477b070444e28990c2ed072632f4992cbfa1ca3968e3b2d3e` |
| `horizon-mod.toml` | 2064 | `b6d2a4a6518ca9c8fe29eb158a39e37d64a8cc8116f70a28c4c9df6519223c43` |
| `src/layers.rs` | 9613 | `8973f32c1893bf120a2cf0b7eca888e5b3a346d53ce64c5147907e1d3eb526ed` |
| `src/lib.rs` | 6599 | `79fcb67e6a2b4e234ab994b6a21362800397fa3256d1cf4d5b590ab69f09ac9e` |

**Licence and artwork:** the port is CC0-1.0 (LICENSE carried in the package). The registry icon is
original artwork drawn for this port, not a copy of upstream's asset.
