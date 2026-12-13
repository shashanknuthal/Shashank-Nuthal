# SHASHANK NUTHAL

```text
 S / N    APPLIED INTELLIGENCE
          Perception · Temporal learning · Decision support
```

> Turning real-world signals into software that can be inspected, evaluated and improved.

[Computer vision](#01--perception) · [Sequence modeling](#02--temporal-learning) · [Video analytics](#03--situational-awareness) · [Engineering approach](#engineering-approach)

---

## Engineering atlas

Three applications, connected by a common question: how can software extract useful information from noisy physical-world signals?

### 01 / Perception

**[AI Driver Safety](https://github.com/shashanknuthal/ai-driver-safety)**

```text
Camera → Facial landmarks → Temporal features → Risk cues → Local alerts
```

Webcam-based attention monitoring with configurable heuristics, optional recurrent inference and local event logging.

**Stack:** Python / OpenCV / MediaPipe / PyTorch / SQLite / Streamlit

**Validation frontier:** The included temporal checkpoint uses generated data. Independent real-world evaluation is required; this is not a certified driving safety system.

### 02 / Temporal learning

**[SeqSense](https://github.com/shashanknuthal/seqsense)**

```text
Inertial signals → Sensor windows → Neural models → Activity classification
```

A comparative learning pipeline for smartphone sensor data, with five neural architectures and a Flask interface for uploaded CSV windows.

**Stack:** Python / PyTorch / NumPy / scikit-learn / Flask

**Validation frontier:** Previously reported benchmark results require independent reproduction. Live phone inference is not implemented.

### 03 / Situational awareness

**[CrowdWatch](https://github.com/shashanknuthal/crowdwatch)**

```text
Video → Frame sampling → Person detection → Occupancy trends → Dashboard
```

Local-first video analytics combining classical person detection with an interactive monitoring interface.

**Stack:** Python / OpenCV / JavaScript / HTML / CSS

**Validation frontier:** Detector accuracy and operational thresholds require evaluation. Outputs are not suitable as the sole basis for safety decisions.

---

## Engineering approach

| Layer | Focus |
| :--- | :--- |
| SIGNAL | Understand input quality, provenance and privacy |
| MODEL | Compare baselines before increasing complexity |
| SYSTEM | Connect inference to usable interfaces and local services |
| EVIDENCE | Make evaluation reproducible and limitations explicit |

## Development direction

- Reproducible benchmarks and regression testing
- Reliable inference pipelines and usable product interfaces
- Evidence-driven exploration of industrial and environmental ML

## Workbench

`Python` · `PyTorch` · `OpenCV` · `MediaPipe` · `Flask` · `Streamlit` · `JavaScript` · `Git`

---

**[Explore the source repositories ↗](https://github.com/shashanknuthal?tab=repositories)**

Development and documentation include AI-assisted contributions. Project-specific evaluation status is documented in each repository.
