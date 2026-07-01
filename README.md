# 🔬 SysReview

<p align="center">
  <a href="https://huggingface.co/spaces/J-Aamir/Systematic-Review-Assistant">
    <img src="https://img.shields.io/badge/%F0%9F%A4%97%20Launch%20App-Hugging%20Face-yellow?style=for-the-badge&logo=huggingface" alt="Launch ReviewMind" height="40" />
  </a>
</p>

---

### 🚀 Application Overview
**SysReview** is an optimized, research-grade Retrieval-Augmented Generation (RAG) assistant designed to transform the manual systematic literature review workflow into an automated semantic pipeline. Instead of manually sorting through high-density reference materials, ReviewMind ingests academic papers, builds an efficient local vector store, and provides context-grounded insights directly from the literature source text.

### 🛠️ Core Architecture & Tech Stack
* **LLM Engine:** Groq Cloud Infrastructure hosting **Llama 3.3 (70B)** for reasoning and instruction alignment.
* **Embedding Model:** `all-miniLM-L6-v2` for generating high-dimensional dense vector representations of textual chunks.
* **Vector Store:** **FAISS** (Facebook AI Similarity Search) executing high-throughput, cosine-similarity retrieval across reference arrays.
* **User Interface:** **Streamlit** micro-framework providing an intuitive, responsive browser workspace.

---

### 📥 Getting Started
> 💡 **Deployment Note:** The full execution space, application server, and underlying dependency environment are hosted completely on Hugging Face Spaces. 

To interact with the live, operational application pipeline without configuring local Python environments, click the **Launch App** badge at the top of this page!
