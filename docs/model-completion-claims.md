<!-- Copyright (c) 2026 Timothy Charles Holborn. Licensed under CC BY-NC-ND 4.0 -->
# Model Completion Claims — `station-wagon-field-car`

- **Timestamp (UTC):** `2026-12-29T00:53:56.572656+00:00`
- **Maturity Tier:** `M1` (Track B `SOTA-11` verified binary upgrade; human art review pending)
- **Art Approval:** `"PENDING_HUMAN_REVIEW"` (never self-awarded)
- **License / Policy:** `CC-BY-NC-ND-4.0` / `PC-PAYDOWN-1.0`

## Artifact SHA-256 & Metrics
- **Primary Runtime `.10d`:** `dist/station-wagon-field-car-pbr.10d` (`2c17f698406909336d0e8d379a7d064cb46abb4d819ec6868a490e5dc5e0b8b2`, `266752` B, `non_render_ratio=0.0`)
- **Sealed `.hmc` (`QBDL` v1):** `dist/station-wagon-field-car.hmc` (`05b86fbfedcc7af243e8bb93fa0b12462a7895e040ff28caaf80f7bcbfd03ff3`, `39460864` B, `ktx2_count=6`, `res=1024x1024`)
- **Geometry:** `6398` verts, `12624` tris, `dims=[1.82, 1.5, 4.77]`, `min_y=0.0`
- **UV Coverage:** `u=[0.072, 0.928]`, `v=[0.02, 0.98]` (`96.0%` V)
- **Materials:** `2` (`MAT5` unit factor lock `base_color=[1,1,1,1]`, `roughness=1.0`, `TXVR 0x0412`)
- **Skeletal Rig:** `has_skl2=True`

## Delivery Targets (`REQ-ASSET-01`)
| Target | Path | Status | Evidence |
|---|---|---|---|
| **Open Master (Editable)** | `dist/open-master/station-wagon-field-car-open-master.json` | Sealed | `master_10d` + source `.vibe` + `.qar` backup |
| **Film (`H5`)** | `dist/derivatives/station-wagon-field-car-film-h5.10d` | Generated | `sha256=402b004a63348830...` |
| **Open-World Game (`H4` slim)** | `dist/derivatives/station-wagon-field-car-game-h4-slim.10d` | Generated | `sha256=2c17f69840690933...` |
| **Cartoon (Stylized)** | `dist/derivatives/station-wagon-field-car-cartoon.10d` | Generated | `sha256=834907a5b4da6ec9...` |

## Honest Open IDs
- `HG-4`: Human visual art acceptance (`art_approval: "PENDING_HUMAN_REVIEW"`).
- Note: Procedural PBR texture synthesis / neural-v2 promotion completed; hero photogrammetry/sculpting polish remains open for human art-director sign-off.
