# Configuration

## Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 8000 | HTTP | REST API (Triton) |
| 8001 | gRPC | Inference (used by VisionGIS plugin) |
| 8002 | HTTP | Prometheus metrics |
| 9000 | HTTP | VisionGIS API service |

## Environment Variables

Configured in `docker-compose.yml` for the API service:

| Variable | Default | Description |
|----------|---------|-------------|
| `MODEL_REPOSITORY` | `/app/model_repository` | Path to Triton model repository |
| `TRITON_URL` | `triton:8001` | Triton gRPC endpoint |
| `DEFAULT_IMGSZ` | `640` | Default image size for inference |
| `DEFAULT_OPSET` | `17` | Default ONNX opset version |
| `DOWNLOADS_DIR` | `/app/downloads` | Model download directory |
| `API_HOST` | `0.0.0.0` | API bind host |
| `API_PORT` | `9000` | API bind port |
| `LOG_LEVEL` | `INFO` | Logging level |
| `MAX_BATCH_SIZE` | `8` | Maximum batch size for model export |

## GPU Support

**Requirements:**
- NVIDIA GPU with CUDA support
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)

**CPU-only mode:** Remove the `deploy.resources.reservations` block from `docker-compose.yml`.
