# 🚩 CTF AI Lab — Local AI Stack for CTF Competitions

A fully dockerized, GPU-accelerated local AI environment designed for CTF (Capture The Flag) competitions. Features an intelligent model router that automatically switches between specialized models based on your query context — all running locally, no API keys, no censorship, no data leaving your machine.

![Stack](https://img.shields.io/badge/Ollama-latest-blue) ![WebUI](https://img.shields.io/badge/Open_WebUI-latest-green) ![Docker](https://img.shields.io/badge/Docker-Compose-blue) ![GPU](https://img.shields.io/badge/NVIDIA-GPU_Accelerated-76B900)

---

## 🧠 Model Team

| Model | Role | VRAM |
|---|---|---|
| `thirdeyeai/DeepSeek-R1-Distill-Qwen-7B-uncensored:Q8_0` | Reasoning, analysis, attack planning | ~8GB |
| `qwen2.5-coder:7b` | Exploit code, scripts, payloads | ~5GB |
| `minicpm-v:8b` | Screenshot analysis, OCR, vision | ~5GB |
| `bge-m3:567m` | Embeddings for RAG / document search | ~0.6GB |

The **CTF Router pipeline** automatically detects which model to use based on your message keywords — no manual switching needed.

---

## ⚙️ Stack

```
┌─────────────────────────────────┐
│        Browser :3000            │
│        Open WebUI               │
└────────────┬────────────────────┘
             │
┌────────────▼────────────────────┐
│        Pipelines :9099          │
│        CTF Router               │  ← routes to the right model
└──────┬──────────┬───────────────┘
       │          │
┌──────▼──┐  ┌────▼────────────────┐
│ Coder   │  │ Reasoning / Vision  │
│ qwen    │  │ DeepSeek / MiniCPM  │
└──────┬──┘  └────┬────────────────┘
       │          │
┌──────▼──────────▼───────────────┐
│        Ollama :11434            │  ← model server
│        GPU Accelerated          │
└─────────────────────────────────┘
```

---

## 📋 Requirements

- Ubuntu 22.04 / 24.04 (or Kali Linux)
- NVIDIA GPU (tested on GTX 1650 Mobile, 4GB VRAM)
- Docker + Docker Compose
- ~30GB free disk space (for all models)

---

## 🚀 Installation

### 1. NVIDIA Drivers

```bash
sudo apt update
sudo apt install -y nvidia-driver-535
sudo reboot
```

Verify:
```bash
nvidia-smi
```

### 2. Docker

```bash
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo usermod -aG docker $USER
newgrp docker
```

### 3. NVIDIA Container Toolkit

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update
sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

### 4. Clone & Start

```bash
git clone https://github.com/yourusername/ctf-ai-lab.git
cd ctf-ai-lab
docker compose up -d
```

### 5. Pull Models

```bash
# Start with the small one to verify GPU works
docker exec ollama ollama pull qwen2.5-coder:7b

# Embeddings
docker exec ollama ollama pull bge-m3:567m

# Vision
docker exec ollama ollama pull minicpm-v:8b

# Reasoning (largest — ~8GB)
docker exec ollama ollama pull thirdeyeai/DeepSeek-R1-Distill-Qwen-7B-uncensored:Q8_0
```

> ⚠️ If you have only 4GB VRAM (e.g. GTX 1650), use `deepseek-r1:7b` instead of the Q8_0 variant.

---

## 🖥️ Open WebUI Setup

1. Open **http://localhost:3000** and create an account
2. Go to **Admin Panel → Settings → Connections**
3. Click **"+"** next to **OpenAI API** section and add:
   ```
   URL:     http://pipelines:9099
   API Key: 0p3n-w3bu!
   ```
4. Go to **Documents** settings and set embedding model to `bge-m3:567m`
5. Start a new chat and select **CTF Router** from the model dropdown

---

## 🎯 CTF Router Logic

The router automatically picks the right model based on keywords in your message:

| Your message contains... | Model used |
|---|---|
| `code`, `script`, `exploit`, `payload`, `bash`, `python`, `xss`, `overflow`, `rop`... | `qwen2.5-coder:7b` |
| Image attachment | `minicpm-v:8b` |
| Everything else | `DeepSeek-R1 uncensored` |

Each response is prefixed with the model tag so you always know which model answered:
```
[CODER — qwen2.5-coder]
Here's a Python script that...
```

---

## 💬 Example Prompts

**Exploit writing (→ CODER):**
```
Write a python script that decodes base64 and tries ROT13 on the result
```

```
Write a pwntools script for a buffer overflow with offset 112 and no ASLR
```

**Analysis (→ REASONING):**
```
I found a service on port 4444 asking for a password. What attack vectors exist?
```

```
Explain how to approach a RSA challenge with small public exponent e=3
```

**Screenshot (→ VISION):**
Upload any screenshot and ask:
```
What do you see? Extract all text and identify any vulnerabilities or flags.
```

**RAG / Document search:**
Upload a writeup, source code, or documentation via the `+` button — the model will reference it automatically.

---

## 🔧 Useful Commands

```bash
# Check status
docker compose ps

# View logs
docker compose logs -f ollama
docker compose logs -f pipelines

# Restart everything
docker compose restart

# Check GPU usage inside container
docker exec ollama nvidia-smi

# List downloaded models
docker exec ollama ollama list

# Remove a model to free space
docker exec ollama ollama rm <model-name>

# Stop everything
docker compose down
```

---

## 📁 Project Structure

```
ctf-ai-lab/
├── docker-compose.yml       # All services definition
├── pipelines/
│   └── ctf_router.py        # Model router pipeline
└── README.md
```

---

## 🐛 Troubleshooting

| Problem | Solution |
|---|---|
| GPU not detected in Docker | Check `nvidia-smi` on host, restart Docker |
| Models very slow | GPU not used — check `docker exec ollama nvidia-smi` |
| CTF Router not in model list | Add pipelines as OpenAI endpoint, not Ollama |
| Port 11434 already in use | `sudo systemctl stop ollama` on host |
| Timeout on first response | Model loading into VRAM — wait ~30s and retry |
| Q8_0 too slow on 4GB GPU | Switch to `deepseek-r1:7b` (Q4, fits in 4GB) |

---

## 📝 Notes

- All models run **100% locally** — no data is sent to the internet
- Models are uncensored and optimized for security research
- The router shares conversation history across model switches — context is never lost
- BGE-M3 handles document embeddings automatically when you upload files to the chat

---

## 📄 License

MIT — do whatever you want with it. Good luck on your CTFs. 🚩
