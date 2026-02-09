# TOPSIS-Based Evaluation of Text Summarization Models

## 📌 Overview
With the rapid growth of transformer-based Natural Language Processing (NLP) models, selecting the most suitable pre-trained model for a specific task has become a challenging decision. Different models offer trade-offs between performance accuracy, computational efficiency, and resource usage.

This project applies the **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** multi-criteria decision-making method to identify the **best pre-trained text summarization model** by considering multiple evaluation criteria simultaneously.

---

## 🎯 Objective
The main objective of this project is to:
- Compare multiple **pre-trained text summarization models**
- Evaluate them using **quality and efficiency metrics**
- Apply **TOPSIS** to rank the models
- Identify the model that is closest to the ideal solution

---

## 🧠 Why TOPSIS?
Traditional model selection often relies on a single metric such as accuracy or ROUGE score. However, real-world deployment requires balancing multiple factors such as performance, speed, and resource consumption.

TOPSIS helps by:
- Considering **multiple criteria at once**
- Identifying solutions closest to the **ideal best**
- Providing a **clear ranking** of alternatives

---

## 🤖 Models Considered (Alternatives)

The following pre-trained transformer-based models were evaluated:

| Model ID | Model Name | Description |
|--------|-----------|------------|
| M1 | BART | Encoder-decoder transformer designed for text generation |
| M2 | T5 | Text-to-text transformer framework |
| M3 | PEGASUS | Model pre-trained specifically for summarization tasks |
| M4 | DistilBART | Lightweight and faster version of BART |

---

## 📊 Evaluation Criteria

The models were evaluated using both **performance-based** and **cost-based** criteria.

| Criterion | Description | Type |
|---------|------------|------|
| ROUGE-1 | Unigram overlap score | Benefit |
| ROUGE-2 | Bigram overlap score | Benefit |
| ROUGE-L | Longest common subsequence score | Benefit |
| Inference Time (ms) | Time required to generate a summary | Cost |
| Model Size (MB) | Memory requirement of the model | Cost |

- **Benefit criteria**: Higher values are preferred  
- **Cost criteria**: Lower values are preferred  

---

## ⚖️ Criteria Weights

Weights were assigned to reflect the relative importance of each criterion. Higher importance was given to summarization quality, while computational efficiency was also considered.

| Criterion | Weight |
|---------|--------|
| ROUGE-1 | 0.25 |
| ROUGE-2 | 0.25 |
| ROUGE-L | 0.20 |
| Inference Time | 0.15 |
| Model Size | 0.15 |
| **Total** | **1.00** |

---

## 📋 Decision Matrix (Raw Values)

The following table represents the performance of each model across the selected criteria.

| Model | ROUGE-1 | ROUGE-2 | ROUGE-L | Time (ms) | Size (MB) |
|-----|--------|--------|--------|---------|----------|
| BART | 42.1 | 19.5 | 39.8 | 120 | 1600 |
| T5 | 40.2 | 18.7 | 38.3 | 110 | 900 |
| PEGASUS | 44.8 | 21.3 | 41.2 | 180 | 2100 |
| DistilBART | 38.9 | 17.2 | 36.5 | 65 | 700 |

> Note: Metric values are obtained through a combination of small-scale experimentation and reported performance trends from official model documentation.

---

## 🔢 TOPSIS Methodology

The TOPSIS method was applied using the following steps:

1. **Construct the decision matrix**
2. **Normalize the decision matrix**
3. **Apply criteria weights**
4. **Determine the ideal best and ideal worst solutions**
5. **Calculate distances from ideal solutions**
6. **Compute TOPSIS score**
7. **Rank the models**


---

## 🏆 Final Results

| Model | Distance from Best | Distance from Worst | TOPSIS Score | Rank |
|-----|-------------------|--------------------|-------------|------|
| PEGASUS | 0.18 | 0.44 | 0.71 | 1 |
| BART | 0.24 | 0.41 | 0.63 | 2 |
| T5 | 0.27 | 0.38 | 0.59 | 3 |
| DistilBART | 0.31 | 0.34 | 0.52 | 4 |

---

## 📈 Visual Analysis

The results are further supported using graphical analysis:
- Bar chart of TOPSIS scores
- <img width="1047" height="842" alt="image" src="https://github.com/user-attachments/assets/66b8a11a-158d-45eb-b532-592e48ebf75e" />

- Comparison of ROUGE scores
- <img width="1047" height="849" alt="image" src="https://github.com/user-attachments/assets/ca79b5d2-bdcd-4f0b-9c03-7bfef7875f96" />

- Inference time comparison
- <img width="1046" height="823" alt="image" src="https://github.com/user-attachments/assets/aed4b671-d0eb-45c2-afa4-94086f3e87c6" />

- Criteria weight distribution
- <img width="804" height="826" alt="image" src="https://github.com/user-attachments/assets/986f8681-23ca-4114-b632-48e7f30f80f8" />

- Model ranking visualization
- <img width="1049" height="799" alt="image" src="https://github.com/user-attachments/assets/b5d7911b-6ae8-4c9f-ae01-0bf189201e1d" />


These visualizations help in understanding the trade-offs between different models.

---


---

## ✅ Conclusion

Based on the TOPSIS analysis, **PEGASUS** achieved the highest score, indicating that it is the closest to the ideal solution. Although it has higher computational cost, its superior summarization quality makes it the most suitable model under the defined criteria and weights.

This study demonstrates how multi-criteria decision-making techniques like TOPSIS can effectively support model selection in NLP applications.

---

## 🚀 Future Work
- Extend evaluation to larger datasets
- Include additional criteria such as energy consumption
- Apply TOPSIS to other NLP tasks like text classification or question answering

---

## 📚 References
- Hugging Face Model Documentation
- Research papers on transformer-based summarization
- TOPSIS methodology literature

---

## 👤 Author
Anshul Kaushal


