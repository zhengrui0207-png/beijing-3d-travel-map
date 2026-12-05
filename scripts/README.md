# scripts 目录索引

这些脚本用于重建与校验地图资产；运行现成地图不需要 Blender、外部生成服务或这些脚本。
需要 Blender 的脚本用 `blender --background --disable-autoexec --python <脚本>` 运行；纯 Python 脚本直接 `python3 <脚本>` 运行。

## 其他

| 脚本 | 作用 |
| --- | --- |
| `assemble_taihe_scene.py` | Save a separate, attributed Blender scene with the integrated authored roof. |
| `beihai_annex_architecture.py` | Four ancillary buildings, on preserved OSM polygons; elevations inferred. |
| `beihai_platforms.py` | Two tower terraces constrained by OSM paved loops; geometry is inferred. |
| `beihai_qingxiao_architecture.py` | Qingxiao pavilion: two storeys / seven bays / upper gallery from Xicheng archive. |
| `beihai_stairs.py` | OSM stair axes/counts with SRTM-derived elevations, not surveyed stair heights. |
| `beihai_yuexin_architecture.py` | Yuexin hall: OSM plan + official park architectural description, not survey. |
| `blender_route_assets.py` | Imported and called inside the live Blender session through Blender MCP. |
| `blender_urban_assets.py` | Build OSM district architecture inside the live Blender MCP session. |
| `courtyard_architecture.py` | Photo-informed ancillary halls on the actual OSM footprints. |
| `finalize_scene.py` | （见脚本内说明） |
| `generate_route_landmarks.py` | Run the explicitly approved plans, saving one result per asset without rerolls. |
| `import_taihe_roof.py` | Align TRNKL's CC BY 4.0 Taihe upper roof without nonuniform stretching. |
| `refine_beihai_stupa.py` | Retain existing photo-derived lower stupa and rebuild the damaged spire. |
| `tourism_data.py` | Curated visitor stops, anchored to the same cached OSM dataset as the city. |
| `urban_facades.py` | Footprint-aligned facade coordinates; layouts are illustrative, source storeys retained. |
| `urban_semantics.py` | Conservative OSM part semantics. Geometry association is done by the caller. |

## 校验与审计

| 脚本 | 作用 |
| --- | --- |
| `audit_landmark_coverage.py` | Asset coverage inventory only, deliberately not a claim of visual fidelity. |
| `plan_landmark_generation.py` | Prepare the reviewable photo manifest and free Tripo dry runs. Never generates. |
| `validate_art.py` | （见脚本内说明） |
| `validate_cathedral.py` | Verify real exported-source mesh openings and silhouette, independently of recipe counts. |
| `validate_circular_mound.py` | （见脚本内说明） |
| `validate_confucius.py` | Check actual mesh openings, finite coordinates, footprint and duplicate polygons. |
| `validate_corridor_passages.py` | （见脚本内说明） |
| `validate_duanmen_assets.py` | Verify temple export metadata against model scale and LOD contracts. |
| `validate_duanmen_portals.py` | Run inside Blender: actual mesh ray tests, independent of model metadata. |
| `validate_echo_court.py` | （见脚本内说明） |
| `validate_imperial_vault.py` | （见脚本内说明） |
| `validate_infill_detail.py` | Check outline-safe parapets with a concave courtyard and shallow gable ridge. |
| `validate_overture_fill.py` | Check footprint geometry and exported compressed model packaging independently. |
| `validate_qianmen.py` | Ray checks against actual Blender meshes, not the model recipe alone. |
| `validate_route_landmarks.py` | Verify route coverage and the actual exported binary assets. |
| `validate_tiananmen_assets.py` | Verify temple export metadata against model scale and LOD contracts. |
| `validate_tiantan_assets.py` | Verify temple export metadata against model scale and LOD contracts. |
| `validate_tiantan_gates.py` | （见脚本内说明） |
| `validate_urban_assets.py` | Check delivered GLBs: bounds, UVs, finite coordinates, district coverage. |
| `validate_urban_ground.py` | Independent spatial invariants over every inferred sidewalk top triangle. |
| `validate_urban_semantics.py` | （见脚本内说明） |
| `validate_yinding_detail.py` | （见脚本内说明） |
| `verify_assets.py` | （见脚本内说明） |

## 模型构建与渲染

| 脚本 | 作用 |
| --- | --- |
| `build_art_detail.py` | National Art Museum: photo-informed stepped pavilion and open colonnades. |
| `build_atlas_tree.py` | Reusable textured tree for the illustrated atlas, authored in live Blender. |
| `build_axis_courts.py` | OSM-anchored imperial approach courts, photo-informed, dimensions partly inferred. |
| `build_beihai_temples.py` | Five Yong'an Temple halls on OSM footprints. Photo-informed, not survey geometry. |
| `build_beihai_terrain.py` | （见脚本内说明） |
| `build_blender.py` | （见脚本内说明） |
| `build_cartographic_landscape.py` | Decorative planting constrained to cached OSM green areas and road verges. |
| `build_cathedral_detail.py` | Wangfujing East Church: photo-informed exterior, mapped footprint, inferred elevations. |
| `build_circular_mound.py` | Circular Mound: real tier dimensions, cardinal stairs, perforated marble rails and mapped enclosures. |
| `build_confucius_detail.py` | Beijing Dacheng Hall, photograph-informed reconstruction, not a measured replica. |
| `build_duanmen_detail.py` | Duanmen: photo-informed reconstruction, not a surveyed conservation model. |
| `build_echo_court.py` | Echo Wall court: mapped plan, documented wall dimensions, inferred architectural details. |
| `build_imperial_vault.py` | Imperial Vault, photo-informed exterior on its original OSM anchor, metres internally. |
| `build_infill_detail.py` | Run in live Blender via MCP. Each tile can be exported independently. |
| `build_landmark_gallery.py` | （见脚本内说明） |
| `build_overture_fill.py` | Blender MCP export of conservative Overture building infill, spatially batched. |
| `build_palace.py` | Build a georeferenced, artist-authored Forbidden City asset with 2 streamed LODs. |
| `build_qianmen_detail.py` | Photo-informed Zhengyangmen pair. Metres internally, map units = 100 m. |
| `build_tiananmen_detail.py` | Photo-informed Tiananmen, local metres; map units = 100 m. |
| `build_tiantan_corridor.py` | Photo-informed 72-bay corridor; mapped axis retained, inferred roof/column details. |
| `build_tiantan_detail.py` | Photo-informed Hall of Prayer reconstruction. Metres internally; glTF in 100 m map units. |
| `build_tiantan_gates.py` | Photo-informed Chengzhen gatehouse and inner/outer northern Lingxing gates. |
| `build_urban_ground.py` | Blender MCP build of cached OSM land-cover polygons and inferred roadside curbs. |
| `build_wumen_detail.py` | Photo-informed Wumen: DPM main hall proportions; OSM geographic plan. |
| `build_yinding_detail.py` | Photo-informed Yinding Bridge. Horizontal axis from OSM way 816148132. |
| `prepare_art.py` | （见脚本内说明） |
| `prepare_axis_courts.py` | （见脚本内说明） |
| `prepare_beihai_annexes.py` | Footprint-faithful ancillary roof mesh. Untagged elevations remain estimated. |
| `prepare_beihai_terrain.py` | Local SRTM-derived terrain; coastline tapered to match flat-city reference. |
| `prepare_cathedral.py` | （见脚本内说明） |
| `prepare_circular_mound.py` | Mapped enclosure and documented terrace dimensions; no survey precision implied. |
| `prepare_confucius.py` | Anchor Beijing Dacheng Hall to its mapped footprint; keep source uncertainty explicit. |
| `prepare_confucius_font.py` | Prepare a user-provided CJK font for local Blender rebuilding; never bundle the font. |
| `prepare_duanmen_font.py` | （见脚本内说明） |
| `prepare_echo_court.py` | （见脚本内说明） |
| `prepare_geometry.py` | Project OSM geometry to a local metric plane; preserve footprints and holes. |
| `prepare_infill_detail.py` | Inferred construction trim on existing Overture footprints, not surveyed detail. |
| `prepare_overture_fill.py` | Conservative non-overlapping infill from Overture/East Asian building footprints. |
| `prepare_qianmen.py` | Anchors from cached OSM; architectural dimensions from published records. |
| `prepare_taihe_replacement.py` | Separate the old Taihe upper roof into named fallback nodes, staging only. |
| `prepare_tiananmen_font.py` | （见脚本内说明） |
| `prepare_tiantan_corridor.py` | （见脚本内说明） |
| `prepare_tiantan_gates.py` | （见脚本内说明） |
| `prepare_urban_geometry.py` | Use the same cached OSM footprint selection as the base city. |
| `prepare_urban_ground.py` | Restore mapped urban land cover from the unfiltered cached OSM XML tiles. |
| `prepare_wumen.py` | （见脚本内说明） |
| `prepare_yinding_materials.py` | Prepare synthesized stone grain and a three-glyph local font for Blender. |
| `render_8k.py` | （见脚本内说明） |
| `render_art.py` | （见脚本内说明） |
| `render_axis_courts.py` | （见脚本内说明） |
| `render_beihai_detail.py` | （见脚本内说明） |
| `render_beihai_qingxiao.py` | （见脚本内说明） |
| `render_beihai_temples.py` | （见脚本内说明） |
| `render_beihai_yuexin.py` | （见脚本内说明） |
| `render_cathedral.py` | （见脚本内说明） |
| `render_circular_mound.py` | （见脚本内说明） |
| `render_confucius.py` | （见脚本内说明） |
| `render_duanmen_detail.py` | （见脚本内说明） |
| `render_echo_court.py` | （见脚本内说明） |
| `render_imperial_vault.py` | （见脚本内说明） |
| `render_infill_detail.py` | Neutral construction study of one geographic district; not photo-real reconstruction. |
| `render_lingxing_gates.py` | （见脚本内说明） |
| `render_preview.py` | （见脚本内说明） |
| `render_qianmen.py` | （见脚本内说明） |
| `render_temple_courtyard.py` | Compose restored ancillary halls and the detailed prayer hall for a Blender review render. |
| `render_tiananmen_detail.py` | （见脚本内说明） |
| `render_tiantan_corridor.py` | （见脚本内说明） |
| `render_tiantan_detail.py` | （见脚本内说明） |
| `render_tiantan_gates.py` | （见脚本内说明） |
| `render_wumen.py` | （见脚本内说明） |
| `render_yinding_detail.py` | （见脚本内说明） |

## 集成、发布与数据获取

| 脚本 | 作用 |
| --- | --- |
| `download_assets.py` | Fetch and verify the model/data release without credentials or third-party modules. |
| `download_landmark_candidates.py` | （见脚本内说明） |
| `exclude_mound_infill.py` | Remove imagery-inferred sheds that overlap the newly reconstructed ceremonial court. |
| `fetch_osm.py` | （见脚本内说明） |
| `fetch_osm_tiles.py` | Read-only cached fallback through the official OSM map API. |
| `find_landmark_references.py` | （见脚本内说明） |
| `integrate_art.py` | Place the museum LODs on the OSM footprint, retaining inferred-elevation disclosure. |
| `integrate_axis_courts.py` | （见脚本内说明） |
| `integrate_cathedral.py` | Publish the photo-informed East Church at its mapped west-facing anchor. |
| `integrate_circular_mound.py` | （见脚本内说明） |
| `integrate_confucius.py` | Integrate the principal Dacheng Hall with explicit reconstruction limitations. |
| `integrate_duanmen_detail.py` | （见脚本内说明） |
| `integrate_echo_court.py` | （见脚本内说明） |
| `integrate_imperial_vault.py` | （见脚本内说明） |
| `integrate_qianmen.py` | （见脚本内说明） |
| `integrate_tiananmen_detail.py` | （见脚本内说明） |
| `integrate_tiantan_corridor.py` | （见脚本内说明） |
| `integrate_tiantan_gates.py` | （见脚本内说明） |
| `integrate_wumen.py` | （见脚本内说明） |
| `integrate_yinding_detail.py` | （见脚本内说明） |
| `normalize_landmarks.py` | （见脚本内说明） |
| `package_release.py` | Package an existing complete atlas checkout; excludes keys, caches and generation jobs. |
| `publish_route_landmarks.py` | Publish only locally processed assets, including source attribution and billing. |
| `publish_taihe_roof.py` | Publish inspected, locally converted CC BY roof assets and their attribution. |

## 局部重建

| 脚本 | 作用 |
| --- | --- |
| `rebuild_art_tile.py` | （见脚本内说明） |
| `rebuild_axis_courts_tiles.py` | Regenerate affected urban trim tiles while retaining the full existing manifest. |
| `rebuild_boundary_wall_materials.py` | Rebuild only the OSM shell after separating boundary walls from facades. |
| `rebuild_cathedral_tile.py` | （见脚本内说明） |
| `rebuild_confucius_tile.py` | （见脚本内说明） |
| `rebuild_corridor_tile.py` | （见脚本内说明） |
| `rebuild_mound_infill.py` | （见脚本内说明） |
| `rebuild_qianmen_tile.py` | （见脚本内说明） |
| `rebuild_urban_facades.py` | Only shell UV/material grouping changes; preserve existing streamed detail tiles. |
| `rebuild_vault_tile.py` | （见脚本内说明） |
| `rebuild_wumen_tiles.py` | Regenerate affected urban trim tiles while retaining the full existing manifest. |
