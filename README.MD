# Language Model Harness from Scratch

## 📓 Notebook
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ranjani-cse/language_model_harness/blob/main/LanguageModel_Harness.ipynb)

---

## 📊 Part 1: Seven Numbers

| # | Requirement | Your Value | Explanation |
|---|-------------|------------|-------------|
| 1 | Tensor Shapes | `(B, S, D, V) = (8, 128, 256, 10000)` | Batch, Sequence, Model Dim, Vocab Size |
| 2 | Shift Verification | ✅ Input[0]='hello', Target[0]='world' | Printed strings, not IDs |
| 3 | Contributing Tokens | 14 out of 32 (43.8%) | After masking padding |
| 4 | Loss Before/After Mask | Before: 95.7707, After: 93.5047 | Boundary mask difference |
| 5 | Perplexity | ~7.95e50 (⚠️ unusually high) | Untrained model near vocab size |
| 6 | Tied vs Untied Params | Tied: 4,711,184, Untied: 7,271,184, Savings: 35.21% | Parameter count comparison |
| 7 | Peak Memory Ratio | GPU not available (ran on CPU) | Ordinary vs chunked cross-entropy |

---

## 📊 Part 2: Two Losses (Extra Head)

| Metric | Value |
|--------|-------|
| **Loss (t+1 prediction)** | 6.2493 |
| **Loss (t+2 prediction)** | 5.9676 |
| **Total Loss** | 12.2169 |

### 📌 Interpretation

- t+1 loss is 6.2493 (predicting next token)
- t+2 loss is 5.9676 (predicting two tokens ahead)
- **Observation:** The t+2 loss is lower than t+1, which is unusual. This may indicate that the model is not learning effectively or there is a bug in the shift/target calculation for t+2.

---

## 🔍 Part 3: Demonstration

### Shift Verification (Printed Strings)
