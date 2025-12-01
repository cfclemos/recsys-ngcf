# 📘 Neural Graph Collaborative Filtering (NGCF)


## 🏫 **Academic Project Context**

This material was developed as part of the course **SCC0284 – Recommender Systems** (2nd Semester/2025), offered by the **Institute of Mathematics and Computer Science (ICMC)** at the **University of São Paulo (USP)**, under the supervision of **Prof. Dr. Marcelo G. Manzato**.

This project was created within the scope of an **Extension Project**, focused on producing accessible didactic material for the broader community — including researchers, students, and technology professionals. The goal is to deliver high-quality, technically sound content on advanced topics in Recommender Systems, especially *algorithm implementation* and *scalability*, going beyond the standard course curriculum.

Detailed project descriptions can be found inside the `projeto` directory.

---

## 🎓 **Supporting Materials and External Evaluation**

To enhance learning and facilitate hands-on reproduction of this tutorial, we provide two complementary video lectures and a feedback channel (only in Portuguese):

### 🎥 **Video 1: Theoretical Foundations**

A visual explanation of how NGCF works and the intuition behind Graph Neural Networks in Recommender Systems.
▶️ *[Neural Graph Collaborative Filtering (NGCF) – Part 1 (Theory)](https://www.youtube.com/watch?v=6CXg-Mc3Kgo&list=PLcEF5dvxyCWc_2ymEzeYPabFhJYn9WCdR&index=1)*

### 💻 **Video 2: Practical Tutorial (Code Walkthrough)**

A step-by-step guide through the notebook, explaining class implementations and model training.
▶️ *[Neural Graph Collaborative Filtering (NGCF) – Part 2 (Practice)](https://www.youtube.com/watch?v=x5j7wG1bCN4&list=PLcEF5dvxyCWc_2ymEzeYPabFhJYn9WCdR&index=2)*

---

### 📝 **External Community Evaluation**

If you **are not affiliated with USP** (e.g., a student from another institution, a researcher, or an industry professional), your evaluation is essential for validating this extension project.
Please fill out the form below to share your feedback on the quality and usefulness of this didactic material:

👉 **[Project Evaluation Form](https://docs.google.com/forms/d/e/1FAIpQLSdX2u1OLRcy7wm1JixkeqyZUWe0TcUg2gmw3tyIGFDdB5wldw/viewform?usp=sharing&ouid=113581016036571253565)**

---

## 🧠 **Algorithm Overview: Neural Graph Collaborative Filtering (NGCF)**

**Neural Graph Collaborative Filtering (NGCF)** is a *state-of-the-art* recommendation model that leverages Graph Neural Networks (GNNs) to model user–item interactions. Unlike traditional Collaborative Filtering methods (e.g., Matrix Factorization), which rely solely on direct interactions, NGCF explicitly captures **high-order connectivity signals** from the user–item bipartite graph.

This allows the model to learn richer embeddings by propagating information across graph neighbors (items a user interacted with, users who interacted with an item, etc.).

This repository provides an educational Jupyter Notebook implementation of the original **Neural Graph Collaborative Filtering (NGCF)** paper presented at SIGIR 2019.
The goal is to offer a step-by-step guide that connects the paper’s theory directly to practical code.
This notebook is **not** optimized for production — its purpose is to teach how NGCF works internally.

### 📄 **Original Paper Reference**

> Wang, X., He, X., Wang, M., Feng, F., & Chua, T. S. (2019). *Neural Graph Collaborative Filtering*. In Proceedings of the 42nd ACM SIGIR International Conference on Research and Development in Information Retrieval (SIGIR ’19).

---

## 📊 **Notebook Contents (MovieLens 100k)**

This repository implements NGCF using the **MovieLens 100k** dataset and includes:

* 📦 **Preprocessing:** data loading and train/validation/test split using *Leave-One-Out (LOO)*
* 🕸️ **Graph Construction:** building the bipartite adjacency matrix and **Laplacian normalization** ($L+I$)
* 🧩 **Model Implementation:** PyTorch class implementing Equation (7) (embedding propagation) and Equation (9) (layer concatenation)
* ⚙️ **Training:** optimization using **BPR Loss (Bayesian Personalized Ranking)**
* 📈 **Evaluation & Visualization:** Top-K metrics and graph neighborhood visualizations
* 🏁 **Benchmarking:** performance comparison with classical baselines

---

## 🛠️ **Environment Setup and Execution**

To ensure reproducibility and avoid version conflicts (especially with scientific libraries), use the steps below with `venv` and the provided requirements file.

### 1️⃣ Clone the repository

```bash
git clone https://github.com/ethoshomo/SR-NGCF.git
cd SR-NGCF
```

### 2️⃣ Create the virtual environment

```bash
python3 -m venv .venv
```

### 3️⃣ Activate the environment

**Linux/macOS:**

```bash
source .venv/bin/activate
```

**Windows (PowerShell):**

```bash
.\.venv\Scripts\Activate.ps1
```

### 4️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 5️⃣ Run the notebook

Open the Jupyter Notebook located in the `codigo` directory.


## 👥 **Academic Project Members**

* Carlos Filipe de Castro Lemos
* Kaito Hayashi
  
---
