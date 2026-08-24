# Language Model Harness from Scratch

## 📓 Notebook
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ranjani-cse/language_model_harness/blob/main/notebook.ipynb)

---

## 📊 Part 1: Seven Numbers

| # | Requirement | Your Value | Explanation |
|---|-------------|------------|-------------|
| 1 | Tensor Shapes | `(B, S, D, V) = (8, 16, 64, 1000)` | Batch, Sequence, Model Dim, Vocab Size |
| 2 | Shift Verification | ✅ Input[0]='hello', Target[0]='world' | Printed strings, not IDs |
| 3 | Contributing Tokens | [Fill from Cell 6] | After masking padding |
| 4 | Loss Before/After Mask | [Fill from Cell 7] | Boundary mask difference |
| 5 | Perplexity | [Fill from Cell 8] | Untrained model near vocab size |
| 6 | Tied vs Untied Params | [Fill from Cell 9] | Parameter count comparison |
| 7 | Peak Memory Ratio | [Fill from Cell 10] | Ordinary vs chunked cross-entropy |

---

## 📊 Part 2: Two Losses (Extra Head)

| Metric | Value |
|--------|-------|
| **Loss (t+1 prediction)** | [Fill from Cell 11] |
| **Loss (t+2 prediction)** | [Fill from Cell 11] |
| **Total Loss** | [Fill from Cell 11] |

### 📌 Interpretation
[Add your observation from Cell 11]

---

## 🔍 Part 3: Demonstration

### Shift Verification (Printed Strings)
[Paste your output from Cell 5]

### Padding Masking
[Paste your output from Cell 6]

### Document Packing & Boundary Mask
[Paste your output from Cell 7]

---

- **Notebook**: https://colab.research.google.com/github/ranjani-cse/language_model_harness/blob/main/LanguageModel_Harness.ipynb## 🔗 Links
- **GitHub Repo**: https://github.com/ranjani-cse/language_model_harness
