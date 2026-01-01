# 🚀 Next Word Prediction using LSTM

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange.svg)
![LSTM](https://img.shields.io/badge/Model-LSTM-brightgreen.svg)
![NLP](https://img.shields.io/badge/Domain-NLP-purple.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)  

# 📌 Project Overview  
This project implements a Next Word Prediction system using Long Short-Term Memory (LSTM) neural networks.
The model learns word sequences from text data and predicts the most probable next word based on previous context.

The project demonstrates an end-to-end Natural Language Processing (NLP) workflow, including text preprocessing, sequence modeling, and probabilistic word prediction using deep learning.    

# 🧠 Key Concepts Covered  
```
-> Natural Language Processing (NLP)  
-> Text Tokenization & Padding  
-> Sequence Generation for Language Modeling  
-> Word Embeddings  
-> LSTM-based Sequence Learning  
-> Softmax-based Multi-class Prediction  
-> Categorical Cross-Entropy Loss    
```

# 🏗️ Project Architecture  
Pipeline Flow:  
```
┌──────────────┐
│   Raw Text   │
└──────┬───────┘
       ↓
┌──────────────┐
│ Tokenization │
└──────┬───────┘
       ↓
┌────────────────────────┐
│Input Sequences Creation│
└──────┬─────────────────┘
       ↓
┌──────────────┐
│    Padding   │
└──────┬───────┘
↓
┌──────────────┐
│   Embedding  │
└──────┬───────┘
       ↓
┌──────────────┐
│     LSTM     │
└──────┬───────┘
       ↓
┌──────────────────┐
│ Dense (Softmax)  │
└──────┬───────────┘
       ↓
┌──────────────────┐
│ Next Word Output │
└──────────────────┘
```
# 🧩 Model Architecture  
```
| Layer     | Description                                       |
| --------- | ------------------------------------------------- |
| Input     | Fixed-length word sequences                       |
| Embedding | Converts tokens into dense vector representations |
| LSTM      | Learns long-term dependencies in text             |
| Dense     | Predicts probability distribution over vocabulary |


Loss Function: categorical_crossentropy
Optimizer: Adam
Evaluation Metric: Accuracy

```
# 📊 Dataset Details 
```
Type: Custom text corpus (Technology & Programming domain)
Vocabulary Size: 221 unique tokens
Sequence Length: 14
Target Encoding: One-hot encoded labels

The dataset is generated dynamically from the input text through tokenization and sequence slicing.
```
# ⚙️ Technologies Used  
```
-> Programming Language: Python
-> Deep Learning Framework: TensorFlow / Keras
-> Model Type: LSTM (Recurrent Neural Network)
-> Development Environment: Google Colab
-> Version Control: Git & GitHub
```
# ▶️ How to Run the Project  
1️⃣ Clone the repository
```
git clone https://github.com/thepeeyushyadav/next-word-prediction-lstm.git
```
2️⃣ Navigate to the project directory
```
cd next-word-prediction-lstm
```
3️⃣ Open the notebook
```
Open NextWordPredictor.ipynb in:
  Google Colab or
  Jupyter Notebook
```
4️⃣ Run all cells sequentially
```
The notebook handles:
  Text preprocessing
  Model training
  Next word prediction
```
# 🚀 Future Improvements
```
Add Bidirectional LSTM
Use larger and diverse datasets
Implement Beam Search for better predictions
Upgrade to Transformer-based architecture
Deploy as a web-based autocomplete demo
```
# 👨‍💻 Author  
👨‍💻 Piyush Pal 📍 Dewas, Indore, Madhya Pradesh 📫 thepeeyushyadav0@gmail.com

🔗 LinkedIn Profile 📸 Instagram 🎥 YouTube (ThinkCodeX)
