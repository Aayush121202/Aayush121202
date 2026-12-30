<div align="center">

# Aayush Patel

**M.S. in Artificial Intelligence @ Columbia University** · AI Infrastructure

I work on making LLM inference fast, and on understanding why it is slow.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/aayush-patel-57284a220)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:aayushpatel.121202@gmail.com)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://kaggle.com/aayushpatel1212)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=black)](https://leetcode.com/aayush121202)

**Looking for Summer 2027 internships in ML infrastructure, inference and applied ML.**

</div>

---

## 👋 About me

- 🎓 M.S. in AI at Columbia, expected December 2027
- 🏛️ B.Tech (Honors) in ICT, minor in Computational Science, DA-IICT
- ⚙️ I like both ends of ML: the systems that serve models, and the models themselves
- 📍 From Ahmedabad, now in New York City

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

### 🔍 Things that surprised me while building it

<details>
<summary><b>The GPU was mostly waiting on Python</b></summary>
<br/>

At batch size 1, the GPU sat idle for 22.66 of 28.67 ms per decode step while Python launched 1,245 kernels. CUDA graphs replay the whole forward pass with a single launch.
</details>

<details>
<summary><b>I was copying the KV cache 7 times over</b></summary>
<br/>

The model has 2 KV heads and 14 query heads, and I expanded one to match the other before attention. Letting PyTorch group the heads more than halved the step at batch 32 with 2,048 tokens of context.
</details>

<details>
<summary><b>My first 6.6x speedup was wrong</b></summary>
<br/>

The "static batching" baseline never actually batched. With a fair baseline, the offline throughput gain on the same machine is 1.19x.
</details>

<details>
<summary><b>Batching can change a model's output in bf16</b></summary>
<br/>

Batching shifted the logits enough to turn a small lead into an exact tie, so greedy decoding picked a different token. The same test passes in fp16 and fp32.
</details>

---

## 🧠 Applied AI portfolio

| Work | What I did | Where |
|---|---|---|
| **LLM fine-tuning** | Fine-tuned Qwen 2.5 with LoRA/PEFT and curated the dataset | AI Engineer Intern, Commotion |
| **Pricing system** | Built a layered XGBoost pricing system on 23,500+ records | Machine Learning Engineer, Solarpunk |
| **Reinforcement learning** | Deep RL research internship, and course assistant for an RL course | DA-IICT |

---

## 🧰 Toolkit

<img src="https://skillicons.dev/icons?i=python,cpp,c,pytorch,fastapi,flask,postgres" alt="Python, C++, C, PyTorch, FastAPI, Flask, PostgreSQL" />

**ML systems:** CUDA · PyCUDA · PyOpenCL · KV caching · continuous batching

**Applied AI:** LLM fine-tuning (LoRA, PEFT) · NLP · Reinforcement learning · XGBoost

---

## 💬 Ask me about

KV caching, continuous batching, GPU kernels, or why a decode step can spend most of its time waiting on Python.
