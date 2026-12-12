# Duncan Scholle

**AI Engineering · Applied AI · AI Systems & Infrastructure**

I build end-to-end AI systems, from data preparation and model training to inference and deployment. As a Junior AI Solutions Consultant, I design and implement solutions for international clients and advise teams on technical feasibility, performance and operating costs.

[Portfolio and CV](https://realr4an.github.io/me/) · [GitHub](https://github.com/realr4an) · [LinkedIn](https://www.linkedin.com/in/duncan-scholle-21549731a/)

## What I do

I train specialist neural networks, fine-tune existing models and combine foundation models, compact networks and classical algorithms. I own the engineering around the models, including input processing, interfaces, system integration and inference benchmarks. I also evaluate new models, frameworks, hardware and infrastructure independently and share the results with the teams I work with.

## Core expertise

| Area | Work |
| --- | --- |
| AI and model engineering | Training and transfer learning with PyTorch and TensorFlow/Keras, data augmentation, hyperparameter tuning, calibration and evaluation on held-out data |
| Computer vision and image processing | Classification, detection, OCR and video analysis with OpenCV and neural models, plus real-time processing, segmentation and pose estimation in prototypes |
| Generative and multimodal AI | Local model serving, LLM and VLM integration, structured document extraction, and RAG with embeddings and vector retrieval |
| AI systems and infrastructure | Hybrid pipelines, software architecture, system integration, ONNX and GPU inference, plus Docker Compose and Linux for cloud and on-premises environments |
| Performance and deployment | Cross-platform inference benchmarks, deployment proofs of concept with Kubernetes and Helm, and evaluations of NVIDIA DGX Spark (ARM64), TensorRT, quantisation and edge computing |

## How I build AI systems

I start with the operating requirements and the data available at inference time. Where relevant, I compare a classical baseline, a compact model and a foundation model before choosing what to train, fine-tune or combine. I then evaluate the whole pipeline on representative data and benchmark it on the target hardware. Accuracy, latency, throughput, resource use and operating costs guide the design.

## Selected projects and research

- **GIDE · Bachelor’s thesis** — Trained a compact PyTorch classifier, tested robustness to web transformations, calibrated confidence scores and integrated local ONNX inference into a Manifest V3 extension.
- **[AI Image Detector](https://github.com/realr4an/AI-Image-Detector)** — Compared MobileNetV2 and ResNet50 with a two-stage YOLO/ResNet50 pipeline. Implemented held-out evaluation and Grad-CAM in Streamlit.
- **[Ollama Redis RAG Stack](https://github.com/realr4an/ollama-redis-rag-stack)** — Built a self-hosted document pipeline with FastAPI, namespace-scoped Redis vector retrieval, source passages and latency metrics. Includes Docker Compose and Helm deployment files.
- **[Deepfake Detection](https://github.com/realr4an/Deepfake-Detection)** — Built reproducible dataset preparation with deterministic sampling, provenance metadata and SHA-256 hashes. DVC tracks data and model artefacts.
- **[League of Legends Minimap Tracker](https://github.com/realr4an/LeagueOfLegendsMinimapTracker)** — Built a live screen-analysis prototype with OpenCV, Hough circles and SSIM. Five public CSV exports contain 18,380 position records.
- **[ENBIS 2025 conference contribution](https://conferences.enbis.org/event/63/contributions/948/)** — Co-authored work on GAMLSS metamodels and uncertainty bands for order-picking simulations.

## Technology stack

- **Models and imaging** — Python, PyTorch, TensorFlow/Keras, OpenCV, YOLO, ONNX Runtime
- **Services and deployment** — FastAPI, REST, Redis, SQL, Docker Compose, Linux, Kubernetes, Helm
- **Software development** — Java, C#, JavaScript/TypeScript, Git and automated testing

## Current interests

Hardware-aware deployment for compact models, evaluating open-weight vision-language models and building reliable multimodal workflows.
