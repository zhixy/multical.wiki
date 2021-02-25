# Multical
**Mul**tiple **t**argets for multiple **I**MUs, **c**ameras **a**nd **L**iDARs (Lasers) spatiotemporal calibration.

As introduced in the README, Multical is developed to calibrate a group of rigid-mounted sensors comprised of
multiple IMUs, cameras and LiDARs(LRFs). Considering that one single calibration target, for example a checkerboard,
usually cannot cover the FoVs of all sensors at the same time, multiple targets are used to deal the problem.

Multical stands on the shoulder of [Kalibr](https://github.com/ethz-asl/kalibr),
it reuses tons of codes of Kalibr.
All the features, functions and tools of Kalibr are reserved in this library, except for Camera-IMU calibration, because it is just a special case of multiple targets for multiple IMUs, cameras and LiDARs. 
The readers are refered to [Wiki of Kalibr](https://github.com/ethz-asl/kalibr/wiki) to learn the usage of Kalibr, e.g. [instrinsics and extrinsics calibration of multi-camera](https://github.com/ethz-asl/kalibr/wiki/multiple-camera-calibration), and we will elaborate how to 
use Multical to calibrate multiple IMUs, cameras and LiDARs in this wiki.