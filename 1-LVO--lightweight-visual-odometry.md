### 1 LVO
Ligntweight Visual Odometry (monocular)
#### Feature
- estimate pose only according to two adjacent frame(2D--2D)
- triangulate
- per frame BA
#### pipeline
- get frame
- extract feature
- feature match with last frame
- find essential matrix based on epipolar geometry using the feature match
- estimate R and t by decomposing essential matrix
- compute camera's world coordinate : Now the R and t are relative transformation between the two frames. We need to derive where the camera is in world coordinate system.
- \[optional\] triangulate and per frame bundle adjustment
#### Result
![](https://github.com/yunzhi-teng/CNSLAM/blob/for_wiki/wiki_docs/lvo1.png)