<p align="center">
  <img src="assets/banner.png" width="1000" alt="Rohit Thakur. AI that knows what it doesn't know. AI/ML Engineering Lead, Seoul. Evidence legend: solid square means reproduced in a recorded run, hatched square means reported in the repository or my own logs and not re-run, dotted square means design only.">
</p>

<p align="center">
  <b>AI/ML Engineering Lead</b>, Seoul, South Korea<br>
  Agentic LLM systems, uncertainty and evaluation, real-time edge vision<br>
  <a href="https://trohit920.github.io">Portfolio</a>, <a href="https://www.linkedin.com/in/rohit-ai/">LinkedIn</a>, <a href="mailto:trohit920@gmail.com">trohit920@gmail.com</a>, 9+ years in production AI
</p>

<p align="center">
  <a href="https://trohit920.github.io/#reel"><img src="assets/highlight-loop.gif" width="800" alt="A 28-second loop of eight projects running: agentic RAG refusing a prompt injection, an LLM uncertainty chart, POI rankings with explanations, the StreamRec API, Kursi Kushti gameplay, DawaSaathi's generic-medicine match, CabinSense driver monitoring and the pantograph design diagram."></a><br>
  <sub>Eight projects re-run from scratch and recorded. <a href="https://trohit920.github.io/#reel">Watch the full 5-minute reel</a>.</sub>
</p>

**How to read the numbers.** Each figure below is tagged in words: **(recorded run)** means I reproduced it on camera in the highlight reel above, **(repo-reported)** means it comes from the project's README or my own training logs and was not re-run for the reel, **(design only)** means it is a design note with nothing implemented. The website uses the same three markers as squares: [trohit920.github.io](https://trohit920.github.io).

---

### What I do

I build AI systems that survive production, and I spend most of my time on the
part people skip: **knowing when the model should be trusted.**

That means agentic LLM applications with measured evaluation rather than vibes,
real-time computer vision tuned to run on edge silicon, and the manufacturing
analytics that connect a sensor reading to a business decision.

I've led AI delivery as an engineering manager (SAFe, edge computer-vision
products), and today I ship with AI-augmented teams: I set the direction, the
quality gates and the evaluation; engineers and coding agents build.

Currently at **eMoldino**, building a manufacturing intelligence platform on
AWS Bedrock, LangGraph and Snowflake.

---

### Selected work

| Project | What it does |
|---|---|
| **[llm-uncertainty-quantification](https://github.com/trohit920/llm-uncertainty-quantification)** | Token- and sentence-level uncertainty for local LLMs. Semantic entropy via NLI clustering, calibration, risk-coverage, bootstrap CIs. Found a free single forward pass beating 10-sample semantic entropy, and traced exactly why. Reduced re-run: semantic entropy AUROC 0.90 on 30 test questions (recorded run). |
| **[CabinSense](https://github.com/trohit920/cabinsense)** | Real-time in-cabin driver and occupant monitoring. ONNX face detection, 98-point landmarks, head-pose geometry and a multi-task classifier, INT8-quantized for SoC deployment. |
| **[Agentic RAG with Guardrails](https://github.com/trohit920/agentic-rag-guardrails)** | Fully local agentic RAG with hybrid retrieval, NLI groundedness checks, prompt-injection defense and a judge-free evaluation harness. |
| **[StreamRec](https://github.com/trohit920/streamrec)** | Two-stage recommender and hybrid search on MovieLens-1M: two-tower and SASRec retrieval, LambdaMART ranking, LinUCB re-ranking, cold start, dense+BM25 search, FastAPI serving. Showed exactly which stage the wins come from, and what the ranker costs in latency. |
| **POI Intelligence & Ranking** (private repository) | Personalized, context-aware ranking of places to visit: candidate generation with a long-tail quota, a LightGBM LambdaMART ranker, budget, mobility and opening-hours constraints, and a plain-language reason for every pick. Fully local on CPU; evaluated against popularity and dot-product baselines with paired-bootstrap CIs on its own synthetic data. |
| **[DawaSaathi](https://github.com/trohit920/dawasaathi)** | A PWA that turns a photo of a medicine strip into the exact Jan Aushadhi generic, with the per-unit price saving and a slip for the pharmacist, built on the official public product list. When no safe match exists it says so rather than guessing. |
| **[Kursi Kushti](https://kursikushti.pages.dev)** | A live, free 3D satirical fighting game in the browser that I led end to end as an AI-augmented build. Commissioned caricatures were turned into 12 3D fighters with an image-to-3D model (SF3D) on a 6 GB GPU, auto-skinned onto a deterministic 60 Hz game core (~3,850 tests, recorded run), with bilingual trailers generated from gameplay and CI deploys to Cloudflare Pages. |
| **[fire-detection-yolov5](https://github.com/trohit920/fire-detection-yolov5)** | YOLOv5x fire detector with full training logs and a 5-fold evaluation script: mAP@0.5 0.977 +/- 0.011 across folds (repo-reported), with an honest note on how the folds overlap with checkpoint selection. |
| **[hand-raise-detection-mediapipe](https://github.com/trohit920/hand-raise-detection-mediapipe)** | Training-free hand-raise detection: BlazePose landmarks, a transparent hand-above-mouth rule, person-box matching and a one-to-one matching evaluator, with unit tests. |
| **[pantograph-catenary-contact-detection](https://github.com/trohit920/pantograph-catenary-contact-detection)** | (design only) Design note for finding the pantograph-catenary contact point on a train-roof camera: coarse-to-fine YOLO, Hough-line wire geometry and KCF tracking on Jetson Xavier NX. |
| **[cv-dataset-utils](https://github.com/trohit920/cv-dataset-utils)** | Small, tested, dependency-free tools for preparing YOLO datasets: VOC conversion, seeded splits, label hygiene, event frame ranges. |

---

### Computer vision and edge work (2021 to 2024, private repositories)

Delivered for clients and products; code is private, numbers come from my own training logs.

| Area | What I built | Result |
|---|---|---|
| Construction-site safety | YOLOv5x PPE detector (belt, hook, shoes, hard hat, worn / not worn) plus a person-then-helmet two-stage pipeline on live RTSP cameras | mAP@0.5 0.993, mAP@0.5:0.95 0.887 on 8 classes, validation split (repo-reported) |
| CCTV safety service | YOLOv5 + DeepSORT tracking, RetinaFace/FaceNet face ID, PTZ camera steering, REST API and database | end-to-end service |
| Robot vision for pick-and-place | Camera calibration, rotated part pose estimation, pixel-to-robot mapping, robot and feeder TCP control, web UI on an ARM vision box | deployed product |
| Edge people counting | YOLOv8n INT8 on a Rockchip RK3566 NPU, OC-SORT tracking, line-crossing counts, web dashboard | real-time on a low-cost board |
| Face / fire / hand-raise detection | YOLOv8 faces, YOLOv5 fire, MediaPipe hand-raise, evaluated against acceptance targets | face 96.6%, fire 97.7 (5-fold mAP@0.5), hand raise 91.0 (repo-reported) |
| PCB defect detection | darknet YOLOv3 / YOLOv4 at 416 and 608 px, 6 defect classes | mAP@0.5 up to 90%, YOLOv4-608 (repo-reported) |
| Industrial sensor analytics | 18-channel compressor fault classification (Conv1D/Conv2D/LSTM) with a Flask API | 95.7% validation accuracy, random-chunk split, see repo caveat (repo-reported) |
| Korean speech recognition | DeepSpeech2, Transformer and Transducer models on 1,000 h of Korean speech | CER 0.25, DeepSpeech2 (repo-reported) |

---

### Numbers I am proud of

All repo-reported: employer work, private, not re-run.

| Number | What it measures |
|---|---|
| 33% (repo-reported) | lower test MAE on scrap-rate prediction, 16.3% to 10.9% |
| 95.5% (repo-reported) | fault-detection accuracy, railway pantograph monitoring |
| 99.5% (repo-reported) | mAP@50, sorting-robot vision pipeline |
| 20% (repo-reported) | manufacturing efficiency gain |
| 12.3% (repo-reported) | energy saved via anomaly detection and control |
| 210+ (repo-reported) | automated LLM evaluation tests in production |

---

### Stack

**LLM & GenAI**
`LangGraph` `LangChain` `Agentic RAG` `MCP` `AWS Bedrock` `DeepEval` `LLM-as-Judge` `Guardrails` `Hybrid retrieval` `FAISS` `Chroma`

**Vision & Edge**
`PyTorch` `TensorFlow` `OpenCV` `YOLOv5/v8` `U-Net` `ONNX Runtime` `INT8` `TensorRT` `MediaPipe`

**Data & Platform**
`Snowflake` `Snowpark` `Spark` `Kafka` `FastAPI` `Docker` `Kubernetes` `MLflow` `Langfuse` `Databricks`

---

### Background

**M.S. Electrical Engineering and Computer Science** — Gwangju Institute of Science and Technology (GIST), 2017, AI and machine learning

Published at **ICMLA** and **KICS**. Innovation Award at OpenSysNet, Employee of the Year at Pittasoft. IEEE member.

English (fluent), Korean (professional working), Hindi (native)

---

<p align="center">
  <i>Open to AI engineering lead and manager roles, and senior technical roles — agentic systems, evaluation and reliability, or real-time vision.</i><br>
  <a href="https://trohit920.github.io">trohit920.github.io</a>
</p>
