# Scripts

## Convenience Scripts

| Script | Purpose |
|--------|---------|
| `setup_model.py` | One-command: download + export + configure |
| `download_model.py` | Download models (Ultralytics, HuggingFace Hub) |
| `export_ultralytics.py` | Export YOLO/RT-DETR models to ONNX |
| `export_huggingface.py` | Export HF/giswqs models to ONNX |
| `export_roboflow.py` | Export RF-DETR models to ONNX |

## CLI Entry Points

These are installed when you `pip install` the package:

| Command | Description |
|---------|-------------|
| `visiongis-setup` | Main orchestrator — download + export + configure |
| `visiongis-download` | Download model weights |
| `visiongis-export-ultralytics` | Export Ultralytics models to ONNX |
| `visiongis-export-huggingface` | Export HuggingFace models to ONNX |
| `visiongis-export-roboflow` | Export Roboflow models to ONNX |
