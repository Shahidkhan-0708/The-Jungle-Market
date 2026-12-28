# 🌿 The Jungle Market

**A voice-first marketplace prototype for rural artisans in India.**

The Jungle Market helps rural makers draft craft listings from their natural voice and a single raw photograph, instead of filling complex forms. It includes Beckn/ONDC-style search/select/init route handlers in code; formal ONDC network compliance/certification is **not yet verified** and remains on the roadmap.

---

## ✨ Core Features (status-labeled)

* **🎙️ Voice-to-Listing AI Scribe (implemented, browser-dependent):** The native Web Speech API transcribes artisan speech in the browser (Chrome-family browsers; microphone permission required), and the `/api/analyze-craft` route structures transcript + photo into a listing draft (Title, Category, Materials, Story) via a local ML server when available, otherwise an LLM API fallback. End-to-end quality depends on browser, microphone, and configured API keys.
* **📸 AI Image Analysis & Background Removal (implemented, optional ML backend):** A local ML pipeline (`rembg` + PyTorch, optional `ml` extras) can isolate the craft from workbench backgrounds; dimension/price fields in the listing draft are model estimates, not measured metrology.
* **🤖 Generative UI Chatbot:** An interactive AI assistant that streams live React components (Product Cards, Pricing Spectrums) directly into the chat interface for urban buyers.
* **⚖️ Fair Pricing (roadmap / unverified):** CatBoost is declared as an optional ML dependency and pricing design docs exist, but no trained `.cbm` model or training/evaluation data is committed in this repo yet, so no payout guarantee is claimed.
* **🛋️ 3D Preview (implemented) & AR (roadmap):** React Three Fiber renders `.glb` craft models in 3D when a model URL is provided (procedural fallback otherwise). The AR button is currently a placeholder alert; WebXR/QuickLook projection is not implemented yet.

---

## 🏗️ Architecture

We employ a **Hybrid Machine Learning Architecture**:
1. **Primary Pipeline (Local Cloud):** The Next.js frontend routes heavy tasks to our dedicated Python FastAPI server (CatBoost, PyTorch) for highly specialized predictions.
2. **Fallback Pipeline (LLM Cloud):** If the local ML server is down or times out (6s), the analyze route falls back to an LLM API. This improves resilience; no uptime percentage is claimed or measured yet.

---

## 💻 Tech Stack
* **Frontend / Core:** Next.js (App Router), TypeScript, Tailwind CSS, Radix UI.
* **3D Engine:** React Three Fiber, Three.js, Drei.
* **AI & Compute:** Vercel AI SDK, Google Gemini 2.5 Flash, Web Speech API.
* **Local Backend:** Python, FastAPI, CatBoost, PyTorch.

---

## 🚀 Getting Started

### 1. Frontend Setup (Next.js)
```bash
cd jungle-market
pnpm install
# Add your Gemini/OpenRouter keys to .env
npm run dev
```
The app will be available at `http://localhost:3000`.

### 2. Local ML Backend Setup (Python)
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn jungle_market.main:app --reload
```
The local ML server will start at `http://127.0.0.1:8000`.
