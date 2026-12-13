![Shashank Nuthal — personal index](assets/signal-index.svg)

[Projects](#project-index) · [Tools](#workbench) · [Activity](#activity)

## Project index

### 01 / AgencyFlow AI

**Product engineering · Private source**

Agency teams coordinate content assignments, deadlines, revisions and approval decisions.

![01 / AgencyFlow AI — illustrative technical view](assets/exhibit-workflow.svg)

<details>
<summary><b>Inspect system architecture</b></summary>

Next.js → FastAPI → PostgreSQL; Redis and Celery support scheduled checks.

</details>

<details>
<summary><b>Explore the workflow</b></summary>

Planning creates template drafts; tasks move through internal review and recorded client decisions. Offline mode uses SQLite. Full-stack integration validation remains pending.

</details>

Source is private; no public demo currently linked.

---

### 02 / AI Driver Safety

**Computer vision · Attention monitoring**

Extracts facial geometry from webcam frames and produces local attention cues.

![02 / AI Driver Safety — illustrative technical view](assets/exhibit-landmarks.svg)

<details>
<summary><b>Inspect system architecture</b></summary>

OpenCV → MediaPipe → feature extraction → heuristic risk engine / optional temporal model → alerts.

</details>

<details>
<summary><b>Explore the inference pipeline</b></summary>

Eye and mouth geometry and head pose feed configurable risk cues. The temporal checkpoint uses generated data; independent real-world safety validation is required.

</details>

[Explore source code ↗](https://github.com/shashanknuthal/ai-driver-safety)

---

### 03 / SeqSense

**Deep learning · Human activity recognition**

Compares five neural architectures on smartphone inertial sensor windows.

![03 / SeqSense — illustrative technical view](assets/exhibit-signals.svg)

<details>
<summary><b>Inspect system architecture</b></summary>

UCI HAR → subject-independent splits → train-only normalization → CNN / RNN / LSTM / GRU / CNN-LSTM → Flask interface.

</details>

<details>
<summary><b>Explore the model comparison</b></summary>

The models classify six activities from 128 × 9 sensor windows. Previously reported benchmarks require independent reproduction.

</details>

[Explore source code ↗](https://github.com/shashanknuthal/seqsense)

---

### 04 / CrowdWatch

**Video analytics · Local processing**

Samples uploaded videos and estimates occupancy trends using a classical person detector.

![04 / CrowdWatch — illustrative technical view](assets/exhibit-occupancy.svg)

<details>
<summary><b>Inspect system architecture</b></summary>

Video → frame sampling → OpenCV HOG → aggregation → browser dashboard.

</details>

<details>
<summary><b>Explore detection and evaluation</b></summary>

The detector may miss people or produce false detections. Real-video evaluation and calibration remain pending; not a certified safety system.

</details>

[Explore source code ↗](https://github.com/shashanknuthal/crowdwatch)

---
## Workbench

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-222222?style=flat-square&logo=nextdotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-B59B00?style=flat-square&logo=javascript&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Activity

[![Contribution streak](https://streak-stats.demolab.com?user=shashanknuthal&theme=dark&hide_border=true)](https://github.com/shashanknuthal)

[Native contribution history](https://github.com/shashanknuthal) · [Interactive index source](docs/index.html) (hosting pending)

<sub>AI-assisted development. Project-specific evaluation status is documented in the repositories.</sub>
