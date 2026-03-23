# 🤖 Qwen2.5-1.5B-Instruct API

A high-performance, containerized inference API for the **Qwen2.5-1.5B-Instruct** model. [cite_start]This project provides a production-ready wrapper using **FastAPI** and **Transformers**, optimized for GPU acceleration with NVIDIA CUDA[cite: 1, 2].

[](https://www.google.com/search?q=%5Bhttps://hub.docker.com/r/predxpramad/qwen-api%5D\(https://hub.docker.com/r/predxpramad/qwen-api\))
[](https://www.python.org/)
[](https://fastapi.tiangolo.com/)

## 🚀 Overview

This repository contains the source code and configuration to deploy a lightweight yet powerful LLM endpoint. [cite_start]By leveraging the **Qwen2.5-1.5B** model, this API offers a balance between low latency and high reasoning capabilities, suitable for local development or edge deployment[cite: 1].

### ✨ Features

  * [cite_start]**FastAPI Backend:** High-performance asynchronous request handling[cite: 1].
  * [cite_start]**GPU Optimized:** Uses `torch.float16` and `device_map="auto"` to maximize hardware efficiency[cite: 1].
  * [cite_start]**Dockerized:** Pre-configured with NVIDIA CUDA 12.2 runtime for seamless deployment[cite: 2].
  * [cite_start]**Simple Schema:** Pydantic-based JSON request/response structure[cite: 1].
  * **Modern Workflows:** Ready for use with modern package managers like `uv`.

-----

## 🛠 Tech Stack

  * [cite_start]**Model:** [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) [cite: 1]
  * [cite_start]**Backend:** FastAPI & Uvicorn [cite: 1, 2]
  * [cite_start]**Deep Learning:** PyTorch, Hugging Face Transformers, Accelerate [cite: 1]
  * [cite_start]**Containerization:** Docker (NVIDIA CUDA Runtime) [cite: 2]

-----

## 📦 Getting Started

### Method 1: Running with Docker (Recommended)

You can pull and run the pre-built image directly from Docker Hub:

```bash
# Pull the image
docker pull predxpramad/qwen-api:latest

# Run with GPU support
docker run --gpus all -p 8000:8000 predxpramad/qwen-api
```

### Method 2: Local Setup

1.  **Clone the Repository:**

    ```bash
    git clone https://github.com/predXpramad/Qwen-API.git
    cd Qwen-API
    ```

2.  **Install Dependencies:**

    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the Server:**

    ```bash
    uvicorn app:app --host 0.0.0.0 --port 8000
    ```

-----

## 📡 API Usage

### Endpoint: `POST /chat`

**Request Body:**

```json
{
  "prompt": "What is the capital of France?"
}
```

**Response:**

```json
{
  "response": "The capital of France is Paris."
}
```

-----

## 🎯 Use Cases

  * **Local Chatbot Backend:** Power your own custom UI or mobile app.
  * **RAG Pipeline:** Use as the inference component for Retrieval-Augmented Generation.
  * **Automated Content:** Generate summaries, code snippets, or drafts via simple API calls.

-----

## 🤝 Contributing

Contributions are welcome\!

1.  **Fork** the Project.
2.  **Create** your Feature Branch (`git checkout -b feature/AmazingFeature`).
3.  **Commit** your Changes (`git commit -m 'Add some AmazingFeature'`).
4.  **Push** to the Branch (`git push origin feature/AmazingFeature`).
5.  **Open** a Pull Request.

-----

## 🔗 Project Links

  * **Docker Hub:** [predxpramad/qwen-api](https://hub.docker.com/r/predxpramad/qwen-api)
  * **GitHub:** [predXpramad/Qwen-API](https://github.com/predXpramad/Qwen-API)

-----