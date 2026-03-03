# Fire Detection with YOLOv3

Real-time fire detection system using a custom-trained YOLOv3 model. Built with ImageAI for both image and video fire detection.

![Python](https://img.shields.io/badge/Python-3.6+-blue?logo=python)
![YOLOv3](https://img.shields.io/badge/Model-YOLOv3-darkgreen)

## Features

- Custom YOLOv3 model trained on fire dataset
- Real-time video fire detection
- Single image fire detection
- Configurable detection thresholds

## Architecture

```
  Camera/Video          YOLOv3              Alert
  Input         --->    Fire Model   --->   Bounding Box
                        (ImageAI)           + Confidence
```

## Usage

### Training

```python
from imageai.Detection.Custom import DetectionModelTrainer

trainer = DetectionModelTrainer()
trainer.setModelTypeAsYOLOv3()
trainer.setDataDirectory(data_directory="fire-dataset")
trainer.setTrainConfig(
    object_names_array=["fire"],
    batch_size=8,
    num_experiments=100,
    train_from_pretrained_model="pretrained-yolov3.h5"
)
trainer.trainModel()
```

### Detection

```python
python fire_net.py
```

## Files

| File | Description |
|------|-------------|
| fire_net.py | Training and detection pipeline |
| detection_config.json | Model detection configuration |
| sample.jpg | Sample detection output |

## Requirements

```
imageai
tensorflow>=2.0
opencv-python
keras
numpy
```

## Year

2019
