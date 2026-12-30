<div align="center">

# Aayush Patel

**M.S. in Artificial Intelligence @ Columbia University** · AI Infrastructure

I work on making LLM inference fast, and on understanding why it is slow.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/aayush-patel-57284a220)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:aayushpatel.121202@gmail.com)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://kaggle.com/aayushpatel1212)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/aayush121202)

**Looking for Summer 2027 internships in ML infrastructure and inference.**

</div>

---

## 🚀 Featured: [mini-vllm](https://github.com/Aayush121202/mini-vllm)

An LLM inference server written from scratch to understand how systems like vLLM work. PyTorch does the matrix multiplications; memory management, scheduling, batching and streaming are my own code.

```mermaid
flowchart LR
    A[OpenAI-compatible API] --> B[Scheduler<br/>continuous batching]
    B --> C[Model<br/>Qwen2.5]
    C --> D[Sampler]
    D -->|streamed tokens| A
    B <--> E[(Paged KV cache<br/>+ prefix cache)]
    C <--> E
```

| What | Result | Measured on |
|---|---|---|
| CUDA-graph decode: median time per token when serving | **28.1 → 5.9 ms** | NVIDIA L4, 2 requests/s |
| Continuous vs static batching: median time to first token | **491 → 25 ms** | Apple M5, 8 requests/s |
| Same comparison on a data-center GPU | **741 → 30 ms** | NVIDIA T4, 8 requests/s |

Benchmark commands and the caveats are in the [project README](https://github.com/Aayush121202/mini-vllm#results).

**Next:** a fused paged-attention kernel.

---

## 🧠 Applied AI portfolio

| Work | What I did | Where |
|---|---|---|
| **LLM fine-tuning** | Fine-tuned Qwen 2.5 with LoRA/PEFT and curated the dataset | AI Engineer Intern, Commotion |
| **Pricing system** | Built a layered XGBoost pricing system on 23,500+ records | Machine Learning Engineer, Solarpunk |
| **Reinforcement learning** | Deep RL research internship | DA-IICT |

---

## 🧰 Toolkit

**Languages:** Python · C++ · C

**ML systems:** PyTorch · CUDA · PyCUDA · PyOpenCL

**Applied AI:** LLM fine-tuning (LoRA, PEFT) · NLP · Reinforcement learning · XGBoost

**Serving and data:** FastAPI · Flask · PostgreSQL

---

## 💬 Ask me about

KV caching, continuous batching, GPU kernels, or why a decode step can spend most of its time waiting on Python.
