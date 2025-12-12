### Mathematical Specification for a Context-Aware Retrieval Scoring Method  
**License:** Apache 2.0  

Research paper coming soon.

---

## 📌 Overview

Carmichael-Scott Encoding (CSE) is a **context-aware retrieval scoring method**
designed to enhance the ranking of text segments (chunks) in
Retrieval-Augmented Generation (RAG) systems.

CSE builds on the insight that **isolated chunk similarity is insufficient** when
the meaning of a query depends on surrounding semantic context.  
Therefore, CSE introduces a mathematically structured method to:

- Evaluate a chunk’s direct relevance  
- Incorporate its local semantic neighborhood  
- Apply a distance-weighted penalty  
- Produce a final unified relevance score  

This README provides the **mathematical formulation only**, without reference
implementations or platform-specific details.

---

## ✨ Intuition Behind CSE

Given a query **Q**, a chunk **Ci**, and Ci’s neighbors:

- A chunk that is *somewhat* relevant but surrounded by *highly* relevant neighbors  
  should be considered more important.

- A chunk with high isolated similarity but *poor contextual density*  
  should be down-weighted.

CSE encodes this intuition into a **probabilistic, weighted scoring equation**.

---

## 🧠 Notation

Let:

- `Q` = query embedding vector  
- `Ci` = embedding of chunk *i*  
- `Ni` = set of neighbor chunks for *i* (e.g., Ci−1, Ci+1)  
- `cos(a, b)` = cosine similarity between vectors  
- `d(i, j)` = structural distance between chunks i and j  
- `w1, w2, w3` = tunable weights  

CSE produces a scalar score `CSE(Ci)`.

---

## 🔢 Step 1 — Base Similarity

Compute direct similarity between the query and chunk:

\[
S_{\text{base}}(C_i) = \cos(Q, C_i)
\]

---

## 🔢 Step 2 — Neighborhood Similarity

Compute average similarity between the query and neighbor chunks:

\[
S_{\text{neigh}}(C_i) = \frac{1}{|N_i|} 
\sum_{C_j \in N_i} \cos(Q, C_j)
\]

If a chunk has no neighbors,  
\[
S_{\text{neigh}} = 0.
\]

---

## 🔢 Step 3 — Distance Penalty

Some systems encode document structure linearly, so a chunk far from the
semantic “core” of relevance may be penalized.

Define a penalty scalar:

\[
P(C_i) = \frac{1}{1 + d(i, i_0)}
\]

Where \( i_0 \) is an anchor index (e.g., the top-k base match).

Alternatively, a simpler penalty may be used:

\[
P(C_i) = d(i)^2
\]

(CSE is flexible here; systems can choose either formulation.)

---

## 🔢 Step 4 — Carmichael-Scott Encoding Final Score

The final unified CSE score is:

\[
\text{CSE}(C_i) =
w_1 \cdot S_{\text{base}}(C_i)
+
w_2 \cdot S_{\text{neigh}}(C_i)
-
w_3 \cdot P(C_i)
\]

Where:

- \( w_1 \) emphasizes direct relevance  
- \( w_2 \) rewards contextual density  
- \( w_3 \) penalizes poor structural alignment  

Default recommended weights:

\[
w_1 = 0.7,\quad
w_2 = 0.3,\quad
w_3 = 0.1
\]

(Weights should be tuned per domain.)

---

## 📈 Interpretation of CSE

Chunks with high CSE scores exhibit:

1. **Strong direct similarity to the query**  
2. **High contextual reinforcement from neighbors**  
3. **Low structural penalty**  

Thus, CSE creates a **context-weighted scoring landscape**, improving the stability
and quality of retrieval windows for any RAG architecture.

---
