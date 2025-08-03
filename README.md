# 🔐 Smart Contract Vulnerability Detection using Graph Transformers

This project builds a deep vulnerability classifier using multi-relational graph data extracted from Solidity smart contracts. The system leverages enriched function-level graphs, advanced GNN architectures, and pre-trained code embeddings to detect vulnerabilities in Ethereum smart contracts with high accuracy.

---

## 📌 Overview

We combine static analysis (Surya-based) with GraphCodeBERT embeddings and transformer-based GNN models (GATv2) to create a supervised learning pipeline that learns from callgraphs, inheritance graphs, and control flow graphs.

---

## 🔧 Preprocessing & Feature Extraction

We parse Solidity files into three core representations:

- **Call Graphs** (inter-function communication)
- **Inheritance Graphs** (parent-child class hierarchy)
- **Control Flow Graphs (CFG)** for individual function logic

Each node represents a function and carries:

- **Node Features**: Pre-trained GraphCodeBERT embeddings (768-dim)
- **Edge Features**: Type-specific edge indicators (7-dim)

### 🧠 Embedding Compression

Raw GraphCodeBERT output is 768-dimensional. We apply dimensionality reduction to fit GNN input requirements using:

- ✅ **PCA** (Principal Component Analysis)  
- ✅ (Pluggable) **Autoencoders** (non-linear projection)

This reduced form (e.g., 128-dim) is saved in files like `reduced_embeddings_pca_batch_*.pt`.

---

## 🧠 Model Architecture: Deep GATv2

We use a deep Graph Attention Network (GATv2) variant with the following enhancements:

- **Input stem layer** (linear + ReLU + dropout) for initial projection
- **6 GATv2Conv layers** with:
  - Multi-head attention (16 heads)
  - Residual connections
  - GraphNorm after each layer
  - ELU activations and dropout
- **Global mean pooling** to obtain graph-level embeddings
- **Feed-forward head** (2-layer MLP)

All layers are trained end-to-end.

---

## 🛠 Optimization Techniques

To improve training stability and performance:

- **Class weights** from data distribution (for imbalance)
- **Label smoothing** loss (0.1)
- **AdamW optimizer** with `ReduceLROnPlateau` scheduler
- **Reproducibility**: full seeding across NumPy, Python, and Torch
- **Model selection**: best model checkpoint is selected based on validation accuracy

---

## 📊 Model Comparison & Selection

We experimented with:

- ✅ **GATv2** (best performance ~83%)
- ❌ MPNN variants (underperformed)
- ❌ Custom EGAT (complex, but plateaued at ~58–61%)

GATv2 combined with normalized input, residual layers, and deep stacking provided the best tradeoff between accuracy and training stability.

---

## 🧪 Current Results

Best accuracy achieved: **83.5%**  
Ongoing improvements: dual-GNN setups and alternate aggregation schemes.

---

## 📂 Code Availability

The full training and preprocessing code will be released soon.

---  
