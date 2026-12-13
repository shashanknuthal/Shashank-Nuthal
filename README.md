![Shashank Nuthal](assets/editorial-header.svg)

I work on applied machine learning and software products, with an emphasis on usable interfaces, local processing, reproducible experiments and clear system boundaries.

**[01 AgencyFlow](#agencyflow-ai) · [02 Driver Safety](#ai-driver-safety) · [03 SeqSense](#seqsense) · [04 CrowdWatch](#crowdwatch) · [Workbench](#workbench) · [Activity](#activity)**

## AgencyFlow AI

![AgencyFlow workflow animation](assets/editorial-agency.svg)

**Product engineering / agency operations**

AgencyFlow organizes content work around assignments, deadlines, revisions and recorded approval decisions. The platform and legacy Node application are independent systems with separate storage and schedulers.

**What it does**

- Generates template-based calendar drafts from themes and client guidelines without paid model calls.
- Tracks production deadlines seven calendar days before publication.
- Supports revision requests, internal approval and recorded client decisions.
- Provides activity history and an offline SQLite workflow.

<details>
<summary><b>Architecture &amp; implementation</b></summary>

Next.js dashboard → FastAPI → PostgreSQL. Redis and Celery support scheduled deadline checks. The offline Python server uses SQLite; the legacy Node application uses local JSON and files. Docker Compose defines the local platform environment.

</details>
<details>
<summary><b>Testing &amp; development direction</b></summary>

Isolated tests cover workflow transitions, sessions, SQLite constraints, backup checks and simulated monitoring failures. Browser, PostgreSQL and worker integration validation remains pending. The platform does not currently publish content or send live messages.

</details>

**Stack:** Next.js · FastAPI · PostgreSQL · Redis · Celery · SQLite · Node.js · Docker

*Private source repository; no public demo linked.*

## AI Driver Safety

[![Driver attention geometry animation](assets/editorial-driver.svg)](https://github.com/shashanknuthal/ai-driver-safety)

**Computer vision / temporal inference**

Transforms webcam frames into facial geometry and configurable attention cues, with local alerts and an event dashboard.

**What it does**

- Extracts eye aspect ratio, mouth aspect ratio and head pose using facial landmarks.
- Computes heuristic drowsiness and distraction scores.
- Runs optional temporal GRU inference as a separate auxiliary prediction.
- Records events in SQLite and visualizes them in Streamlit.

<details>
<summary><b>Architecture &amp; implementation</b></summary>

`main.py` captures frames; `features/face_processor.py` extracts geometry; `features/risk_engine.py` applies configurable rules. `models/runtime_model.py` supplies optional temporal inference. Camera settings, thresholds and alert options live in `config.yaml`.

</details>
<details>
<summary><b>Evaluation &amp; privacy</b></summary>

The included BiGRU checkpoint uses generated feature sequences, not validated real-driver data. Participant-independent real-data evaluation, class-wise metrics and latency measurements are needed. Camera frames are processed locally. Lighting, glasses and camera orientation affect results; the system is not certified for driving decisions.

</details>

**Stack:** Python · OpenCV · MediaPipe · NumPy · PyTorch · Streamlit · SQLite

**[Explore repository ↗](https://github.com/shashanknuthal/ai-driver-safety)**

## SeqSense

[![Sensor window animation](assets/editorial-seq.svg)](https://github.com/shashanknuthal/seqsense)

**Deep learning / human activity recognition**

Compares convolutional and recurrent architectures for classifying smartphone inertial sensor windows.

**Dataset &amp; capabilities**

- UCI HAR: 30 volunteers, six activities, nine channels, 128 samples per window at 50 Hz.
- Original subject-independent split: 7,352 training windows and 2,947 test windows.
- Five architectures: 1-D CNN, RNN, LSTM, GRU and CNN-LSTM.
- Flask interface accepts a numeric 128 × 9 CSV window.

<details>
<summary><b>Architecture &amp; reproducibility</b></summary>

`prepare_data.py` prepares inertial channels and train-only normalization. `models.py` defines classifiers. `train.py` implements early stopping, learning-rate scheduling, gradient clipping and metric export. `app.py` provides local predictions.

</details>
<details>
<summary><b>Model comparison &amp; next steps</b></summary>

The repository records previously reported accuracy of 92.37% for CNN, 91.38% for CNN-LSTM, 90.46% for RNN, 90.13% for LSTM and 89.62% for GRU. These figures have not been independently reproduced. Evaluation includes macro-F1, confusion matrices, parameter count and CPU latency. Live phone streaming is not implemented.

[UCI HAR dataset and attribution](https://archive.ics.uci.edu/dataset/240/human%2Bactivity%2Brecognition%2Busing%2Bsmartphones)

</details>

**Stack:** Python · PyTorch · Flask · NumPy

**[Explore repository ↗](https://github.com/shashanknuthal/seqsense)**

## CrowdWatch

[![Video detection animation](assets/editorial-crowd.svg)](https://github.com/shashanknuthal/crowdwatch)

**Video analytics / local-first monitoring**

Converts sampled video frames into interpretable person-count trends and an illustrative occupancy indicator.

**What it does**

- Provides a simulated monitoring dashboard with density zones and incident feed.
- Accepts MP4, MOV, AVI, MKV and WebM video uploads.
- Samples up to 90 frames using OpenCV's HOG person detector.
- Returns peak and average counts, trends and a heuristic score without cloud services.

<details>
<summary><b>Architecture &amp; API</b></summary>

`app.py` serves the local HTTP interface; `crowdwatch/analysis.py` contains the detector boundary; JavaScript and CSS implement the dashboard. `GET /api/health` reports service status and `POST /api/analyze` processes video uploads. Temporary uploaded files are removed after processing.

</details>
<details>
<summary><b>Evaluation &amp; development direction</b></summary>

The simulated dashboard is separate from uploaded-video analysis. HOG may miss people or generate false detections; the score is not a calibrated probability. Future work includes licensed modern detectors, tracking, calibrated zones and real-video evaluation. It is not a certified safety system.

</details>

**Stack:** Python · OpenCV · JavaScript · HTML · CSS

**[Explore repository ↗](https://github.com/shashanknuthal/crowdwatch)**

## Workbench

![Animated engineering technology index](assets/editorial-tools.svg)

**Machine learning:** vision, sequence models, preprocessing, baseline comparison.

**Product engineering:** frontend interfaces, API services, relational persistence, background jobs.

**Engineering practice:** version control, isolated tests, reproducible evaluation, local-first design and documented limitations.

## Activity

[![GitHub contribution streak](https://streak-stats.demolab.com?user=shashanknuthal&theme=transparent&hide_border=true)](https://github.com/shashanknuthal)

[Contribution history](https://github.com/shashanknuthal) · [All repositories](https://github.com/shashanknuthal?tab=repositories)

<details>
<summary>Portfolio implementation</summary>

The illustrations are original code-generated SVG schematics, not application screenshots or live inference. The separate [interactive index source](docs/index.html) is available but not hosted. Development and documentation are AI-assisted.

</details>
