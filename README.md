# Corridor Touring Sedan & Field Station Wagon (`station-wagon-field-car`)

> **Work-Packet:** `POIESIS-WP-VEH-02` · **Organization:** [`qualia-poiesis/station-wagon-field-car`](https://github.com/qualia-poiesis/station-wagon-field-car) · **DID:** `did:q42:design:station_wagon_field_car`
> **Domain:** Made World ("World of Man" — Permissive Commons Cooperative Equipment & Civic Infrastructure)
> **Moral & Material Rights:** Protected under UDHR Article 27(2) and ICESCR Article 15(1)(c) (`inalienableMoralRights: true`).

![Corridor Touring Sedan & Field Station Wagon Three-Quarter Preview](previews/three-quarter-view-assumed.png)

## 1. Design Overview & Provenance

- **Class:** `made:PassengerVehicle`
- **SI Dimensions:** `3.04 m (L) × 1.78 m (W) × 1.42 m (H)` · **Mass:** `1620.0 kg`
- **Extraction & Upgrade Lineage:** Extracted & upgraded from C:/github/poiesis/game-demo/crates/rolling-commons-shell/src/{vehicles.rs,vehicle_cabins.rs,vehicle_exterior.rs} (rig car-trailer).

## 2. Authored Sub-Assemblies & Multi-Clip Kinetics (`43` parts, `56` morphism calls)

### Authored Animation Clips & Kinematic Channels (`NLA`, `IK`, `Keyframes`, `Motor FTI`, `XPBD`)
- **`corridor_cruising_wheel_and_damper_cycle`** (1.8s @ 30 fps, loop=`True`): Touring Wheel Spin & Independent Strut Damper Oscillation
- **`front_steering_and_cornering_roll`** (2.2s @ 30 fps, loop=`True`): Front Wheel Steering Angle & Cornering Chassis Roll
- **`hood_and_tailgate_inspection_open`** (3.0s @ 24 fps, loop=`False`): Front Engine Hood & Rear Station-Wagon Cargo Access
- **`rooftop_telemetry_pod_calibration`** (2.5s @ 24 fps, loop=`True`): Roof Solar Telemetry Pod Pitch & Mesh Handshake

## 3. Holographic 10D v2 & 7-Layer Multi-Scale Architecture (`L0`–`L6`)

- **`manifest.q42.yaml`**: `yaml-ld-q42/v2` declaring `L0` (Macro Assembly) through `L6` (`L6_QuantumPhysics`).
- **`dist/station-wagon-field-car.hmc`**: Bundled Hypermedia Container.
- **`dist/station-wagon-field-car.10d` & `dist/station-wagon-field-car-pbr.10d`**: Holographic 10D v2 manifolds (`HOLO` `0x0306` + `MID2` + `PROC`).
- **`dist/station-wagon-field-car-material.m64` & `dist/station-wagon-field-car-field.emf`**: Matter-64 physical constitutive LUT and `Q42EMF64` field.
- **`dist/artefact.q42` & `dist/index.q42`**: Sealed 6-column `NQuin` graphs compiled from `ontology/artefact.n3` and `manifest.q42.yaml`.

## 4. Model Completion Disclosure

In accordance with `model-completion-claims.md`, `dossier/claims.json` records `"reported_status": "incomplete"` pending full 193-row catalogue deliverable enumeration (`CAT-001`..`CAT-193`) across `film`, `open_world_game`, and `cartoon` targets and human visual acceptance review.
