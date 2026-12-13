<div align="center">

![Shashank Nuthal — Signal Lab](assets/terminal.svg)

**Building intelligent systems from real-world signals.**

[Systems](#selected-systems) · [Workbench](#workbench) · [Activity](#github-activity)

</div>

## Workbench

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-333333?style=flat-square&logo=flask&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-B59B00?style=flat-square&logo=javascript&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Selected systems

| System | What it does |
| :--- | :--- |
| [**AI Driver Safety**](https://github.com/shashanknuthal/ai-driver-safety) | Facial landmarks, attention cues and temporal inference |
| [**SeqSense**](https://github.com/shashanknuthal/seqsense) | Five neural architectures for human activity recognition |
| [**CrowdWatch**](https://github.com/shashanknuthal/crowdwatch) | Local video analytics and occupancy monitoring |

### 01 / Perception

[![AI Driver Safety — open repository](assets/driver.svg)](https://github.com/shashanknuthal/ai-driver-safety)

<details>
<summary>Technical details · expand</summary>


```text
Camera → Facial landmarks → Temporal features → Risk cues → Local alerts
```

Webcam-based attention monitoring with configurable heuristics, optional recurrent inference and local event logging.

**Stack:** Python / OpenCV / MediaPipe / PyTorch / SQLite / Streamlit

**Validation frontier:** The included temporal checkpoint uses generated data. Independent real-world evaluation is required; this is not a certified driving safety system.

</details>

### 02 / Temporal learning

[![SeqSense — open repository](assets/seqsense.svg)](https://github.com/shashanknuthal/seqsense)

<details>
<summary>Technical details · expand</summary>


```text
Inertial signals → Sensor windows → Neural models → Activity classification
```

A comparative learning pipeline for smartphone sensor data, with five neural architectures and a Flask interface for uploaded CSV windows.

**Stack:** Python / PyTorch / NumPy / scikit-learn / Flask

**Validation frontier:** Previously reported benchmark results require independent reproduction. Live phone inference is not implemented.

</details>

### 03 / Situational awareness

[![CrowdWatch — open repository](assets/crowdwatch.svg)](https://github.com/shashanknuthal/crowdwatch)

<details>
<summary>Technical details · expand</summary>


```text
Video → Frame sampling → Person detection → Occupancy trends → Dashboard
```

Local-first video analytics combining classical person detection with an interactive monitoring interface.

**Stack:** Python / OpenCV / JavaScript / HTML / CSS

**Validation frontier:** Detector accuracy and operational thresholds require evaluation. Outputs are not suitable as the sole basis for safety decisions.

</details>

---



## GitHub activity

<div align="center">

[![GitHub contribution streak](https://streak-stats.demolab.com?user=shashanknuthal&theme=transparent&hide_border=true)](https://github.com/shashanknuthal)

[![GitHub activity graph](https://github-readme-activity-graph.vercel.app/graph?username=shashanknuthal&theme=github-compact&hide_border=true)](https://github.com/shashanknuthal)

</div>

[View native GitHub contribution history](https://github.com/shashanknuthal#year-link-2026)

## Engineering philosophy

**Signal → Model → System → Evidence.** Start with a meaningful problem, compare baselines, build usable interfaces and evaluate the results honestly.

<details>
<summary>Current development direction</summary>

- Reproducible benchmarks and regression testing
- Reliable inference pipelines and product interfaces
- Evidence-driven exploration of industrial and environmental ML

</details>

---

<div align="center">

[Explore all repositories ↗](https://github.com/shashanknuthal?tab=repositories)

<sub>AI-assisted development and documentation. Evaluation status is documented in each project. Activity graphics use public GitHub data through third-party services.</sub>

</div>
