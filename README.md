<div align="center">
  <img src="assets/logo.png" alt="VoiceGuard AI Logo" width="110" />
  <h1>VoiceGuard AI — Integrated Spoof-Aware Speaker Verification (SASV)</h1>
  <p>
    <strong>Enterprise-grade biometric voice authentication combining Deep Speaker Verification, Raw-Waveform Anti-Spoofing, and Dynamic Acoustic Liveness</strong>
  </p>

  [![Python 3.10–3.12](https://img.shields.io/badge/python-3.10--3.12-blue.svg)](https://www.python.org/downloads/)
  [![PyTorch](https://img.shields.io/badge/PyTorch-2.5+-ee4c2c.svg)](https://pytorch.org/)
  [![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg)](https://fastapi.tiangolo.com)
  [![SpeechBrain](https://img.shields.io/badge/SpeechBrain-ECAPA--TDNN-orange.svg)](https://speechbrain.github.io/)
  [![AASIST](https://img.shields.io/badge/Anti--Spoofing-AASIST-red.svg)](https://github.com/clovaai/aasist)
  [![Whisper](https://img.shields.io/badge/Liveness-OpenAI%20Whisper-brightgreen.svg)](https://github.com/openai/whisper)
  [![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)
</div>

---

## 📌 Overview & Motivation

Modern generative AI (neural vocoders, diffusion audio synthesizers, and zero-shot voice cloning) can replicate a speaker's vocal timbre from just a few seconds of reference speech. Traditional **Automatic Speaker Verification (ASV)** systems verify acoustic identity but cannot distinguish a living human from a synthetic clone or loudspeaker replay.

**VoiceGuard AI** implements a three-tier **Spoof-Aware Speaker Verification (SASV)** defense pipeline that validates every authentication attempt across three independent security dimensions before granting access:

1. **Identity:** *"Does this voice match the enrolled speaker's acoustic template?"* &rarr; **SpeechBrain ECAPA-TDNN** (`192`-dim embeddings)
2. **Authenticity:** *"Is this speech from a living human or an AI deepfake / replay attack?"* &rarr; **AASIST** (raw-waveform graph attention countermeasure)
3. **Liveness:** *"Is the speaker actively reciting a randomized, single-use phrase right now?"* &rarr; **OpenAI Whisper ASR** (`45s` TTL dynamic challenge)

---

## 🏛️ System Architecture

<p align="center">
  <img src="assets/system-architecture.png" alt="VoiceGuard AI System Architecture" width="100%" />
</p>

### End-to-End Operational Flow & Safeguard Gating

Unconstrained linear fusion alone can allow high-similarity voice clones (`s_asv`) to overpower negative countermeasure scores (`s_cm`). To close this vulnerability, VoiceGuard AI enforces a **strict mandatory anti-spoof safeguard gate** (`require_cm_gate = True`) alongside learned score fusion:

<p align="center">
  <img src="assets/operational-flow.png" alt="Integrated SASV Operational Flow" width="100%" />
</p>

<details>
<summary>View Mermaid Decision Pipeline</summary>

```mermaid
graph TD
    A["Microphone Input (16 kHz Mono PCM WAV)"] --> B["AudioProcessor (Peak Norm 0.95 & RMS Check)"]

    B --> C{"RMS >= 0.003?"}
    C -- "No" --> D["ACCESS_DENIED (POOR_AUDIO_QUALITY)"]
    C -- "Yes" --> E["OpenAI Whisper ASR (small.en · 45s TTL)"]

    E --> F{"Valid Nonce, Target Word & 2-Digit Code?"}
    F -- "No" --> G["ACCESS_DENIED (CHALLENGE_FAILED)"]
    F -- "Yes" --> H["AASIST Raw-Waveform CM (64,600 samples)"]
    F -- "Yes" --> I["ECAPA-TDNN Speaker Embedding (192-d Cosine)"]

    H --> J{"s_cm >= Spoof Threshold?"}
    J -- "No (Strict Gate)" --> K["ACCESS_DENIED (SUSPECTED_SPOOF)"]
    J -- "Yes" --> L["Learned Score Fusion Engine"]
    I --> L

    L --> M{"Fused Score >= Policy Threshold?"}
    M -- "Yes" --> N["ACCESS_GRANTED (AUTHENTICATED)"]
    M -- "No" --> O["ACCESS_DENIED (SPEAKER_MISMATCH / MARGINAL / DUAL)"]
```

</details>

---

## 🖥️ Workspace Interface & Screenshots

VoiceGuard AI includes a zero-build static web workspace served at `/ui/` (or deployable independently on Vercel) featuring real-time microphone capture, waveform diagnostics, challenge generation, explainable verification evidence, and persistent recording history.

### 1. Workspace Overview & Live Authentication

| Workspace Dashboard | Live Voice Challenge & Signal Comparison |
| :---: | :---: |
| <img src="assets/ui-overview.png" alt="VoiceGuard AI Overview Dashboard" width="100%" /> | <img src="assets/ui-authenticate.png" alt="Live Authentication with Challenge and Waveform Comparison" width="100%" /> |
| *Real-time backend/GPU telemetry, enrolled speaker metrics, and 4-step verification overview.* | *45-second dynamic spoken challenge paired with live reference vs. probe waveform plots.* |

### 2. Explainable Verification Verdict & Signal Inspection

| Verification Verdict & Gate Breakdown | Paired Waveform & Audio-Quality Inspection |
| :---: | :---: |
| <img src="assets/ui-verdict.png" alt="Verification Result and Decision Evidence" width="100%" /> | <img src="assets/ui-results.png" alt="Paired Reference vs Probe Waveform Inspection" width="100%" /> |
| *Individual speaker similarity, anti-spoof, and fused scores with Whisper transcription check.* | *Shared time-scale plots highlighting low-energy and clipping regions across samples.* |

### 3. Speaker Enrollment, History & Benchmarks

| Multi-Phrase Speaker Registration | Detection & Recording History |
| :---: | :---: |
| <img src="assets/ui-users.png" alt="Speaker Registration and Voiceprint Registry" width="100%" /> | <img src="assets/ui-history.png" alt="Detection and Recording History" width="100%" /> |
| *3-phrase guided microphone registration with anti-spoof screening during enrollment.* | *Persistent history of microphone, uploaded, and synthetic demo verification attempts.* |

<p align="center">
  <img src="assets/ui-benchmark.png" alt="SASV 2022 Official Evaluation Benchmark Table in UI" width="85%" />
  <br />
  <em>Interactive SASV 2022 Evaluation Benchmark comparison rendered directly from the API.</em>
</p>

---

## 🚀 Key Technical Capabilities

- **Speaker Verification (`SpeechBrain ECAPA-TDNN`):** Uses `speechbrain/spkrec-ecapa-voxceleb` with Squeeze-and-Excitation channel attention and Attentive Statistical Pooling to extract L2-normalized `192`-dimensional voiceprints.
- **Raw-Waveform Anti-Spoofing (`AASIST`):** Executes Clova AI's canonical AASIST (`SpeechAntiSpoofingBenchmarks/AASIST`, SHA-256 verified `51d2d9cf...`) directly on `64,600`-sample 16 kHz waveforms using SincNet filterbanks and heterogeneous spectro-temporal graph attention networks.
- **Dynamic Spoken Challenge (`OpenAI Whisper`):** Issues HMAC-SHA256 signed, single-use 3-token prompts (lead-in word + target noun + random 2-digit number, `45s` TTL) decoded deterministically with Whisper `small.en` (`beam_size=5`, `temperature=0`, `fp16=False`) to stop static replay and pre-recorded attacks.
- **Enrollment Spoof Gate:** Every enrollment utterance undergoes RMS quality checks and AASIST countermeasure screening before creating a speaker template.
- **Split Frontend / Backend Architecture:** Clean separation between [`frontend/`](frontend/) (Vercel-ready static UI) and [`backend/`](backend/) (FastAPI + Docker/Railway-ready ML API).

---

## 📂 Repository Structure

```text
├── assets/                                  # README diagrams and live UI screenshots
├── frontend/                                # Static web workspace (Vercel-ready)
│   ├── index.html                           # Single-page application shell
│   ├── app.js                               # WebAudio 16kHz capture, STFT, evidence charts & API client
│   ├── styles.css                           # Responsive UI design system
│   ├── logo.png                             # Brand icon
│   └── vercel.json                          # Vercel static routing and headers
├── backend/                                 # FastAPI + PyTorch ML backend
│   ├── src/
│   │   ├── api/                             # FastAPI server, input validation & history persistence
│   │   ├── core/                            # AudioProcessor, ChallengeManager, Enrollment & Decision Engine
│   │   ├── models/                          # ECAPA-TDNN & AASIST inference wrappers
│   │   ├── eval/                            # SASV 2022 protocol scorer & EER metrics
│   │   ├── train/                           # Logistic regression score fusion trainer
│   │   └── data/                            # Protocol dataset builder
│   ├── models/                              # Fusion weights (sasv_fusion.pt) & calibration metadata
│   ├── data/                                # Protocols, benchmark tables, pilot clips & enrolled voiceprints
│   ├── scripts/                             # Server launcher, calibration, diagnostics & verification tests
│   ├── docs/                                # Technical guide, UI review & security provenance notes
│   ├── Dockerfile                           # Container image with ffmpeg & libsndfile1
│   ├── docker-compose.yml                   # Local/cloud container orchestration
│   ├── railway.json                         # Railway Docker deployment config
│   ├── requirements-runtime.txt             # Python runtime packages
│   ├── main_smoke_test.py                   # Pilot smoke test CLI
│   └── start_project.ps1                    # Backend PowerShell starter
├── start_backend.ps1                        # Root one-click Windows backend launcher
└── LICENSE                                  # MIT License
```

---

## ⚡ Quickstart Guide

### 1. Prerequisites
- **OS:** Windows 10/11 or Linux
- **Python:** 3.10 – 3.12 (`torch` + `torchaudio` with CUDA recommended; CPU supported)
- **System Tools:** `ffmpeg` and `libsndfile1` (for audio decoding)

### 2. Installation

```bash
git clone https://github.com/satheesh067/An-Integrated-Spoof-Aware-Speaker-Verification-for-Secure-Voice-Authentication.git
cd An-Integrated-Spoof-Aware-Speaker-Verification-for-Secure-Voice-Authentication

# Create and activate virtual environment
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux/macOS:
source .venv/bin/activate

# Install PyTorch (visit pytorch.org for your CUDA/CPU wheel), then runtime dependencies:
pip install -r backend/requirements-runtime.txt
```

### 3. Run Locally

Using the Windows launcher (warms ECAPA-TDNN, AASIST, and Whisper before serving):
```powershell
.\start_backend.ps1
```

Or run directly with Python from `backend/`:
```bash
cd backend
python scripts/run_project.py --warmup
```

Access the application:
- **Web Dashboard:** `http://127.0.0.1:8000/ui/` (or `/app`)
- **Swagger API Docs:** `http://127.0.0.1:8000/docs`
- **Health Telemetry:** `http://127.0.0.1:8000/health`

---

## 🌐 Deployment Guide (Frontend + Backend)

Because PyTorch, SpeechBrain, AASIST, and Whisper weights require ~3 GB RAM and >2.5 GB disk (exceeding serverless limits), the repository is split for hybrid deployment:

### Frontend on Vercel
1. Import this repository into [Vercel](https://vercel.com).
2. Set **Root Directory** to `frontend` and Framework Preset to **Other**.
3. Deploy — Vercel automatically serves the UI over **HTTPS** (required by browsers for microphone capture on remote domains).
4. Open the **Settings** tab in the deployed UI and set **API base URL** to your backend URL.

### Backend via Docker / Cloud Host
Build and run the containerized API from [`backend/`](backend/):
```bash
cd backend
docker compose up --build
```
*(Or expose a local GPU-accelerated backend securely over HTTPS during demos using a Cloudflare Quick Tunnel: `cloudflared tunnel --url http://127.0.0.1:8000`.)*

---

## 🔌 Core REST API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | System status, model readiness, active device, and GPU VRAM telemetry |
| `GET` | `/api/v1/challenge?username={id}` | Issues a single-use spoken challenge phrase (`45s` TTL, HMAC-signed) |
| `POST` | `/api/v1/enroll` | Enrolls a speaker from genuine WAV clips after anti-spoof verification |
| `GET` | `/api/v1/users` | Lists enrolled speakers and embedding metadata |
| `DELETE` | `/api/v1/users/{username}` | Deletes an enrolled speaker template and metadata |
| `GET` | `/api/v1/users/{username}/reference` | Streams the enrolled reference WAV for waveform comparison |
| `POST` | `/api/v1/authenticate` | Runs challenge, AASIST CM, ECAPA-TDNN ASV, and fused decision gates |
| `GET` | `/api/v1/recordings` | Returns persistent verification & recording history |
| `POST` | `/api/v1/demo-voice` | Synthesizes a generic non-cloned challenge sample (Windows TTS) |
| `GET` | `/api/v1/benchmark` | Returns saved SASV 2022 evaluation metrics |

---

## 📊 Benchmarking & Calibration

### Official Offline SASV 2022 Evaluation (`102,579` Trials)

Measured results stored in [`backend/data/benchmark/official_eval_comparison.csv`](backend/data/benchmark/official_eval_comparison.csv) on precomputed SASV 2022 baseline representations:

| System | SASV-EER (%) | SV-EER (%) | SPF-EER (%) | Target Acc (%) | Impostor Rej (%) | Spoof Rej (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Standalone ASV (ECAPA-TDNN)** | 23.84 | 1.64 | 30.75 | 98.08 | 98.84 | 33.50 |
| **Standalone CM (AASIST)** | 24.50 | 48.92 | 0.66 | 99.81 | 1.13 | 98.16 |
| **SASV Baseline 1 (Score-Sum)** | 22.36 | 43.11 | 0.65 | N/A | N/A | N/A |
| **Cascaded Tandem Baseline** | N/A | N/A | N/A | 97.97 | 98.85 | 99.42 |
| **Learned Score Fusion (`DEV EER`, $\tau=0.72$)** | **2.63** | 3.58 | 1.49 | 97.36 | 93.40 | 99.51 |
| **Learned Score Fusion (`Strict`, $\tau=1.36$)** | **2.63** | 3.58 | 1.49 | 93.76 | 98.87 | **99.92** |

> [!NOTE]
> **Live Pipeline Scope (`EXPERIMENTAL_PILOT_ONLY`):** The live microphone service runs SpeechBrain ECAPA-TDNN and end-to-end raw-waveform AASIST with separate pilot-calibrated thresholds in [`backend/models/live_pipeline_metadata.json`](backend/models/live_pipeline_metadata.json) (`strict_security`: speaker $\ge 0.3237$, CM $\ge -4.0694$, fusion $\ge 0.5052$ with mandatory CM gate). See [`backend/docs/benchmark_provenance_and_security_analysis.md`](backend/docs/benchmark_provenance_and_security_analysis.md) for provenance details.

---

## 🧪 Running Verification Tests

Run the backend unit, contract, and checkpoint suites from [`backend/`](backend/):

```powershell
cd backend
..\.venv\Scripts\python.exe scripts/test_ui_backend_regressions.py
..\.venv\Scripts\python.exe scripts/test_api_ui_contracts.py
..\.venv\Scripts\python.exe scripts/test_capture_preprocessing.py
..\.venv\Scripts\python.exe scripts/test_challenge_decoding.py
..\.venv\Scripts\python.exe scripts/verify_checkpoint_and_score_equivalence.py
..\.venv\Scripts\python.exe scripts/test_backend.py
..\.venv\Scripts\python.exe main_smoke_test.py --run-all
```

---

## 📜 License

Released under the [MIT License](LICENSE).
