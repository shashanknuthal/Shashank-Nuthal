![Shashank Nuthal — personal index](assets/signal-index.svg)

[![Projects](assets/nav-projects.svg)](#project-index) [![Workbench](assets/nav-tools.svg)](#workbench) [![Activity](assets/nav-activity.svg)](#activity)

## Project index

### AgencyFlow AI

![AgencyFlow AI](assets/title-workflow.svg)

**Product engineering · Private source**

Agency teams coordinate content assignments, deadlines, revisions and approval decisions.

![01 / AgencyFlow AI — illustrative technical view](assets/exhibit-workflow.svg)

<details>
<summary><img src="assets/architecture.svg" alt="Inspect system architecture" width="230"></summary>

Next.js → FastAPI → PostgreSQL; Redis and Celery support scheduled checks.

</details>

<details>
<summary><img src="assets/details.svg" alt="Explore the workflow" width="230"> Explore the workflow</summary>

Planning creates template drafts; tasks move through internal review and recorded client decisions. Offline mode uses SQLite. Full-stack integration validation remains pending.

</details>

Source is private; no public demo currently linked.

---

### AI Driver Safety

![AI Driver Safety](assets/title-landmarks.svg)

**Computer vision · Attention monitoring**

Extracts facial geometry from webcam frames and produces local attention cues.

![02 / AI Driver Safety — illustrative technical view](assets/exhibit-landmarks.svg)

<details>
<summary><img src="assets/architecture.svg" alt="Inspect system architecture" width="230"></summary>

OpenCV → MediaPipe → feature extraction → heuristic risk engine / optional temporal model → alerts.

</details>

<details>
<summary><img src="assets/details.svg" alt="Explore the inference pipeline" width="230"> Explore the inference pipeline</summary>

Eye and mouth geometry and head pose feed configurable risk cues. The temporal checkpoint uses generated data; independent real-world safety validation is required.

</details>

[![Open ai-driver-safety source](assets/source-driver.svg)](https://github.com/shashanknuthal/ai-driver-safety)

---

### SeqSense

![SeqSense](assets/title-signals.svg)

**Deep learning · Human activity recognition**

Compares five neural architectures on smartphone inertial sensor windows.

![03 / SeqSense — illustrative technical view](assets/exhibit-signals.svg)

<details>
<summary><img src="assets/architecture.svg" alt="Inspect system architecture" width="230"></summary>

UCI HAR → subject-independent splits → train-only normalization → CNN / RNN / LSTM / GRU / CNN-LSTM → Flask interface.

</details>

<details>
<summary><img src="assets/details.svg" alt="Explore the model comparison" width="230"> Explore the model comparison</summary>

The models classify six activities from 128 × 9 sensor windows. Previously reported benchmarks require independent reproduction.

</details>

[![Open seqsense source](assets/source-seq.svg)](https://github.com/shashanknuthal/seqsense)

---

### CrowdWatch

![CrowdWatch](assets/title-occupancy.svg)

**Video analytics · Local processing**

Samples uploaded videos and estimates occupancy trends using a classical person detector.

![04 / CrowdWatch — illustrative technical view](assets/crowd-motion.svg)

<details>
<summary><img src="assets/architecture.svg" alt="Inspect system architecture" width="230"></summary>

Video → frame sampling → OpenCV HOG → aggregation → browser dashboard.

</details>

<details>
<summary><img src="assets/details.svg" alt="Explore detection and evaluation" width="230"> Explore detection and evaluation</summary>

The detector may miss people or produce false detections. Real-video evaluation and calibration remain pending; not a certified safety system.

</details>

[![Open crowdwatch source](assets/source-crowd.svg)](https://github.com/shashanknuthal/crowdwatch)

---
## Workbench

![Animated technology workbench](assets/motion-workbench.svg)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-222222?style=flat-square&logo=nextdotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-B59B00?style=flat-square&logo=javascript&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Activity

![Animated activity heading](assets/activity-motion.svg)

[![Contribution streak](https://streak-stats.demolab.com?user=shashanknuthal&theme=dark&hide_border=true)](https://github.com/shashanknuthal)

[![Contribution history](assets/history.svg)](https://github.com/shashanknuthal) [![Interactive index source code](assets/index.svg)](docs/index.html)

Interactive index is source code; hosting is not configured.

<sub>AI-assisted development. Project-specific evaluation status is documented in the repositories.</sub>
