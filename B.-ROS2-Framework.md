![ROS2 graph including nodes and topics](https://github.com/LCAS/aoc_fruit_detector/blob/main/scripts/data/figure/ROS2_framework.png)
<p align="center"> The ROS2 framework of the fruit detector package</p>

The ROS2 Framework of the system is shown above. RGBD images can be captured from a ROS2 camera node through `/camera/image_raw` and `/camera/depth` messages. The intrinsic information of the camera on `/camera/camera_info` is also required if the 3D pose of the fruits also needs to be computed. 

![ROS2 3D pose detection](https://github.com/LCAS/aoc_fruit_detector/blob/main/scripts/data/figure/FruitDetection3D.png)
<p align="left"> 3D fruit pose estimation</p>

and detection results are published on the fruit info message