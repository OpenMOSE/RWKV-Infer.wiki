# How to Run RWKV-Reka-3.1-Flash with RWKV-Infer: A Beginner's Guide

This guide will walk you through setting up and running RWKV-Reka-3.1-Flash using RWKV-Infer, explained in simple terms for beginners.

## 1. System Requirements

### Minimum Hardware Needed:
- **CPU Memory (RAM):** 32GB or more
- **GPU Memory (VRAM):** 24GB or more (some case works with 16GB)

### Tested and Confirmed Working GPUs:
**NVIDIA GPUs:**
- RTX A6000 (48GB)
- GeForce RTX 3090Ti (24GB)
- GeForce RTX 4090 (24GB)

**AMD GPUs:**
- Radeon Pro W7900 (48GB)
- Instinct MI100
- Instinct MI300

## 2. Installation Steps

### Step 1: Set Up Python Environment
First, you'll need to create a Python environment with version 3.12. You'll also need miniconda and curl installed on your system.

After setting up Python 3.12, install PyTorch based on your GPU type:

**For NVIDIA GPUs:**
```bash
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/cu126
```

**For AMD GPUs:**
```bash
pip3 install torch torchvision --index-url https://download.pytorch.org/whl/rocm6.4
```

### Step 2: Download RWKV-Infer
Clone the RWKV-Infer repository from GitHub:
```bash
git clone https://github.com/OpenMOSE/RWKV-Infer
```

### Step 3: Install Required Packages
Navigate to the RWKV-Infer directory and install the necessary dependencies:
```bash
pip install -r requirements_fla.txt
```

### Step 4: Download the Model
Download the RWKV-Reka-3.1-Flash model from:
https://huggingface.co/OpenMOSE/RWKV-Reka-3.1-Flash

Place the downloaded model in an appropriate directory (typically a `models/` folder).

### Step 5: Start the RWKV-Infer Server
Launch the server by running:
```bash
python rwkv_server_fla_fastapi.py --max_ctxlen 4096
```

### Step 6: Load the Model
Once the server is running, load the model using this command:

```bash
curl http://127.0.0.1:9000/loadmodel -X POST -H "Content-Type: application/json" -d '{
  "model_filename": "models/RWKV-Reka-3.1-Flash",
  "model_viewname": "RWKV-Reka 3.1 Flash",
  "model_strategy": "nf4",
  "adapter_filename": "",
  "adapter_mode": "",
  "template": "rekaflash3",
  "endtoken": "\n <sep>",
  "default_temperature": "0.6",
  "default_top_p": "0.3"
}'
```

**Important Notes about model_strategy:**
- Only `int8` and `nf4`, `attn_int8_ffn_int4` strategies work with this setup
- `int8` uses a custom Gemv kernel and runs faster with small batch sizes
- in rocm, need some code change in hqq gemlite. so please use int8.
- Choose based on your performance needs

If successful, you'll see:
```json
{"status": "success"}
```

### Step 7: Using the API
The server provides an OpenAI-compatible API endpoint at:
```
http://127.0.0.1:9000/v1
```

This endpoint only supports Chat Completions functionality.

## Recommended Chat Interface

For the best user experience, we highly recommend using **Open-webui** as your chat client. It provides an intuitive interface that works seamlessly with the RWKV-Infer server.

---

That's it! You're now ready to interact with RWKV-Reka-3.1-Flash through the API or your preferred chat interface. Enjoy exploring the capabilities of this powerful model!