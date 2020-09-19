## About
* You only look once (YOLO)
* A [[state-of-the-art]], real-time [[object detection]] system
* [[mAP]] on [[VOC|PASCAL VOC]] 2007 of 78.6% 
* [[mAP]] of 48.1% on the [[COCO]] test-dev.

## Paper
* Title: You Only Look Once: Unified, Real-Time Object Detection
* Date: 2015-16
* Link: https://arxiv.org/abs/1506.02640
### Abstract
We present YOLO, a new approach to [[object detection]]. 

Prior work on [[object detection]] repurposes classifiers to perform detection. Instead, we frame [[object detection]] as a [[regression]] problem to spatially separated [[bounding box]]es and associated class probabilities. 

A single neural network predicts bounding boxes and class probabilities directly from full images in one evaluation. Since the whole detection pipeline is a single network, it can be optimized end-to-end directly on detection performance.

Our unified architecture is extremely fast. Our base YOLO model processes images in real-time at 45 frames per second. A smaller version of the network, Fast YOLO, processes an astounding 155 frames per second while still achieving double the [[mAP]] of other real-time detectors. 

Compared to [[state-of-the-art]] detection systems, YOLO makes more localization errors but is less likely to predict false positives on background. Finally, YOLO learns very general representations of objects. It outperforms other detection methods, including DPM and [[R-CNN]], when generalizing from natural images to other domains like artwork.

## FAQ

## See also
* [[Object detection]] : [[R-CNN]] | [[Fast R-CNN]] | [[Faster R-CNN]] | [[Mask R-CNN]] | [[Yolo]]
