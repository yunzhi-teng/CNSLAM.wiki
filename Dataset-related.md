## kitti 
http://www.cvlibs.net/datasets/kitti/eval_odometry.php
- https://github.com/JeanElsner/practical-multi-view/tree/master/include
  - It removes calib's "projection" matrix's 4th column, and use it as camera intrinsic matrix K
## inria syntim
http://vision.middlebury.edu/stereo/data/scenes2014/  
- calib_parameter：
  - intrinsic:
    - negative au av
  - extrinsic:
    - translation:  camera center in world coordinate  -> c1

compare parameters from paper's po1  and from calib_parameter file
decompose paper's po1--->R ×  , K √(with negative),   using paper's po1 c1√, 
## tum //todo