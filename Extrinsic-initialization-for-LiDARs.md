Estimating the initial guess for LiDARs' extrinsics is not such simple, because of sparse measuring and weak ability to recognizing textures. 
However, 3D geometry may be easy to figure out by LiDAR benifiting by accurate range measurement.
So as to exploit the advantanges and avoid weaknesses, we porpose a novel low-cost-material and robust approach to initialize the extrinsic between LiDAR and camera.

Two high-reflection tapes are pasted on the adjacent
sides of the primary planar board to be utilized for initial calibration, see the following figure:
![](https://github.com/zhixy/multical/blob/master/figures/high-reflection_tape.png)

Because of the high-reflection property, the intensity of reflection is very high when the lasers of a LiDAR hits on it, 
![](https://github.com/zhixy/multical/blob/master/figures/high-reflection_tape_intensity.png)

With high intensity, the plane will be easily detected from point cloud, and the transformation between plane and LiDAR could be estimated.

**Note that, this initialization method is optional, the user can manually set the initial guess in LiDAR config file when no high-reflection tape on the calibration target.**
