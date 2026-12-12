# Lipix installation guide

Target: Livox MID-360S, Ubuntu 24.04, ROS 2 Jazzy.

Status: the component versions match the Lipix test PC. The sequence below still needs one full run on a clean machine.

This repository is public. Do not commit passwords, access tokens, server names or customer scan data.

## 0. Before you start

- Install Ubuntu 24.04.
- Install [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).
- The computer username and passwords are set per deploy target. Commands below use `$HOME`.

```bash
sudo apt install -y git cmake build-essential python3-colcon-common-extensions python3-rosdep
mkdir -p ~/LIDAR_STORAGE/PCD_FILE ~/LIDAR_STORAGE/BAG_FILE
```

## 1. Livox-SDK2 v1.3.1

This version needs `<cstdint>` included earlier to build on Ubuntu 24.04 (newer GCC no longer includes it
implicitly). The `sed` below adds `#include <cstdint>` to the two affected headers,
`sdk_core/comm/define.h` and `sdk_core/logger_handler/file_manager.h`.

```bash
cd ~
git clone -b v1.3.1 https://github.com/Livox-SDK/Livox-SDK2.git
sed -i '0,/#include/s//#include <cstdint>\n#include/' \
  Livox-SDK2/sdk_core/comm/define.h \
  Livox-SDK2/sdk_core/logger_handler/file_manager.h
cmake -S Livox-SDK2 -B Livox-SDK2/build
make -C Livox-SDK2/build -j4
sudo make -C Livox-SDK2/build install
```

The library and headers install to `/usr/local/lib` (`liblivox_lidar_sdk_*`) and `/usr/local/include` (`livox_lidar_*.h`).
To remove them: `sudo rm -rf /usr/local/lib/liblivox_lidar_sdk_* /usr/local/include/livox_lidar_*`.

The SDK's own samples (`samples/*/mid360s_config.json`) have a separate config with host IP `192.168.1.5`.
`livox_ros_driver2` does not read it, so you only need to edit it if you run those samples.

## 2. Network

Give the computer's LiDAR port the static address `192.168.1.50`, netmask `255.255.255.0`.
Replace `eth0` with the port name shown by `ip link`.

```bash
sudo nmcli con add type ethernet ifname eth0 con-name lipix-lidar \
  ipv4.method manual ipv4.addresses 192.168.1.50/24 ipv6.method disabled
sudo nmcli con up lipix-lidar
```

## 3. livox_ros_driver2 1.2.6

```bash
git clone -b 1.2.6 https://github.com/Livox-SDK/livox_ros_driver2.git ~/ws_livox/src/livox_ros_driver2
cd ~/ws_livox/src/livox_ros_driver2

LIDAR_IP=192.168.1.XXX   # set to this unit's LiDAR address
sed -i -E 's/("host_ip"[[:space:]]*:[[:space:]]*)"[^"]*"/\1"192.168.1.50"/' config/MID360s_config.json
sed -i -E "s/(\"ip\"[[:space:]]*:[[:space:]]*)\"[^\"]*\"/\1\"$LIDAR_IP\"/" config/MID360s_config.json

source /opt/ros/jazzy/setup.bash
./build.sh jazzy
```

Build again after any later change to the JSON file.

Notes on this config:

- Only `host_ip` and the lidar `ip` are edited. Upstream defaults are `192.168.1.5` and `192.168.1.12`.
  This guide uses host `192.168.1.50`. Set the lidar `ip` to this unit's own address and confirm
  it with `ping $LIDAR_IP` before launching. A wrong address gives no data and no error.
- The lidar ports (56100 to 56500) and host ports (56101 to 56501) stay at their defaults.
- `launch_ROS2/msg_MID360s_launch.py` reads `config/MID360s_config.json`. The `MID360_config.json`
  next to it is for the non-S Mid-360 and is not used here.
- The launch file sets `xfer_format = 1` (Livox CustomMsg). Do not change it. Section 4 depends on it.

Check the sensor, then close it before mapping:

```bash
source ~/ws_livox/install/setup.bash
ros2 launch livox_ros_driver2 rviz_MID360s_launch.py
```

## 4. Lipix SLAM

```bash
git clone --recursive https://github.com/N7TKat/Lipix_SLAM.git ~/lidar_ws/src/Lipix_SLAM
cd ~/lidar_ws
source /opt/ros/jazzy/setup.bash
source ~/ws_livox/install/setup.bash
sudo rosdep init      # first time only
rosdep update
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
```

The ROS package name is `fast_lio`. Keep only one `fast_lio` package in `~/lidar_ws/src`.

How the pieces connect: the driver publishes `/livox/lidar` as a Livox `CustomMsg` and `/livox/imu`.
`fast_lio` depends on `livox_ros_driver2` at build time, so source `~/ws_livox/install/setup.bash`
before `colcon build`, or CMake fails with `livox_ros_driver2` not found. In `config/mid360s.yaml`,
`lidar_type: 1` makes `fast_lio` subscribe to the `CustomMsg`. This requires the driver's
`xfer_format = 1`. If you switch the driver to PointCloud2 (`xfer_format = 0`), `lidar_type` must also change,
or no scan is received.

## 5. Run

Terminal 1, LiDAR driver:

```bash
source ~/ws_livox/install/setup.bash
ros2 launch livox_ros_driver2 msg_MID360s_launch.py
```

Terminal 2, mapping (uses `config/mid360s.yaml`):

```bash
source ~/ws_livox/install/setup.bash
source ~/lidar_ws/install/setup.bash
ros2 launch fast_lio mapping.launch.py
```

Checks: `ros2 topic hz /livox/lidar` should be near 10 Hz, and `/livox/imu` should be publishing.
Mapping publishes `/Odometry`, `/path`, `/cloud_registered` and `/Laser_map`.

Troubleshooting:

- No `/livox/lidar`: check `ping $LIDAR_IP`, that the computer is `192.168.1.50`, and the `ip` and `host_ip` in `MID360s_config.json` (then rebuild).
- `fast_lio` runs but the map does not move: confirm `ros2 topic info /livox/lidar` reports `livox_ros_driver2/msg/CustomMsg`.
- `fast_lio` fails to build with `livox_ros_driver2` not found: source `~/ws_livox/install/setup.bash` first.

## 6. Save the map and record data

The map is saved automatically while mapping. Each run gets its own folder:

```
~/LIDAR_STORAGE/PCD_FILE/P<HHMM_DDMMYY>/scan_1.pcd, scan_2.pcd, ...   (every 200 frames)
                                        scan_last.pcd                  (at Ctrl+C)
```

Stop mapping with Ctrl+C so `scan_last.pcd` is written. Runs do not overwrite each other.
Record the sensor data as well, so the map can be rebuilt later:

```bash
ros2 bag record -o ~/LIDAR_STORAGE/BAG_FILE/lipix_$(date +%Y%m%d_%H%M) /livox/lidar /livox/imu
```

Settings, bag replay and details: [MAP_SAVING.md](MAP_SAVING.md).

## 7. Calibration

The MID-360S IMU is built in, so start with the factory values already in `config/mid360s.yaml`.
The old ROS 1 calibration procedure is not used. Confirm `extrinsic_T` against the Livox manual.

`common.time_offset_lidar_to_imu` stays `0.0` until the sensor is calibrated with LI-Init
(Lipix_Calibration, `documents/USING_CALIBRATION_RESULTS.md`): 3–5 runs, averaged with
`calib_results_to_slam.py`. Background: [FINDINGS.md](FINDINGS.md), section 6.

## 8. Field unit settings

- **UI auto start:** copy the `deploy` folder from your release location into `$HOME`, then add
  `$HOME/deploy/lidar_ui.sh` in Startup Applications, written as the full path.
  The UI is not part of this repository and has not been checked on 24.04.
- **Boot:** set `GRUB_TIMEOUT` in `/etc/default/grub`, then run `sudo update-grub`.
- **Display:** 1280x720, auto-hide dock, and screen blank and power settings as required.
- **Trash:** enable automatic emptying only if no scan data depends on recovery from Trash.

## 9. Remote access and file sharing (optional)

Leave these off units used at sensitive sites.

- Prefer SSH over a VPN.
- If AnyDesk is required, use version 8.0.3 or later. Set the password on each unit and do not write it down here.
- For Samba, require a login (`guest ok = no`), set it with `sudo smbpasswd -a "$USER"`, and share read-only where possible.
