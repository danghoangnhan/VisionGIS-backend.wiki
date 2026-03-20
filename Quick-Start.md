# Quick Start

## 1. Set up a model (one command)

```bash
# List all available models
python scripts/setup_model.py --list

# Set up a single model (downloads + exports to ONNX + generates Triton config)
python scripts/setup_model.py yolov8n
python scripts/setup_model.py yolo11n-seg
python scripts/setup_model.py giswqs/whu-building-unetplusplus-efficientnet-b4

# Set up all models from a source
python scripts/setup_model.py --all-ultralytics
python scripts/setup_model.py --all-giswqs
python scripts/setup_model.py --all-roboflow
```

## 2. Start Triton server

```bash
docker compose up -d
```

## 3. Verify

```bash
curl http://localhost:8000/v2/health/ready
curl http://localhost:8000/v2/repository/index
```

## 4. Connect from VisionGIS plugin

In QGIS, select **Remote (Triton Server)** mode:
- **Server URL:** `localhost:8001`
- Select your model from the dropdown
