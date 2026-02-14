The video I used in this tutorial can be downloaded [here](https://www.pexels.com/video/traffic-flow-in-the-highway-2103099/).

### Models

A [YOLOv8 pretrained model] was used to detect vehicles.

A licensed plate detector was used to detect license plates. The model was trained with YOLOv8 using [this dataset](https://universe.roboflow.com/roboflow-universe-projects/license-plate-recognition-rxg4e/dataset/4) and following [this step-by-step tutorial](https://your-tutorial-link.com) on how to train an object detector with YOLOv8 on your custom data.

I have used OCR Technology to identify and track the vehicle number plates seen in the video clips. This can be utilized at toll plazas where vehicle move very fast and manual tracking becomes difficult, so we can use this with the help of openCV.
