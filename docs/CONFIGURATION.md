# Configuration Guide

Complete configuration options for Ollama and integration setup.

## Table of Contents
- [Environment Variables](#environment-variables)
- [Ollama Configuration](#ollama-configuration)
- [API Configuration](#api-configuration)
- [Model Configuration](#model-configuration)
- [Performance Tuning](#performance-tuning)

## Environment Variables

### Basic Setup
Create `.env` file in project root:

```env
# Ollama Service
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=mistral
OLLAMA_TIMEOUT=30

# API Server
API_PORT=8000
API_HOST=0.0.0.0
API_LOG_LEVEL=info

# GitHub Integration
GITHUB_TOKEN=ghp_your_token_here
COPILOT_ENABLED=true

# Development
DEBUG=false
ENVIRONMENT=production
```

### Load Variables
```bash
# Automatic with python-dotenv
from dotenv import load_dotenv
load_dotenv()

# Manual setup
export OLLAMA_HOST=http://localhost:11434
source .env
```

## Ollama Configuration

### Service Configuration

#### macOS
Edit LaunchAgent:
```bash
~/Library/LaunchAgents/com.ollama.ollama.plist
```

#### Linux
Edit systemd service:
```bash
/etc/systemd/system/ollama.service
```

Add environment variables:
```ini
[Service]
Environment="OLLAMA_NUM_PARALLEL=4"
Environment="OLLAMA_NUM_GPU=1"
```

### Runtime Environment Variables

```bash
# Number of concurrent requests
export OLLAMA_NUM_PARALLEL=2

# GPU layers
export OLLAMA_NUM_GPU=1

# Keep model in memory duration
export OLLAMA_KEEP_ALIVE=5m

# Main model name
export OLLAMA_MODEL=mistral

# Request timeout (seconds)
export OLLAMA_REQUEST_TIMEOUT=120

# Temperature for generation (0.0-1.0)
export OLLAMA_TEMPERATURE=0.7
```

### Advanced Settings

```bash
# Custom models directory
export OLLAMA_MODELS=/custom/path/to/models

# Debug logging
export OLLAMA_DEBUG=true

# Custom GPU memory
export OLLAMA_GPU_MEMORY=8000

# CPU optimization
export OLLAMA_NUM_CPU=4
```

## API Configuration

### Flask Server

```python
# app.py
from flask import Flask
import os

app = Flask(__name__)

# Load configuration
app.config['JSON_SORT_KEYS'] = False
app.config['MAX_CONTENT_LENGTH'] = 16 * 1024 * 1024  # 16MB

# Server settings
HOST = os.getenv('API_HOST', '0.0.0.0')
PORT = int(os.getenv('API_PORT', 8000))
DEBUG = os.getenv('DEBUG', 'false').lower() == 'true'

if __name__ == '__main__':
    app.run(host=HOST, port=PORT, debug=DEBUG)
```

### CORS Configuration

```python
from flask_cors import CORS

# Allow all origins
CORS(app)

# Allow specific origins
CORS(app, resources={
    r"/api/*": {
        "origins": ["http://localhost:3000"],
        "methods": ["GET", "POST", "PUT", "DELETE"],
        "allow_headers": ["Content-Type", "Authorization"]
    }
})
```

## Model Configuration

### Model Selection

| Use Case | Model | Size | Speed | Best For |
|----------|-------|------|-------|----------|
| General | mistral | 7B | ⚡⚡⚡ | Fast inference |
| Chat | neural-chat | 7B | ⚡⚡⚡ | Conversations |
| Code | codellama | 34B | ⚡⚡ | Code generation |
| Complex | llama2 | 70B | ⚡ | Advanced reasoning |
| Lightweight | orca-mini | 3B | ⚡⚡⚡ | Limited resources |

### Pull Models

```bash
# Pull specific version
ollama pull mistral:latest
ollama pull mistral:7b

# Pull multiple models
ollama pull mistral neural-chat codellama

# List pulled models
ollama ps
```

### Model Parameters

Control generation behavior:

```bash
# Temperature (creativity)
# Lower = focused, Higher = creative
"temperature": 0.7

# Top P (nucleus sampling)
# Controls diversity
"top_p": 0.9

# Top K (top-k sampling)
"top_k": 40

# Repeat penalty
# Prevents repetition
"repeat_penalty": 1.1

# Number of tokens
"num_predict": 128
```

### Model Pulling Script

```bash
#!/bin/bash
# pull_models.sh

MODELS=("mistral" "neural-chat" "codellama")

for model in "${MODELS[@]}"; do
    echo "Pulling $model..."
    ollama pull $model
done

echo "All models pulled successfully!"
ollama ps
```

## Performance Tuning

### For Development (Limited Resources)

```bash
export OLLAMA_NUM_PARALLEL=1
export OLLAMA_NUM_GPU=0
export OLLAMA_KEEP_ALIVE=2m
ollama pull mistral
```

### For Production (High Performance)

```bash
export OLLAMA_NUM_PARALLEL=4
export OLLAMA_NUM_GPU=1
export OLLAMA_KEEP_ALIVE=30m
export OLLAMA_NUM_CPU=8
```

### GPU Optimization

#### NVIDIA CUDA
```bash
# Auto-detection
export CUDA_VISIBLE_DEVICES=0

# Multiple GPUs
export CUDA_VISIBLE_DEVICES=0,1

# Check VRAM usage
nvidia-smi
```

#### Apple Silicon
```bash
# Automatic optimization
# No configuration needed
# Check with Activity Monitor
```

#### AMD ROCm
```bash
export HSA_OVERRIDE_GFX_VERSION=gfx90c
export GPU_DEVICE_ORDINAL=0
```

### Memory Management

```bash
# Reduce memory footprint
export OLLAMA_NUM_GPU=0  # CPU only

# Monitor usage
free -h  # Linux
vm_stat  # macOS
Get-Process ollama | Select-Object ProcessName, @{Name="Memory (MB)"; Expression={[math]::Round($_.WorkingSet/1MB, 2)}}  # Windows
```

### Model Caching

```bash
# Keep model in memory
export OLLAMA_KEEP_ALIVE=10m

# Disable caching
export OLLAMA_KEEP_ALIVE=0

# Unload all models
curl http://localhost:11434/api/generate -d '{
  "model": "",
  "prompt": ""
}'
```

## Docker Configuration

### docker-compose.yml

```yaml
environment:
  - OLLAMA_NUM_PARALLEL=2
  - OLLAMA_NUM_GPU=1
  - OLLAMA_KEEP_ALIVE=5m
```

### Running with Different Resources

```bash
# Low resource mode
docker-compose -f docker-compose.yml \
  -e OLLAMA_NUM_PARALLEL=1 \
  -e OLLAMA_NUM_GPU=0 \
  up

# High performance mode
docker run -d \
  --gpus all \
  -e OLLAMA_NUM_PARALLEL=4 \
  -e OLLAMA_NUM_GPU=1 \
  ollama/ollama
```

## Health Checks

### API Health Endpoint

```python
@app.route('/health', methods=['GET'])
def health():
    return {
        'status': 'healthy',
        'timestamp': datetime.now().isoformat(),
        'ollama_connected': check_ollama_connection(),
        'models_available': get_available_models()
    }
```

### Manual Testing

```bash
# Check Ollama API
curl http://localhost:11434/api/tags

# Check custom API
curl http://localhost:8000/health

# Test model generation
curl -X POST http://localhost:8000/api/generate \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Test",
    "model": "mistral"
  }'
```

---

See also:
- [Installation Guide](./INSTALLATION.md)
- [Troubleshooting](./TROUBLESHOOTING.md)
- [Models](./MODELS.md)
