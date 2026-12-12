# Investigation findings: map saving, prototype comparison, time offset

Date: 2026-12-12. Branch: `lipix/jazzy-mid360s`.

This records what was checked, what was found, the evidence, and what was decided. The resulting
changes are in [CHANGELOG.md](CHANGELOG.md). How to use the result: [MAP_SAVING.md](MAP_SAVING.md).

Three code bases were compared:

| Name used here | Source | Commit | Based on |
|---|---|---|---|
| **Upstream** | ROS 2 port of FAST-LIO, branch `ros2` | `2fffc57` | — |
| **Prototype** | internal Lipix prototype repository, branch `ROS2_dev` | `6464a63` | hku-mars FAST_LIO ROS2 `a4743b0`, an older upstream |
| **Lipix SLAM** | this repository, branch `lipix/jazzy-mid360s` | `8ff7e74` + uncommitted changes | upstream `2fffc57` |

## 1. Starting point

A team note said:

> The current code does not save a full map. The part that writes PCD/scans.pcd is switched off in
> laserMapping.cpp. Record the sensor data while mapping, so the map can be rebuilt after the fix.

The question was whether the cause is a configuration setting or the code.

## 2. Finding 1: the configuration was correct

- `launch/mapping.launch.py` loads `config/mid360s.yaml` by default.
- `mid360s.yaml` already had `pcd_save.pcd_save_en: true` and `pcd_save.interval: -1`.
- All six configs (`avia`, `horizon`, `mid360`, `mid360s`, `ouster64`, `velodyne`) had `pcd_save_en: true`.
- The installed copy (`install/fast_lio/share/fast_lio/config/mid360s.yaml`) matched the source.

No configuration change could turn saving on. The cause had to be in the code.

## 3. Finding 2: upstream ships with map collection commented out

`src/laserMapping.cpp` has two parts for saving:

1. **Collect**, in `publish_frame_world()`: for each frame, if `pcd_save_en`, move the motion-corrected
   scan (`feats_undistort`) into the world frame and append it to `pcl_wait_save`. Every `interval`
   frames, write `PCD/scans_N.pcd` and clear the buffer.
2. **Write at shutdown**, in `main()` after `rclcpp::spin()` returns: if `pcl_wait_save` is not empty
   and `pcd_save_en`, write `PCD/scans.pcd`.

Part 1 was wrapped in `/* ... */`. So:

- `pcl_wait_save` never received a point;
- the condition in part 2 (`pcl_wait_save->size() > 0`) was always false;
- `PCD/scans.pcd` was never written, and no message was printed. It failed silently.

Evidence that this came from upstream and was not a Lipix change:

| Version | Collect block |
|---|---|
| Upstream `2fffc57` | commented out |
| Older upstream `a4743b0` (prototype base) | commented out |
| Lipix SLAM `8ff7e74` (before this fix) | commented out |
| Prototype `6464a63` | **enabled** |

Lipix commits `013eb7b` and `8ff7e74` touched only `config/mid360s.yaml`, `doc/INSTALL.md`, `README.md`
and the launch default. They did not change `laserMapping.cpp`.

The upstream code comment warns that saving "will influence the real-time performance" and needs
enough memory. That is the likely reason it was disabled there.

Side findings in the same area:

- **Saving needs `publish.scan_publish_en: true`.** `publish_frame_world()` is only called when the scan
  publisher is on, so turning that off also turns off saving.
- The package `PCD/` folder held only a stray 2-byte file named `1`. No map had ever been written there.

## 4. Finding 3: the `map_save` service does not give a full map either

The node has a `map_save` service (`std_srvs/srv/Trigger`). It writes `pcl_wait_pub` to `map_file_path`:

- `pcl_wait_pub` is filled by `publish_map()`, which runs on a **1-second timer**, adding only the current
  scan each time. Most frames are never added.
- The scan added is the downsampled one (`feats_down_body`) because `dense_publish_en: false`.
- `map_file_path` is `./test.pcd`, relative to the folder the node was started from.

So the service gives a sparse preview, not the full map. It was left unchanged.

## 5. Finding 4: what the prototype changed

The prototype's history after its upstream base has five commits (2025-09-16 to 2025-11-15):

| Commit | Change |
|---|---|
| `8314083` "change file name and file path" | `laserMapping.cpp`: saving enabled, per-run timestamped folder |
| `f474f51` "change fov and mode" | RViz view only |
| `d66b208` "change config" | `mid360.yaml`: time offset, calibrated extrinsics (commented out), `map_en`, `interval` |
| `7d19859` "add encrypted action script" | `scriptkaitod.sh` |
| `6464a63` "Change point_filter_num from 4 to 3" | `mid360.yaml` |

### 5.1 Prototype configuration (`mid360.yaml`) compared with ours

| Setting | Upstream `mid360.yaml` | Prototype `mid360.yaml` | Lipix `mid360s.yaml` |
|---|---|---|---|
| `time_offset_lidar_to_imu` | `0.0` | `-0.021138` | `0.0` |
| `extrinsic_T` / `extrinsic_R` | factory | factory, plus two calibrated sets commented out | factory |
| `publish.map_en` | `true` | `false` | `true` |
| `pcd_save.interval` | `-1` | `200` | `200` (after this work) |
| `pcd_save.save_dir` | — | — (hard-coded in code) | `~/LIDAR_STORAGE/PCD_FILE` (new) |
| Default config in launch file | `mid360.yaml` | `mid360.yaml` | `mid360s.yaml` |

The older and newer upstream `mid360.yaml` are identical, so every difference in the prototype
column is a prototype edit. `point_filter_num` and `filter_size_map` only gained comments.

### 5.2 Prototype save code

The prototype enabled the collect block and changed the output:

- files: `<fixed path>/P<HHMM_DDMMYY>/scan_N.pcd`, and `scan_last.pcd` at shutdown;
- the fixed path points into one specific user's home folder, which does not exist on the Lipix PC.

Defects found in it:

| Defect | Effect |
|---|---|
| The run folder path is set only when the first interval file is written | A run stopped before `interval` frames (200 frames, about 20 s) writes `scan_last.pcd` to the filesystem root (`/scan_last.pcd`). That fails and the run's points are lost. |
| `if (!time_generated)` has no braces | Only the first line is conditional; the folder name is reassigned on every write. No visible effect today, because the path is fixed after the first write, but it is fragile. |
| Hard-coded absolute path | Works only on the machine of that user. |

### 5.3 Differences that are not prototype edits

These first looked like prototype changes but come from its older upstream base:

| Area | Prototype (older upstream) | Lipix (newer upstream) |
|---|---|---|
| C++ standard (`CMakeLists.txt`) | C++14 | C++17 |
| Livox PointCloud2 input (`preprocess.cpp/.h`) | `reflectivity` field only | adds `LivoxPointXyzitl` with `intensity` |
| Launch file | `decalre_config_file_cmd` typo | fixed (`6ffaccc`, `2fffc57`) |
| TF timestamp | `get_ros_time(lidar_end_time)` | `odomAftMapped.header.stamp`, which is set from the same value: same behaviour |

### 5.4 `scriptkaitod.sh`

Despite the `.sh` name it is a compiled ELF binary ("encrypted action script"). Its contents cannot
be reviewed, so it was not run and not copied.

## 6. Finding 5: time offset (`time_offset_lidar_to_imu`)

### 6.1 How the value is found

With LI-Init. The team's ROS 2 Jazzy port (Lipix_Calibration, in `~/calib_ws`) has a Mid-360s config
and launch file, a guide (`documents/USING_CALIBRATION_RESULTS.md`) and an averaging script
(`python_code/calib_results_to_slam.py`). Use the "Time Lag IMU to LiDAR" from the **Refinement
result**, averaged over 3–5 runs, and copy it **with the same sign**. A lag above 1 s means the LiDAR
and IMU use different clocks: use `0.0` and fix time sync instead.

### 6.2 Where the prototype's `-0.021138` came from

Very likely from an LI-Init run, but it cannot be confirmed:

- it was added in the same commit (`d66b208`) as two extrinsic sets labelled "calibrated ext without
  mean imu" and "calibrated ext with mean imu", which points to LI-Init (its `mean_acc_norm` option);
- it has LI-Init's 6-decimal format, and the config comment next to it names LI-Init;
- no result file or bag for it was found on the Lipix PC, and the commit message does not say which run it came from.

Both of the prototype's calibrated rotations are about **60° around the Y axis**
(`r11 ≈ 0.50`, `r13 ≈ −0.86`). That does not match the Lipix mounting. Either the prototype rig
was tilted, or those runs were poor. The time offset comes from the same session, so it is
treated as a rough reference only.

### 6.3 Calibration result already on the Lipix PC

One complete run exists (2026-12-12 13:11, `result/Initialization_result.txt` in Lipix_Calibration).
Checked with `calib_results_to_slam.py`:

| Item | Value | Check |
|---|---|---|
| Time lag | −0.0150 s | plausible (a few to tens of ms) |
| Gravity length | 9.801 m/s² | pass (9.81 ± 0.1) |
| Initialization → refinement change | 0.49° / 1.3 cm | pass (≲ 1° / 2 cm) |
| Extrinsic compared with factory value | 0.71° / 0.8 cm | close: confirms the factory extrinsic |

A single run is not enough to set the offset. The script warns that the spread of one run says
nothing, and the port's simulation test showed the lag can be underestimated (7 ms reported for a
true 20 ms).

### 6.4 Decision

`time_offset_lidar_to_imu` stays `0.0` until a proper calibration of 3–5 runs is done.

## 7. What was changed

| File | Change |
|---|---|
| `src/laserMapping.cpp` | Collect block enabled. Prototype-style per-run folder and file names. New parameter `pcd_save.save_dir` (`~` expanded, empty → package `PCD/`). Run folder created before every write, including at shutdown. Errors creating the folder are printed. |
| `config/mid360s.yaml` | `pcd_save.interval: 200`, `pcd_save.save_dir: "~/LIDAR_STORAGE/PCD_FILE"`, header comment. |
| `doc/` | `MAP_SAVING.md`, `FINDINGS.md`, `CHANGELOG.md`; `INSTALL.md` sections 6 and 7. |

Verification so far: `colcon build --packages-select fast_lio` succeeds (only an existing Boost
deprecation notice). **Not yet verified:** a live run or bag replay producing the run folder and files.

## 8. Open items

1. Confirm saving on a live run or bag: run folder created, `scan_N.pcd` every 200 frames,
   `scan_last.pcd` at Ctrl+C, including a run shorter than 200 frames.
2. LI-Init calibration of the Mid-360s: 3–5 runs, average, then decide `time_offset_lidar_to_imu`,
   `extrinsic_R/T` and `extrinsic_est_en`.
3. Decide whether the other configs (`avia.yaml`, `velodyne.yaml`, …) should also get `interval: 200`
   and `save_dir`.
4. Optional: make `map_save` write the full map, or document it in the UI as a preview only.
5. Commit and push these changes.
