# Transformer-Based Next-Token Prediction Using Self-Attention

## 📌 Project Overview

This project implements a Transformer-based language model for next-token prediction using the Self-Attention mechanism.

The model learns relationships between words in a text sequence and predicts the most probable next word based on the given input.

The implementation uses TensorFlow and Keras to build a simplified Transformer architecture with token embeddings, positional embeddings, Multi-Head Self-Attention, Feed Forward Networks, and Softmax classification.

## 🎯 Objectives

- Understand Transformer architecture.
- Implement Self-Attention mechanisms.
- Perform text tokenization and preprocessing.
- Generate token embeddings and positional embeddings.
- Implement causal masking to prevent future-token information leakage.
- Train a Transformer model for next-token prediction.
- Visualize training accuracy and loss.

## 🛠️ Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- NumPy
- Matplotlib

## 📂 Dataset Description

This project uses a small custom text dataset containing sentences related to:

- Machine Learning
- Deep Learning
- Artificial Intelligence
- Natural Language Processing
- Neural Networks
- Transformer Architecture

The dataset is preprocessed using the Keras Tokenizer.

**Dataset Characteristics:**
- Dataset Type: Custom Text Dataset
- Input: Text Sequences
- Output: Next Token
- Tokenization: Word-Level Tokenization
- Padding: Pre-Padding

## 🧠 Transformer Model Architecture

The model consists of the following components:

| Component | Description |
|---|---|
| Tokenization | Converts words into numerical tokens |
| Token Embedding | Converts tokens into vector representations |
| Positional Embedding | Represents token positions |
| Multi-Head Attention | Learns relationships between tokens |
| Causal Masking | Prevents access to future tokens |
| Layer Normalization | Stabilizes model training |
| Feed Forward Network | Learns complex representations |
| Global Average Pooling | Combines sequence representations |
| Softmax Output | Predicts the next token |

### Model Configuration

- Embedding Dimension: 64
- Number of Attention Heads: 4
- Feed Forward Dimension: 128
- Dropout Rate: 0.2
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Epochs: 200
- Batch Size: 8

## ⚙️ Project Workflow

1. Import the required Python libraries.
2. Create a custom text dataset.
3. Perform text tokenization.
4. Convert sentences into numerical sequences.
5. Generate input-output training sequences.
6. Apply sequence padding.
7. Create token embeddings.
8. Add positional embeddings.
9. Implement Multi-Head Self-Attention.
10. Apply causal masking.
11. Build the Feed Forward Network.
12. Train the Transformer model.
13. Visualize training accuracy and loss.
14. Predict the next token for new text inputs.
15. Save the trained model.

## 📊 Model Evaluation

The model performance is monitored using:

- Training Accuracy
- Training Loss
- Next-Token Prediction Results

Accuracy and loss graphs are generated to visualize the model's learning process.

## 📈 Results

The trained Transformer model learns basic word relationships from the custom text dataset and predicts the next token based on input sequences.

Example predictions:

| Input Text | Expected Example Prediction |
|---|---|
| machine learning | is |
| deep learning | is |
| artificial intelligence | is |
| self attention | helps |
| neural networks | learn |

Actual predictions may vary depending on training.

## 🚀 How to Run the Project

**Step 1:** Open Google Colab.

https://colab.research.google.com/

**Step 2:** Create a new notebook.

**Step 3:** Copy and paste the Python implementation into a code cell.

**Step 4:** Execute the code.

**Step 5:** Observe the training accuracy, loss graphs, and next-token predictions.

No external dataset download is required.

## 📁 Project Structure

```text
Transformer-Next-Token-Prediction/
│
├── Transformer_Next_Token_Prediction.ipynb
│
└── README.md
```

## 🔮 Future Improvements

- Train using a larger text dataset.
- Implement a complete Transformer Decoder architecture.
- Experiment with different attention head configurations.
- Use subword tokenization techniques.
- Improve next-token prediction accuracy.
- Implement text generation by repeatedly predicting subsequent tokens.
- Compare performance with existing language models.

## 👨‍💻 Author

**Keerthivasan M**

GitHub: https://github.com/keerthivasan417

## 📜 License

This project is developed for educational and research purposes.
