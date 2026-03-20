# Testing

## Prerequisites

- Running Triton server with loaded models (`docker compose up -d`)
- Test dependencies installed: `pip install -e ".[test]"`

## Running Tests

```bash
pytest tests/ -v
```

## Test Structure

| File | Coverage |
|------|----------|
| `test_api.py` | API endpoint tests |
| `test_inference.py` | Inference pipeline tests |
| `test_triton_health.py` | Triton server health checks |
