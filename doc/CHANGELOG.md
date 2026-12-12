# Changelog

All notable changes to Lipix SLAM (fork of the ROS 2 port of [hku-mars/FAST_LIO](https://github.com/hku-mars/FAST_LIO))
are recorded here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Add an entry to **Unreleased** with every change, and move it under a dated heading when it is merged or released.

Base: upstream `2fffc57` ("fix: #65 Fix typo in add_action for config file"), branch `ros2`.

## Status

| Item | State |
|---|---|
| Builds on ROS 2 Jazzy / Ubuntu 24.04 | Done (verified on the Lipix PC) |
| Livox MID-360S config and launch default | Done (`config/mid360s.yaml`) |
| Install guide | Done ([INSTALL.md](INSTALL.md)); one full run on a clean machine still open |
| Full map saved to disk | Done in code, builds; **not yet confirmed on a live run or bag** |
| LiDAR–IMU calibration (extrinsic, time offset) | **Open**: factory extrinsic and offset `0.0` in use; LI-Init runs pending |

## [Unreleased] — branch `lipix/jazzy-mid360s`

### Fixed

- **The full map was never saved.** Upstream ships with the code that collects each frame for
  saving commented out (`publish_frame_world()` in `src/laserMapping.cpp`). The save at shutdown
  therefore always had an empty cloud, and `PCD/scans.pcd` was never written. The block is enabled
  again. Details: [MAP_SAVING.md](MAP_SAVING.md).

### Changed

- **Map files are saved per run, as in the internal prototype:**
  `<save_dir>/P<HHMM_DDMMYY>/scan_N.pcd` every `interval` frames, and `scan_last.pcd` at shutdown.
  Previously: `PCD/scans_N.pcd` and `PCD/scans.pcd` in the source folder, overwritten by the next run.
- `config/mid360s.yaml`: `pcd_save.interval` `-1` → `200`, so memory is freed every 200 frames
  (about 20 s) instead of holding the whole run.

### Added

- Parameter `pcd_save.save_dir` (default `~/LIDAR_STORAGE/PCD_FILE`, `~` expanded). Replaces the
  prototype's path, which was hard-coded to one user's home folder.
- The run folder is created before every write, including the shutdown write. In the prototype, a
  run stopped before the first interval file tried to write to the filesystem root and lost its data.
- [MAP_SAVING.md](MAP_SAVING.md): saving settings, output layout, recording and replaying bags,
  comparison with upstream and the prototype, time-offset status.
- [FINDINGS.md](FINDINGS.md): the full investigation: evidence that upstream disabled saving, the
  `map_save` service limits, prototype changes and defects, time-offset provenance and decision.
- This changelog.

### Not taken from the prototype

Recorded so the difference is a decision, not an oversight:

- `time_offset_lidar_to_imu: -0.021138`: kept at `0.0` until LI-Init calibration of this sensor
  (see [MAP_SAVING.md](MAP_SAVING.md), section 7).
- Calibrated extrinsics (commented out in the prototype): about 60° tilt, not this mounting.
- `publish.map_en: false`: kept `true`, so `/Laser_map` is published for RViz.
- Changes the prototype has only because it is based on an older upstream (`a4743b0`): C++14,
  older Livox PointCloud2 field handling, launch-file typo. This repo already has the newer upstream versions.

### Docs

- [INSTALL.md](INSTALL.md) section 6 (save the map and record data) and section 7 (calibration) updated to match.
- `README.md`: links to the map-saving guide and this changelog.

## 2026-12-12

### Added

- `config/mid360s.yaml`: Livox MID-360S with its built-in IMU, starting from the `mid360.yaml` values
  used on the Lipix test PC (`013eb7b`).
- `doc/INSTALL.md`: install guide for Ubuntu 24.04 and ROS 2 Jazzy: Livox-SDK2, network,
  livox_ros_driver2, build, run, field unit settings (`013eb7b`, updated in `8ff7e74`).

### Changed

- `launch/mapping.launch.py`: default `config_file` `mid360.yaml` → `mid360s.yaml` (`013eb7b`).
- `README.md`: pointer to the Lipix install guide (`013eb7b`).
