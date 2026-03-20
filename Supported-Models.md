# Supported Models

## Ultralytics

| Model | Sizes | Tasks |
|-------|-------|-------|
| YOLOv8 | n/s/m/l/x | detect, segment, obb |
| YOLOv9 | t/s/m/c/e | detect |
| YOLOv10 | n/s/m/l/x | detect |
| YOLOv11 | n/s/m/l/x | detect, segment, obb |
| RT-DETR | l/x | detect |
| YOLO-NAS | s/m/l | detect |
| SAM/FastSAM | b/l/h, s | segment |

## Roboflow

| Model | Sizes | Tasks |
|-------|-------|-------|
| RF-DETR | N/S/M/L/XL/2XL | detect |

## HuggingFace

| Model | Task |
|-------|------|
| facebook/detr-resnet-50 | detect |
| facebook/detr-resnet-101 | detect |
| nvidia/segformer-b0-finetuned-ade-512-512 | segment |
| facebook/mask2former-swin-base-coco-instance | segment |
| Yifeng-Liu/rt-detr-finetuned-for-satellite-image-roofs-detection | detect |

## giswqs Remote Sensing Models

| Model | Task |
|-------|------|
| giswqs/chesapeake-landcover-unet-resnet34 | segmentation |
| giswqs/nwpu-vhr10-fasterrcnn | detection |
| giswqs/nwpu-vhr10-maskrcnn | detection+seg |
| giswqs/eurosat-resnet50 | classification |
| giswqs/s2-water-unetplusplus-efficientnet-b4 | segmentation |
| giswqs/whu-building-unetplusplus-efficientnet-b4 | segmentation |
| giswqs/segformer-b0-scene-parse-150 | segmentation |
| giswqs/detr-resnet-50_finetuned_cppe5 | detection |
