# OrcaSAQ-2-27B-Uncensored

```
!pip install -q --force-reinstall \
  "fsspec[http]>=2023.1.0,<=2026.6.0" \
  "huggingface_hub>=1.0,<2.0"
```
```
!pip install -U huggingface_hub
```
```
from huggingface_hub import login

login()
```
```
!nvidia-smi

import torch

print("CUDA available:", torch.cuda.is_available())

if torch.cuda.is_available():
    print("GPU:", torch.cuda.get_device_name(0))
    print(
        "VRAM:",
        round(
            torch.cuda.get_device_properties(0).total_memory / 1024**3,
            2
        ),
        "GB"
    )
else:
    raise RuntimeError("GPU tidak terdeteksi!")
```
```
!apt-get update -qq
!apt-get install -y -qq build-essential cmake ninja-build \
    libcurl4-openssl-dev git wget

!pip install -q -U huggingface_hub hf_transfer requests
```
```
from huggingface_hub import whoami

try:
    user = whoami()
    print("Hugging Face login aktif")
    print("Username:", user["name"])
except Exception as e:
    raise RuntimeError(
        "Hugging Face belum login. Login melalui Colab terlebih dahulu."
    )
```
```
import os
from huggingface_hub import hf_hub_download

MODEL_REPO = "orcarouter/OrcaSAQ-2-Cyber-27B-Uncensored-GGUF"

MODEL_DIR = "/content/models"
os.makedirs(MODEL_DIR, exist_ok=True)

MODEL_PATH = hf_hub_download(
    repo_id=MODEL_REPO,
    filename="OrcaSAQ-2-27B-Uncensored.gguf",
    local_dir=MODEL_DIR
)

print("Model downloaded:", MODEL_PATH)
print(
    "Model size:",
    round(os.path.getsize(MODEL_PATH) / 1024**3, 2),
    "GB"
)
```
```
%cd /content

!git clone https://github.com/ggml-org/llama.cpp.git

%cd /content/llama.cpp

!cmake -B build \
    -DGGML_CUDA=ON \
    -DCMAKE_BUILD_TYPE=Release

!cmake --build build \
    --config Release \
    --target llama-server \
    -j 8
```
```
import os
import subprocess
import time
import requests
import secrets

MODEL_NAME = "OrcaSAQ-2-27B-Uncensored"

CONTEXT_SIZE = 262144
PORT = 8081

API_KEY = secrets.token_urlsafe(32)

SERVER_BIN = "/content/llama.cpp/build/bin/llama-server"

SERVER_ARGS = [
    SERVER_BIN,

    "-m", MODEL_PATH,

    "--alias", MODEL_NAME,

    "-ngl", "99",

    "-c", str(CONTEXT_SIZE),

    "-b", "2048",
    "-ub", "512",

    "--flash-attn", "on",

    "--cache-type-k", "q8_0",
    "--cache-type-v", "q8_0",

    "--parallel", "1",

    "--host", "127.0.0.1",
    "--port", str(PORT),

    "--api-key", API_KEY,

    "--temp", "1.0",
    "--top-p", "0.95",
    "--top-k", "20"
]

print("Context:", CONTEXT_SIZE)
print("Model:", MODEL_NAME)
print("KV Cache: Q8_0")
print("Flash Attention: ON")
print("Port:", PORT)
print("API Key generated")
```
```
SERVER_LOG = open("/content/llama-server.log", "w")

server = subprocess.Popen(
    SERVER_ARGS,
    stdout=SERVER_LOG,
    stderr=subprocess.STDOUT
)

print("Starting model server...")

for i in range(180):
    if server.poll() is not None:
        raise RuntimeError(
            "Server berhenti. Periksa /content/llama-server.log"
        )

    try:
        response = requests.get(
            f"http://127.0.0.1:{PORT}/health",
            timeout=3
        )

        if response.status_code == 200:
            print("MODEL SERVER READY")
            break

    except requests.RequestException:
        pass

    time.sleep(5)

else:
    raise TimeoutError("Model server belum siap.")
```
```
r = requests.get(
    "http://127.0.0.1:8081/v1/models",
    headers={"Authorization": f"Bearer {API_KEY}"}
)

print(r.status_code)
print(r.json())
```
```
!wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb \
    -O /content/cloudflared.deb

!dpkg -i /content/cloudflared.deb

!which cloudflared
!cloudflared --version
```
```
import requests

r = requests.get(
    "http://127.0.0.1:8081/health",
    timeout=10
)

print("Local server:", r.status_code)
print(r.text)
```
```
import subprocess
import time
import re
import os
import shutil

# Cari executable
CLOUDFLARED = shutil.which("cloudflared")

if not CLOUDFLARED:
    CLOUDFLARED = "/usr/bin/cloudflared"

if not os.path.exists(CLOUDFLARED):
    raise RuntimeError("cloudflared belum terinstall.")

# Hentikan tunnel lama jika masih aktif
try:
    tunnel.terminate()
    tunnel.wait(timeout=5)
except:
    pass

# Start tunnel baru
TUNNEL_LOG_PATH = "/content/cloudflared.log"

tunnel_log = open(TUNNEL_LOG_PATH, "w")

tunnel = subprocess.Popen(
    [
        CLOUDFLARED,
        "tunnel",
        "--no-autoupdate",
        "--url",
        "http://127.0.0.1:8081"
    ],
    stdout=tunnel_log,
    stderr=subprocess.STDOUT
)

TUNNEL_URL = None

for i in range(60):
    if tunnel.poll() is not None:
        break

    time.sleep(2)

    with open(TUNNEL_LOG_PATH) as f:
        logs = f.read()

    match = re.search(
        r"https://[a-z0-9-]+\.trycloudflare\.com",
        logs
    )

    if match and "Registered tunnel connection" in logs:
        TUNNEL_URL = match.group(0)
        break

if TUNNEL_URL:
    print("CLOUDFLARE TUNNEL CONNECTED")
    print("URL:", TUNNEL_URL)
    print("API:", TUNNEL_URL + "/v1")
else:
    print("Tunnel belum berhasil terkoneksi.")
    print(logs[-5000:])
```
```
import requests

if not TUNNEL_URL:
    raise RuntimeError("TUNNEL_URL belum tersedia.")

try:
    r = requests.get(
        TUNNEL_URL + "/health",
        timeout=30
    )

    print("HTTP Status:", r.status_code)
    print("Response:", r.text)

except requests.exceptions.RequestException as e:
    print("Tunnel connection error:", e)
```
```
import requests

r = requests.get(
   "http://127.0.0.1:8081/slots",
   headers={"Authorization": f"Bearer {API_KEY}"}
)

data = r.json()

for slot in data:
   print(f"Context      : {slot.get('n_ctx', 'N/A'):,}")
   print(f"Prompt Tokens: {slot.get('n_prompt_tokens', 0):,}")
```
```
print("Model:", MODEL_NAME)
print("API Base URL:", TUNNEL_URL + "/v1")
print("API Key:", API_KEY)
print("Context:", CONTEXT_SIZE)
```
Matikan proses lama
```
import subprocess
import time

subprocess.run(["pkill", "-9", "-f", "llama-server"], check=False)
time.sleep(3)

print("Proses llama-server dihentikan.")
```
Jalankan ulang model
```
server_process = subprocess.Popen(
    SERVER_ARGS,
    stdout=open("/content/llama-server.log", "w"),
    stderr=subprocess.STDOUT
)

time.sleep(10)

print("Server PID:", server_process.pid)
print("Server running:", server_process.poll() is None)
```
Cek status model
```
import requests

r = requests.get("http://127.0.0.1:8081/health", timeout=10)
print("Status:", r.status_code)
print(r.json())
```
