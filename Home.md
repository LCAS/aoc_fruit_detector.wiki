# AOC FRUIT DETECTOR

[<img src="https://github.com/usmanzahidi/FruitDetector/blob/bdbb8dd3ad0c3653e78853b1774a04d6839e9813/data/figure/logo.png" alt="drawing" width="100"/>Lincoln’s Agri-OpenCore Fruit Dataset  <img src="https://github.com/usmanzahidi/FruitDetector/blob/main/data/figure/partners_logo.png" alt="drawing" width="200"/>
===================================]:#

[<p align="center"><a href="https://staff.lincoln.ac.uk/75a03a37-3e31-4e94-8e9b-3280b47e0be4">Usman A. Zahidi</a>
<a href="https://staff.lincoln.ac.uk/92580f8e-1e6e-47f9-b8ad-2e5a3c198157">Abdurrahman Yilmaz</a>
<a href="">Ibrahim Hroob</a>
<a href="https://staff.lincoln.ac.uk/gcielniak">Grzegorz Cielniak</a></p>]:#

[<p align="center">Lincoln Centre for Autonomous Systems</p>]:#
[<p align="center">University of Lincoln, UK</p>]:#

<p align="center">
<a href="https://lcas.lincoln.ac.uk/nextcloud/index.php/apps/files/?dir=/shared/L-CAS/Agri-OpenCore/fruit_detector&fileid=6542736"> <img src="https://github.com/LCAS/aoc_fruit_detector/blob/main/scripts/data/figure/download.png" width="150" height="50" border="10"/></p>

The FruitDetector module is a part of the larger Agri-OpenCore (AOC) framework and provides tools for training, prediction and visualisation of detecting fruit for harvesting applications.

![strawberry annotation and prediction](https://github.com/LCAS/aoc_fruit_detector/blob/main/scripts/data/figure/aoc_fruit_detector_overview_v2.png)
<p align="left">An overview of components of Fruit Detector module, its input and output.</p>




## [A. Trained Models](./A.-Trained-Models)

Trained Mask-RCNN models for instance segmentation of Strawberries and Tomatoes. Available pre-trained models are
- Fruit Detector model for Strawberry 
  - `Models/aoc_strawberry_class_fruit.pth`
- Fruit Detector and Ripeness Classifier model for Strawberry
  - `Models/aoc_strawberry_class_ripeness.pth`
- Fruit Detector model for Tomato 
  - `Models/aoc_tomato_class_fruit.pth`
- Fruit Detector and Ripeness Classifier model for Tomato 
  - `Models/aoc_tomato_class_ripeness.pth`

The datasets employed for training and test are also shared for evaluation purposes. 

## [B. ROS2 Framework Integration](./B.-ROS2-Framework)

ROS2 integrated framework for fruit detection, meaning 
- Images, including colour and depth information, can be subscribed through a topic published by an RGBD camera node. 
- Prediction results that contain fruit info, especially on detected fruit locations in terms of bounding boxes, segmentation masks, and 3D pose (position is available, but orientation is in progress), ripeness and size of detected fruits, and some other unique IDs of the detected fruits can be published on ROS2 network. 

A ROS2 bag file is also provided to test the integration of the module into ROS2.

## [C. Training Procedure](./C.-Training-Procedure)

An easy-to-use training module to
- train better models for strawberry and tomato crops with larger datasets or
- generate new models for different crop types, e.g. red pepper, asparagus, and apple.

<p align="center">
<a href="https://www.youtube.com/watch?v=opyMHjnkTxs"> <img 
src="https://img.youtube.com/vi/opyMHjnkTxs/0.jpg" border="10"/>
</p>

<p align="center">Data preview: Video showing detection of fruits and classification based on ripeness for strawberry use case.</p>


