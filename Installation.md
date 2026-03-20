# Installation

## By Model Source

```bash
# For Ultralytics models
pip install ultralytics onnx

# For HuggingFace models
pip install huggingface_hub "optimum[onnxruntime]" torch torchvision segmentation-models-pytorch

# For Roboflow models
pip install rf-detr

# For testing
pip install tritonclient[grpc] numpy pytest
```

## Using Optional Dependency Groups

The project defines optional dependency groups in `pyproject.toml`:

```bash
pip install -e ".[ultralytics]"
pip install -e ".[huggingface]"
pip install -e ".[roboflow]"
pip install -e ".[api]"
pip install -e ".[test]"
pip install -e ".[dev]"   # everything
```
