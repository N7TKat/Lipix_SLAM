# Saving the map (PCD) and recording sensor data

How Lipix SLAM writes the point-cloud map to disk, which settings control it, and how to record
the sensor data so a map can be rebuilt later. History of these changes: [CHANGELOG.md](CHANGELOG.md).

## 1. Summary

- Every LiDAR frame, after motion correction, is moved into the world frame and collected.
- Every `pcd_save.interval` frames the collected points are written to a new file and freed from memory.
- When the node stops (Ctrl+C), the points not yet written go into `scan_last.pcd`.
- Each run gets its own folder, so a new run never overwrites an earlier one.

```
~/LIDAR_STORAGE/PCD_FILE/
└── P1432_121226/          <- P<HHMM_DDMMYY>, local time when the first file of the run was written
    ├── scan_1.pcd         <- frames 1–200
    ├── scan_2.pcd         <- frames 201–400
    ├── ...
    └── scan_last.pcd      <- remaining frames, written at shutdown
```

The full map is the union of all files in the run folder. To view or merge them, for example:

```bash
pcl_viewer ~/LIDAR_STORAGE/PCD_FILE/P1432_121226/*.pcd
```

## 2. Settings (`config/mid360s.yaml`)

```yaml
publish:
    scan_publish_en:  true       # must be true: saving runs inside the scan publisher
pcd_save:
    pcd_save_en: true
    save_dir: "~/LIDAR_STORAGE/PCD_FILE"
    interval: 200
```

| Parameter | Default in `mid360s.yaml` | Meaning |
|---|---|---|
| `pcd_save.pcd_save_en` | `true` | Collect and save the map. `false` turns saving off completely. |
| `pcd_save.save_dir` | `~/LIDAR_STORAGE/PCD_FILE` | Base folder. `~` is the user's home folder. An empty value uses the package's `PCD/` folder. The run folder is created automatically. |
| `pcd_save.interval` | `200` | Frames per file. At 10 Hz, 200 frames is about 20 s. `-1` keeps the whole run in memory and writes only `scan_last.pcd` at shutdown. |
| `publish.scan_publish_en` | `true` | Must be `true`. If it is `false`, nothing is collected or saved. |

Notes:

- Saved points are the full motion-corrected scan (`feats_undistort`). `publish.dense_publish_en` does **not**
  affect what is saved; it changes only the published `/cloud_registered` topic.
- With `interval: -1`, memory grows for the whole run. Use it only for short runs.
- The config is read from the install folder. After changing the YAML, run
  `colcon build --packages-select fast_lio` (not needed with `--symlink-install`).
- The other configs (`avia.yaml`, `velodyne.yaml`, …) have no `save_dir` and keep `interval: -1`.
  They save into the same default folder.

## 3. Checking that it works

When a file is written, the terminal prints:

```
current scan saved to /home/<user>/LIDAR_STORAGE/PCD_FILE/P1432_121226/scan_1.pcd
```

If the folder cannot be created, it prints `Cannot create PCD folder ...` with the reason. Check that
`save_dir` points to a writable location.

## 4. The `map_save` service is not a full map

The node also offers a `map_save` service (`std_srvs/srv/Trigger`). It is **not** the same as the files above:

- It writes the cloud shown on `/Laser_map`, which receives one downsampled scan per second (the map
  publish timer), not every frame.
- It writes to `map_file_path` (`./test.pcd`), relative to the folder the node was started from.

Use the `P<HHMM_DDMMYY>` run folder for the map. Treat `map_save` as a quick preview only.

## 5. Recording sensor data

Record the raw sensor topics while mapping. A bag lets you rebuild the map later with different
settings or after a fix, without going back to the site.

```bash
source ~/ws_livox/install/setup.bash        # the Livox CustomMsg type must be known
mkdir -p ~/LIDAR_STORAGE/BAG_FILE
ros2 bag record -o ~/LIDAR_STORAGE/BAG_FILE/lipix_$(date +%Y%m%d_%H%M) /livox/lidar /livox/imu
```

These are the two topics `mid360s.yaml` subscribes to. Nothing else is needed to rebuild the map.

### Rebuilding a map from a bag

Do not run the LiDAR driver at the same time.

```bash
# terminal 1
source ~/ws_livox/install/setup.bash
source ~/lidar_ws/install/setup.bash
ros2 launch fast_lio mapping.launch.py use_sim_time:=true

# terminal 2
source ~/ws_livox/install/setup.bash
ros2 bag play ~/LIDAR_STORAGE/BAG_FILE/lipix_<stamp> --clock
```

When playback ends, stop terminal 1 with Ctrl+C so `scan_last.pcd` is written. The run folder name uses
the PC's clock time, not the time in the bag.

## 6. How this differs from upstream and the prototype

| | Upstream ROS 2 FAST-LIO (`2fffc57`) | Internal prototype (`ROS2_dev`) | Lipix SLAM (this repo) |
|---|---|---|---|
| Frames collected for saving | **No**: the block is commented out | Yes | Yes |
| Interval files | `PCD/scans_N.pcd` | `P<HHMM_DDMMYY>/scan_N.pcd` under a fixed path in one user's home folder | `P<HHMM_DDMMYY>/scan_N.pcd` under `save_dir` |
| File at shutdown | `PCD/scans.pcd`, always empty, so never written | `scan_last.pcd` | `scan_last.pcd` |
| Save folder setting | fixed (package `PCD/`) | hard-coded in the source | `pcd_save.save_dir` parameter |
| Run stopped before the first interval file | — | tries to write `/scan_last.pcd` at the filesystem root; fails, data lost | saved normally |
| Run overwrites the previous one | yes (`scans.pcd`) | no | no |

## 7. Time offset between LiDAR and IMU

`common.time_offset_lidar_to_imu` is `0.0` on purpose until the Mid-360s is calibrated with LI-Init
(Lipix_Calibration, `documents/USING_CALIBRATION_RESULTS.md`). Do not copy in:

- the prototype's `-0.021138`: its source result is not available, and the extrinsics from the same
  calibration (about 60° tilt) do not match this sensor mounting;
- a value from a single calibration run: average 3–5 runs with `calib_results_to_slam.py` and copy
  the time lag **with its sign**.
