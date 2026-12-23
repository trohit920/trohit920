# Rohit Thakur

**AI/ML Engineer**, Seoul, South Korea

I build AI that knows what it doesn't know: production AI across computer vision, generative AI and manufacturing analytics, with agentic LLM systems that have guardrails and measured evaluation, and real-time vision tuned for edge hardware.

[Portfolio](https://trohit920.github.io) | [LinkedIn](https://www.linkedin.com/in/rohit-ai/) | [Resume (PDF)](https://trohit920.github.io/Rohit_Thakur_Resume.pdf) | [Email](mailto:trohit920@gmail.com)

<p align="center">
  <a href="https://trohit920.github.io/#reel"><img src="assets/highlight-loop.gif" width="800" alt="A 28-second loop of eight projects running: agentic RAG refusing a prompt injection, an LLM uncertainty chart, POI rankings with explanations, the StreamRec API, Kursi Kushti gameplay, DawaSaathi's generic-medicine match, CabinSense driver monitoring and the pantograph design diagram."></a><br>
  <sub>Eight projects re-run from scratch and recorded. <a href="https://trohit920.github.io/#reel">Watch the full reel</a>.</sub>
</p>

Numbers are tagged in words: **(recorded run)** reproduced on camera in the reel above, **(repo-reported)** from the project's README or my own logs and not re-run, **(design only)** nothing implemented.

## Featured projects

| Project | Problem and method | Result or constraint |
|---|---|---|
| [llm-uncertainty-quantification](https://github.com/trohit920/llm-uncertainty-quantification) | When should a local LLM's answer not be trusted? Token and sentence-level uncertainty, semantic entropy via NLI clustering, calibration, risk-coverage. | A free single forward pass matched 10-sample semantic entropy: AUROC 0.945 vs 0.900 on NQ-Open (repo-reported); reduced re-run 0.90 AUROC, test n=30 (recorded run). |
| [agentic-rag-guardrails](https://github.com/trohit920/agentic-rag-guardrails) | Fully local agentic RAG where refusing is a first-class outcome: hybrid retrieval, NLI groundedness, prompt-injection defense, access control at retrieval. | 15/16 correct answer-or-refuse decisions, 0 retrieval leaks, synthetic 16-question set (repo-reported); 48 tests pass (recorded run). |
| [cabinsense](https://github.com/trohit920/cabinsense) | Real-time driver and occupant monitoring from one camera: ONNX face detection, 98-point landmarks, head pose, multi-task classifier, for SoC deployment. | Dynamic INT8 was 3.6x smaller and 6 to 11x slower on CPU (repo-reported); 1.9 to 40.3 ms per call in the re-run (recorded run). |
| [streamrec](https://github.com/trohit920/streamrec) | Two-stage recommender and hybrid search on MovieLens-1M, built to show which stage the wins come from. | Ranker adds 12% NDCG@10 for 67x the median latency (repo-reported); two-tower NDCG@10 0.041 vs popularity 0.018 (recorded run). |

More: [DawaSaathi](https://github.com/trohit920/dawasaathi), [fire-detection-yolov5](https://github.com/trohit920/fire-detection-yolov5), [hand-raise-detection-mediapipe](https://github.com/trohit920/hand-raise-detection-mediapipe), [pantograph-catenary-contact-detection](https://github.com/trohit920/pantograph-catenary-contact-detection) (design only), [cv-dataset-utils](https://github.com/trohit920/cv-dataset-utils). [Kursi Kushti](https://github.com/trohit920/kursi-kushti) (live at [kursikushti.pages.dev](https://kursikushti.pages.dev), about 3,850 tests). POI Intelligence & Ranking is a private repository.

## Recent writing

- `2026-11-20` [From dashcam ADAS to LLM evaluation: one question for nine years](https://trohit920.github.io/blog/one-question-nine-years/)
- `2026-11-20` [Running AI delivery under SAFe: what I'd keep and what I'd drop](https://trohit920.github.io/blog/ai-delivery-under-safe/)
- `2026-11-20` [Where do recommender wins actually come from?](https://trohit920.github.io/blog/recommender-wins-retrieval/)
- `2026-11-20` [Leading an AI-augmented build](https://trohit920.github.io/blog/leading-ai-augmented-build/)

## Core stack

- **CV and edge:** OpenCV, YOLOv5/v8, U-Net, MediaPipe, PyTorch, TensorFlow, ONNX Runtime, INT8 quantization, TensorRT
- **LLMs and evaluation:** Agentic RAG, LangGraph, LangChain, MCP, hybrid retrieval, DeepEval, uncertainty and calibration, guardrails, AWS Bedrock
- **Systems and data:** Python, C++, SQL, FastAPI, Snowflake, Spark, Kafka, Docker, Kubernetes, MLflow

## Contact

[trohit920@gmail.com](mailto:trohit920@gmail.com) | [LinkedIn](https://www.linkedin.com/in/rohit-ai/) | [Portfolio](https://trohit920.github.io) | [Resume (PDF)](https://trohit920.github.io/Rohit_Thakur_Resume.pdf)
