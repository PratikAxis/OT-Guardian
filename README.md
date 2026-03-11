# 🛡️ OT Guardian
### Surgical Instrument Tracking — AI-Powered, Locally Deployed

> Preventing Retained Surgical Items (RSI) in Indian hospitals using computer vision.
> Built for 19 million+ annual government surgeries with zero cloud dependency.

---

## 🚀 Setup (10 Minutes)

### Step 1 — Install Python packages
```bash
pip install -r requirements.txt
```

### Step 2 — Install Ollama (Local LLM)
```bash
# Linux / Mac
curl -fsSL https://ollama.ai/install.sh | sh

# Windows → download from https://ollama.ai/download
```

### Step 3 — Pull LLaMA3 model (one time, ~2GB)
```bash
ollama pull llama3.2
```

### Step 4 — Start the backend
```bash
uvicorn backend:app --host 0.0.0.0 --port 8000 --reload
```

### Step 5 — Open the frontend
```
Open frontend.html in your browser
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| POST | `/detect/image` | Single image detection |
| POST | `/analyze/video` | Full video analysis ← MAIN |
| GET | `/sessions` | All surgery history |
| GET | `/sessions/{id}` | Single session |
| GET | `/stats` | Dashboard stats |

### Test in browser:
```
http://localhost:8000/docs
```

---

## 🎯 How It Works

1. **Upload** surgical tray video (pre-op to post-op)
2. **YOLOv8** detects instruments in every sampled frame
3. **Pre-op baseline** (first 15% of video) vs **Post-op count** (last 15%)
4. **Missing instruments** = pre-op items not found post-op
5. **Local LLaMA3** generates clinical audit report
6. **SQLite** stores medicolegal session record

---

## 💡 India Impact

- 19M+ govt surgeries/year, zero automated tracking
- ₹5 per surgery to operate
- Works offline — no internet needed in OT
- One prevented RSI = ₹3.5 lakh saved in litigation
- DISHA compliant — patient data never leaves hospital

---

## 🔒 Privacy

**Zero data leaves the hospital.**
- No Firebase, no cloud APIs
- YOLOv8 runs locally
- LLaMA3 via Ollama runs locally
- SQLite database stored on hospital machine
# OT-Guardian
