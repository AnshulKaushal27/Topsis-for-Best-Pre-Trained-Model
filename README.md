# TOPSIS-Based Evaluation of Text Summarization Models

## 📌 Overview

With the rapid advancement of transformer-based Natural Language Processing (NLP) models, selecting the most suitable pre-trained model for a specific task has become increasingly complex. Different models demonstrate trade-offs between summarization quality, computational efficiency, and resource requirements.

This project applies the **TOPSIS** (Technique for Order Preference by Similarity to Ideal Solution) multi-criteria decision-making method to objectively identify the best pre-trained text summarization model by evaluating multiple performance and efficiency criteria simultaneously.

## 🎯 Objective

The primary objectives of this project are:

- Compare multiple pre-trained text summarization models from Hugging Face
- Evaluate models using quality and efficiency metrics
- Apply a custom PyPI implementation of TOPSIS
- Rank models based on closeness to the ideal solution
- Provide graphical and tabular analysis to support decision-making

## 🧠 Why TOPSIS?

Traditional model selection often relies on a single evaluation metric such as ROUGE score. However, practical deployment requires balancing multiple factors:

- **Accuracy**: How well does the model summarize?
- **Speed**: How quickly can it generate summaries?
- **Memory usage**: How much space does the model consume?
- **Computational cost**: What resources are required for inference?

**TOPSIS enables:**

- Simultaneous evaluation of multiple criteria
- Identification of the solution closest to the ideal best
- Objective ranking of alternatives
- Practical decision-making for real-world NLP applications

## 📂 Dataset

The evaluation was performed using the **CNN/DailyMail dataset** from Hugging Face.

| Property | Details |
|----------|---------|
| **Source** | Hugging Face `cnn_dailymail` (v3.0.0) |
| **Subset** | Test split (5 samples for experimental evaluation) |
| **Task** | Abstractive text summarization |
| **Content** | Long-form news articles with human-written reference summaries |

## 🤖 Models Evaluated

The following pre-trained transformer-based models were evaluated:

| ID | Model Name | Model ID | Description |
|----|-----------|----------|-------------|
| M1 | BART | `facebook/bart-large-cnn` | Large encoder-decoder model fine-tuned for summarization |
| M2 | T5 | `t5-small` | Lightweight text-to-text transformer |
| M3 | PEGASUS | `google/pegasus-cnn_dailymail` | Model pre-trained specifically for summarization |
| M4 | DistilBART | `sshleifer/distilbart-cnn-12-6` | Compressed and faster version of BART |

All models were loaded directly from Hugging Face and evaluated on the same dataset subset.

## 📊 Evaluation Criteria

Each model was evaluated using both benefit and cost criteria:

| Criterion | Description | Type | Note |
|-----------|-------------|------|------|
| ROUGE-1 | Unigram overlap score | Benefit | Higher is better |
| ROUGE-2 | Bigram overlap score | Benefit | Higher is better |
| ROUGE-L | Longest common subsequence score | Benefit | Higher is better |
| Inference Time (ms) | Total time required to generate summaries | Cost | Lower is better |
| Model Size (MB) | Memory requirement of the model | Cost | Lower is better |

## ⚖️ Criteria Weights

The weights were selected to emphasize summarization quality while still accounting for efficiency:

| Criterion | Weight |
|-----------|--------|
| ROUGE-1 | 0.25 |
| ROUGE-2 | 0.25 |
| ROUGE-L | 0.20 |
| Inference Time | 0.15 |
| Model Size | 0.15 |
| **Total** | **1.00** |

## 📋 Decision Matrix (Experimental Results)

The following table shows the actual performance obtained from experimental evaluation:

| Model | ROUGE-1 | ROUGE-2 | ROUGE-L | Inference Time (ms) | Model Size (MB) |
|-------|---------|---------|---------|-------------------|-----------------|
| BART | 41.47 | 19.64 | 31.49 | 108237 | 1600 |
| T5 | 29.50 | 9.17 | 22.76 | 16497 | 242 |
| PEGASUS | 0.87 | 0.00 | 0.87 | 396787 | 2280 |
| DistilBART | 47.94 | 21.53 | 35.62 | 75190 | 1220 |

**Computation Details:**
- ROUGE scores computed using Hugging Face Transformers and ROUGE evaluation library
- Inference timing measured during model inference
- Analysis performed using custom TOPSIS PyPI package

## 🔢 TOPSIS Methodology

The TOPSIS method was applied in the following sequence:

1. **Construct the decision matrix** - Organize model performance data
2. **Normalize the matrix** - Scale values to comparable ranges
3. **Apply criteria weights** - Assign importance to each criterion
4. **Determine ideal solutions** - Identify ideal best and ideal worst scenarios
5. **Compute distances** - Calculate distances from ideal solutions
6. **Calculate TOPSIS score** - Compute final ranking scores
7. **Rank models** - Order alternatives by TOPSIS scores

### Command Execution

```bash
topsis decision_matrix.csv "0.25,0.25,0.20,0.15,0.15" "+,+,+,-,-" output.csv
```

**Parameters:**
- `decision_matrix.csv`: Input file with model evaluation metrics
- `"0.25,0.25,0.20,0.15,0.15"`: Weights for each criterion
- `"+,+,+,-,-"`: Impact type (+: benefit, -: cost)
- `output.csv`: Output file with TOPSIS results

## 🏆 Final Results

| Model | TOPSIS Score | Rank |
|-------|-------------|------|
| **DistilBART** | 0.852986 | 🥇 1 |
| **BART** | 0.768368 | 🥈 2 |
| **T5** | 0.635659 | 🥉 3 |
| **PEGASUS** | 0.000000 | 4 |

## 📈 Visual Analysis

The results are supported using graphical analysis:


-*TOPSIS Score Comparison** - Overall ranking visualization
- *<img width="790" height="490" alt="download" src="https://github.com/user-attachments/assets/20416955-b3e7-4664-a8ab-931d54b96425" />
- **ROUGE Score Comparison** - Quality metrics across models
- <img width="790" height="490" alt="download" src="https://github.com/user-attachments/assets/68fade85-3a2e-4cdb-bd67-abdcf59ef362" />
-**Inference Time Comparison** - Computational efficiency analysis
-  <img width="790" height="490" alt="download" src="https://github.com/user-attachments/assets/a65c7af0-2c55-4260-9896-a74b78127326" />

These visualizations clearly demonstrate the trade-offs between quality and computational efficiency.

## ✅ Key Findings

Based on the TOPSIS analysis:

1. **DistilBART** achieved the highest TOPSIS score (0.853), indicating the closest proximity to the ideal solution. It provides an excellent balance between summarization quality and computational efficiency.

2. **BART** achieved strong summarization quality (ROUGE-1: 41.47) but its higher computational cost (108237 ms inference time) reduced its overall ranking.

3. **T5** performed efficiently with lower resource requirements but lacked competitive ROUGE performance (ROUGE-1: 29.50).

4. **PEGASUS** demonstrated poor performance in this experimental setup and ranked last, with extremely high inference time (396787 ms).

**Conclusion:** This study demonstrates that multi-criteria decision-making techniques like TOPSIS provide a structured and objective approach to selecting NLP models based on balanced evaluation of multiple criteria simultaneously.

## 🚀 Future Work

- Evaluate on a larger dataset subset for more robust results
- Include additional criteria such as GPU memory usage and latency variance
- Perform sensitivity analysis on weights to test robustness
- Extend the framework to other NLP tasks (translation, classification, question-answering)
- Implement real-time performance monitoring
- Add batch processing evaluation metrics

## 📋 Requirements

```
huggingface-hub>=0.16.0
transformers>=4.30.0
datasets>=2.10.0
rouge-score>=0.1.2
topsis>=1.0.0
pandas>=1.5.0
matplotlib>=3.7.0
numpy>=1.24.0
```

## 💻 Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/topsis-text-summarization.git
cd topsis-text-summarization
```

2. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## 🏃 Usage

1. **Prepare your decision matrix:**
Create a CSV file with model metrics (`decision_matrix.csv`):
```csv
ROUGE-1,ROUGE-2,ROUGE-L,Inference Time,Model Size
41.47,19.64,31.49,108237,1600
29.50,9.17,22.76,16497,242
0.87,0.00,0.87,396787,2280
47.94,21.53,35.62,75190,1220
```

2. **Run TOPSIS analysis:**
```bash
topsis decision_matrix.csv "0.25,0.25,0.20,0.15,0.15" "+,+,+,-,-" output.csv
```

3. **View results:**
```bash
cat output.csv
```

## 📚 References

- [Hugging Face Transformers Documentation](https://huggingface.co/docs/transformers/)
- [CNN/DailyMail Dataset](https://huggingface.co/datasets/cnn_dailymail)
- [ROUGE Evaluation Metric](https://github.com/google-research/google-research/tree/master/rouge)
- [TOPSIS Methodology](https://en.wikipedia.org/wiki/TOPSIS)
- [Paper: TOPSIS Method for Multi-Criteria Decision Making](https://doi.org/10.1016/0305-0483(88)90033-X)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Anshul Kaushal**

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues and enhancement requests.

## ❓ FAQ

**Q: Why not use BERT for summarization?**
A: BERT is an encoder-only model designed for understanding tasks, not generation tasks. Summarization requires decoder models like BART, T5, or PEGASUS.

**Q: Can I add more criteria to the analysis?**
A: Yes! Simply add columns to your decision matrix and update the weights accordingly (ensuring they sum to 1.0).

**Q: How are the TOPSIS scores between 0 and 1?**
A: TOPSIS scores represent the relative closeness to the ideal solution. A score of 0 means closest to the worst solution, and 1 means closest to the best solution.

## 📧 Contact

For questions or suggestions, please open an issue on GitHub or contact the author directly.

---

**Last Updated:** February 2026
**Project Status:** Active
