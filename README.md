![Shashank Nuthal](assets/editorial-header.svg)

I work on applied machine learning and software products, with an emphasis on usable interfaces, local processing, reproducible experiments and clear system boundaries.

**[Interactive portfolio ↗](https://shashanknuthal.github.io/Shashanknuthal/)**

**[01 AgencyFlow](#agencyflow-ai) · [02 Driver Safety](#ai-driver-safety) · [03 SeqSense](#seqsense) · [04 CrowdWatch](#crowdwatch) · [Workbench](#workbench) · [Activity](#activity)**

## AgencyFlow AI

![AgencyFlow AI interface illustration 1](assets/agencyflow-ai-preview-1.svg)

![AgencyFlow AI interface illustration 2](assets/agencyflow-ai-preview-2.svg)

*Source-based interface illustrations; not captured screenshots.*

![AgencyFlow workflow animation](assets/editorial-agency.svg)

**Product engineering / agency operations**

AgencyFlow organizes content work around assignments, deadlines, revisions and recorded approval decisions. The platform and legacy Node application are independent systems with separate storage and schedulers.

**What it does**

- Generates template-based calendar drafts from themes and client guidelines without paid model calls.
- Tracks production deadlines seven calendar days before publication.
- Supports revision requests, internal approval and recorded client decisions.
- Provides activity history and an offline SQLite workflow.

### Why this project exists

Creative agencies and content teams often coordinate briefs, deadlines and approvals across spreadsheets and messages. AgencyFlow brings those decisions into a structured workflow.

**Target users:** Agency owners, account managers, content creators and reviewers.

**Example use case:** An account manager prepares a campaign calendar, assigns content to a creator, requests revisions, approves the revised work internally and records the client's decision. The activity history preserves the sequence of decisions.

**Practical value:** Centralized task status, clearer ownership and traceable approvals; time savings have not been measured.

### How it works

![Next.js UI to FastAPI to PostgreSQL to Redis / Celery](assets/pipeline-agency.svg)

Next.js dashboard → FastAPI → PostgreSQL. Redis and Celery support scheduled deadline checks. The offline Python server uses SQLite; the legacy Node application uses local JSON and files. Docker Compose defines the local platform environment.

The offline server runs independently of the container stack. A revision can be requested with a reason, edited, submitted, approved internally and followed by a recorded client decision. Activity records expose the resulting workflow state.

### Technologies used

| Technology | Role in this project |
| --- | --- |
| Next.js | Dashboard and user-facing workflow |
| FastAPI / Python | API and workflow transitions |
| PostgreSQL | Relational platform storage |
| Redis / Celery | Scheduled deadline checks and background jobs |
| SQLite | Persistent offline workflow |
| Node.js / JSON | Separate legacy application |
| Docker Compose | Local multi-service environment |

### Testing & development direction

Isolated tests cover workflow transitions, sessions, SQLite constraints, backup checks and simulated monitoring failures. Browser, PostgreSQL and worker integration validation remains pending. The platform does not currently publish content or send live messages.

**Stack:** Next.js · FastAPI · PostgreSQL · Redis · Celery · SQLite · Node.js · Docker

**Application access:** Private application; hosted sandbox pending. [Portfolio project overview](https://shashanknuthal.github.io/Shashanknuthal/#agencyflow)

## AI Driver Safety

![AI Driver Safety interface illustration 1](assets/ai-driver-safety-preview-1.svg)

![AI Driver Safety interface illustration 2](assets/ai-driver-safety-preview-2.svg)

*Source-based interface illustrations; not captured screenshots.*

[![Driver attention geometry animation](assets/editorial-driver.svg)](https://github.com/shashanknuthal/ai-driver-safety)

**Computer vision / temporal inference**

Transforms webcam frames into facial geometry and configurable attention cues, with local alerts and an event dashboard.

**What it does**

- Extracts eye aspect ratio, mouth aspect ratio and head pose using facial landmarks.
- Computes heuristic drowsiness and distraction scores.
- Runs optional temporal GRU inference as a separate auxiliary prediction.
- Records events in SQLite and visualizes them in Streamlit.

### Why this project exists

Driver attention can fluctuate during long journeys. This project explores how ordinary webcam footage can be converted into interpretable attention indicators without sending camera frames to a cloud service.

**Target users:** Computer vision researchers and developers exploring driver-monitoring interfaces.

**Example use case:** In a stationary, controlled demonstration, a participant changes eye closure, mouth opening or head orientation. The application extracts facial geometry, updates heuristic cues, issues configured alerts and logs events for later inspection.

**Practical value:** An inspectable local pipeline for studying attention cues; not a validated accident-prevention system.

### How it works

![Webcam to MediaPipe to EAR / MAR to Alerts + log](assets/pipeline-driver.svg)

`main.py` captures frames; `features/face_processor.py` extracts geometry; `features/risk_engine.py` applies configurable rules. `models/runtime_model.py` supplies optional temporal inference. Camera settings, thresholds and alert options live in `config.yaml`.

The heuristic engine and auxiliary temporal model are distinct inference paths. Eye and mouth geometry and head pose feed configurable rules; the temporal model consumes collected feature sequences. Visual and audio alerts are presented locally. The generated-data checkpoint is not evidence of real-driver accuracy.

### Technologies used

| Technology | Role in this project |
| --- | --- |
| Python / OpenCV | Camera capture and visual processing |
| MediaPipe | Facial landmark extraction |
| NumPy | Numerical feature operations |
| PyTorch | Optional BiGRU sequence inference |
| scikit-learn | Feature scaling support |
| SQLite | Local event persistence |
| Streamlit | Event dashboard |
| YAML | Camera and risk threshold configuration |

### Evaluation & privacy

The included BiGRU checkpoint uses generated feature sequences, not validated real-driver data. Participant-independent real-data evaluation, class-wise metrics and latency measurements are needed. Camera frames are processed locally. Lighting, glasses and camera orientation affect results; the system is not certified for driving decisions.

**Stack:** Python · OpenCV · MediaPipe · NumPy · PyTorch · Streamlit · SQLite

**[Source and webcam setup ↗](https://github.com/shashanknuthal/ai-driver-safety)** · Hosted webcam demo pending.

## SeqSense

![SeqSense interface illustration 1](assets/seqsense-preview-1.svg)

![SeqSense interface illustration 2](assets/seqsense-preview-2.svg)

*Source-based interface illustrations; not captured screenshots.*

[![Sensor window animation](assets/editorial-seq.svg)](https://github.com/shashanknuthal/seqsense)

**Deep learning / human activity recognition**

Compares convolutional and recurrent architectures for classifying smartphone inertial sensor windows.

**Dataset &amp; capabilities**

- UCI HAR: 30 volunteers, six activities, nine channels, 128 samples per window at 50 Hz.
- Original subject-independent split: 7,352 training windows and 2,947 test windows.
- Five architectures: 1-D CNN, RNN, LSTM, GRU and CNN-LSTM.
- Flask interface accepts a numeric 128 × 9 CSV window.

### Why this project exists

Wearable and smartphone sensors produce continuous motion signals that are difficult to interpret directly. SeqSense explores how sequence models convert fixed windows into activity labels.

**Target users:** Machine learning researchers, wearable application developers and activity-recognition practitioners.

**Example use case:** A researcher prepares a 128 × 9 inertial window, uploads it to the Flask interface after training a model, and receives an activity prediction. The training pipeline allows comparison of convolutional and recurrent models on held-out participants.

**Practical value:** A reproducible framework for comparing model trade-offs; transfer to new devices and populations requires evaluation.

### How it works

![128 × 9 CSV to Normalize to 5 classifiers to Activity label](assets/pipeline-seq.svg)

`prepare_data.py` prepares inertial channels and train-only normalization. `models.py` defines classifiers. `train.py` implements early stopping, learning-rate scheduling, gradient clipping and metric export. `app.py` provides local predictions.

The nine channels comprise body acceleration, body gyroscope and total acceleration on three axes each. The activity classes are walking, walking upstairs, walking downstairs, sitting, standing and laying. The training split is separated by participant and normalization is fitted only on training data. Checkpoints and metric files are generated locally.

### Technologies used

| Technology | Role in this project |
| --- | --- |
| Python / NumPy | Inertial window preparation |
| PyTorch | CNN, RNN, LSTM, GRU and CNN-LSTM |
| Flask | CSV upload and prediction interface |
| HTML | Browser interface template |
| UCI HAR | Research dataset with six activity labels |

### Model comparison & next steps

The repository records previously reported accuracy of 92.37% for CNN, 91.38% for CNN-LSTM, 90.46% for RNN, 90.13% for LSTM and 89.62% for GRU. These figures have not been independently reproduced. Evaluation includes macro-F1, confusion matrices, parameter count and CPU latency. Live phone streaming is not implemented.

[UCI HAR dataset and attribution](https://archive.ics.uci.edu/dataset/240/human%2Bactivity%2Brecognition%2Busing%2Bsmartphones)

**Stack:** Python · PyTorch · Flask · NumPy

**[Source and model setup ↗](https://github.com/shashanknuthal/seqsense)** · Hosted inference pending.

## CrowdWatch

![CrowdWatch interface illustration 1](assets/crowdwatch-preview-1.svg)

*Source-based interface illustrations; not captured screenshots.*

[![CrowdWatch interface reconstruction — simulation](assets/crowdwatch-interface-preview.svg)](https://shashanknuthal.github.io/Shashanknuthal/crowdwatch/)

*Interface reconstruction based on the original dashboard HTML; sample data and illustrative trend, not a captured screenshot. Click to open the browser simulation.*

[![Video detection animation](assets/editorial-crowd.svg)](https://github.com/shashanknuthal/crowdwatch)

**Video analytics / local-first monitoring**

Converts sampled video frames into interpretable person-count trends and an illustrative occupancy indicator.

**What it does**

- Provides a simulated monitoring dashboard with density zones and incident feed.
- Accepts MP4, MOV, AVI, MKV and WebM video uploads.
- Samples up to 90 frames using OpenCV's HOG person detector.
- Returns peak and average counts, trends and a heuristic score without cloud services.

### Why this project exists

Event operators need interpretable occupancy information, but manually reviewing video can be labor intensive. CrowdWatch explores local video sampling and a dashboard for summarizing estimated detections.

**Target users:** Venue operations teams and video analytics developers exploring monitoring interfaces.

**Example use case:** An operator explores the simulated venue dashboard or runs the local backend on a consented video clip. The system samples frames, estimates person counts and summarizes peak, average and trend values for human review.

**Practical value:** A local, inspectable baseline for occupancy analysis; not a calibrated emergency or safety decision system.

### How it works

![Video upload to Sample frames to HOG detector to Count trends](assets/pipeline-crowd.svg)

`app.py` serves the local HTTP interface; `crowdwatch/analysis.py` contains the detector boundary; JavaScript and CSS implement the dashboard. `GET /api/health` reports service status and `POST /api/analyze` processes video uploads. Temporary uploaded files are removed after processing.

The dashboard has two distinct paths: a deterministic browser simulation and actual uploaded-video processing. The latter samples up to 90 frames, returns peak and average detections, and removes the temporary upload after analysis. The heuristic score is not a calibrated safety probability.

### Technologies used

| Technology | Role in this project |
| --- | --- |
| Python | Local HTTP service and analysis logic |
| OpenCV | Video decoding and HOG person detection |
| JavaScript | Dashboard behavior and simulated scenario stream |
| HTML / CSS | Dashboard structure and presentation |
| JSON | Analysis response and service status |

### Evaluation & development direction

The simulated dashboard is separate from uploaded-video analysis. HOG may miss people or generate false detections; the score is not a calibrated probability. Future work includes licensed modern detectors, tracking, calibrated zones and real-video evaluation. It is not a certified safety system.

**Stack:** Python · OpenCV · JavaScript · HTML · CSS

**[Open interactive dashboard simulation ↗](https://shashanknuthal.github.io/Shashanknuthal/crowdwatch/) · [Source and local video analysis setup](https://github.com/shashanknuthal/crowdwatch)**

The browser dashboard uses simulated data; real video analysis requires the Python backend.

## Engineering evidence

- **AgencyFlow:** Existing isolated workflow and persistence tests; private source, hosted sandbox and full-stack validation pending.
- **Driver Safety:** Separate heuristic and auxiliary model paths; real-driver evaluation and hosted demo pending.
- **SeqSense:** [CSV input validation](https://github.com/shashanknuthal/seqsense/blob/main/app.py) now checks the optional channel header without discarding missing-data rows. Benchmark reproduction pending.
- **CrowdWatch:** [Frame sampling and resource cleanup](https://github.com/shashanknuthal/crowdwatch/blob/main/crowdwatch/analysis.py) improved; [unit tests](https://github.com/shashanknuthal/crowdwatch/blob/main/tests/test_analysis.py) added. Test execution and hosted video backend pending.

Source changes are committed; this is not a passing-test or deployment certification.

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

The illustrations are original code-generated SVG schematics, not application screenshots or live inference. The separate [interactive index source](docs/index.html) is configured for GitHub Pages; deployment verification pending. Development and documentation are AI-assisted.

</details>
