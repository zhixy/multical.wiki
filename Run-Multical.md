The entrance of Multical is `multical_calibrate_sensors`, which has several arguments, including:
1. **--bag**, mandatory, the rosbag file containing sensors' measurement data used for calibration;
1. **--imus**, optional, yaml files holding the noise parameters and topic names of the IMUs, don't set this argument when no IMU is waiting for calibration;
1. **--cams**, mandatory, yaml files holding the intrinsic parameters and topic names of the cameras, it is mandatory because at least one camera is a must (at least for now, may be optional when IMU-LiDARs calibration is supported in the future);
1. **--lidars**, optional, yaml files holding the parameters and topic names of the LiDARs, leave it empty when no LiDAR is waiting for calibration;
1. **--targets**, mandatory, yaml files holding the parameters of the calibration targets;
1. **--reference-sensor**, mandatory, the sensor as the reference coordinate system, cam0 or imu0;
1. other arguments, excute `multical_calibrate_sensors --help` to learn the details.

An example for IMU-cameras-LiDARs calibration:
```
multical_calibrate_sensors --bag my_rosbag.bag --imus imu.yaml --cams camchain.yaml --lidars lidar.yaml --target aprilgrid.yaml --reference-sensor cam0
```
An example for cameras-LiDARs calibration:
```
multical_calibrate_sensors --bag my_rosbag.bag --cams camchain.yaml --lidars lidar.yaml --target aprilgrid.yaml --reference-sensor cam0
```