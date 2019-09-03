### 2 Tslam
It is a naive slam project (monocular)
#### Feature
- estimate pose using pnp(3D--2D)
- triangulate new 3D map point
- BA(for each frame or all frames or choosed frames)
#### Data structure
- Tslam: 
- Mappoint:
- Keyframe:
- Frameprocessing: including a Keyframe and a map from 2d keypoint in this keyframe to mappoint 
#### pipeline
- initialize
- addframe
#### result
![](https://github.com/yunzhi-teng/CNSLAM/blob/for_wiki/wiki_docs/ts1.png)
![](https://github.com/yunzhi-teng/CNSLAM/blob/for_wiki/wiki_docs/ts2.png)
![](https://github.com/yunzhi-teng/CNSLAM/blob/for_wiki/wiki_docs/tslog.png)