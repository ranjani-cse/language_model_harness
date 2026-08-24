# Part 2: Extra Head (t+2 Prediction)

## 🧠 Model Architecture

Two-head language model with:
- **Head 1**: Predicts next token (t+1)
- **Head 2**: Predicts token after next (t+2)

Both heads share the same transformer backbone but have separate output layers.

---

## 📊 Results

### Initial Losses
| Metric | Value |
|--------|-------|
| **Loss (t+1 prediction)** | 9.4265 |
| **Loss (t+2 prediction)** | 9.4356 |
| **Total Loss** | 18.8620 |

### Training Progress (5 Steps)

| Step | Loss t+1 | Loss t+2 | Total Loss |
|------|----------|----------|------------|
| 1 | 9.4249 | 9.4293 | 18.8543 |
| 2 | 8.3912 | 8.2772 | 16.6684 |
| 3 | 7.5753 | 7.3970 | 14.9723 |
| 4 | 6.8919 | 6.6486 | 13.5405 |
| 5 | 6.2493 | 5.9676 | 12.2169 |

---

## 📈 Loss Comparison

| Head | Starting Loss | Final Loss | Reduction |
|------|---------------|------------|-----------|
| **Head 1 (t+1)** | 9.4265 | 6.2493 | 3.1772 (33.7%) |
| **Head 2 (t+2)** | 9.4356 | 5.9676 | 3.4680 (36.7%) |

### Loss Progression
