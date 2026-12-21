# RNN-Based Sentiment Analysis | Deep Learning

## 📌 Project Overview
This project implements a Recurrent Neural Network (RNN) using Deep Learning to perform Sentiment Analysis on customer reviews.

The model analyzes text reviews and classifies them into three sentiment categories:
- Positive
- Negative
- Neutral

The project uses text preprocessing, tokenization, sequence padding, and a SimpleRNN model to predict the sentiment of customer reviews.

## 🎯 Project Objectives
- Understand text preprocessing techniques.
- Convert text data into numerical sequences.
- Build an RNN model using TensorFlow and Keras.
- Classify customer reviews into sentiment categories.
- Predict sentiment for new text inputs.

## 🛠️ Technologies & Libraries Used
- Python
- NumPy
- Pandas
- Scikit-learn
- TensorFlow
- Keras
- Deep Learning
- Natural Language Processing (NLP)

## 📂 Project Structure

```text
RNN-Sentiment-Analysis/
│
├── RNN.ipynb
├── rnn_sentiment_analysis_dataset.csv
└── README.md
```

## ⚙️ Project Workflow

**1. Data Loading**
- Imported the sentiment analysis dataset using Pandas.
- Explored customer reviews and sentiment categories.

**2. Text Preprocessing**
- Converted text into lowercase.
- Removed special characters and numbers.

**3. Label Encoding**
- Converted sentiment labels into numerical values.
- Applied One-Hot Encoding.

**4. Tokenization**
- Converted text reviews into numerical sequences using Keras Tokenizer.

**5. Padding**
- Used `pad_sequences()` to make all input sequences equal in length.
- Maximum sequence length: 15.

**6. Model Building**

Created a Sequential Deep Learning model with:

- Embedding Layer (16 dimensions)
- SimpleRNN Layer (32 units)
- Dense Output Layer (3 neurons, Softmax activation)

**7. Model Training**
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Epochs: 30
- Batch Size: 8
- Validation Split: 20%

**8. Model Evaluation**
Evaluated the trained model using test data and calculated test accuracy.

**9. Sentiment Prediction**
Created a custom prediction function to classify new customer reviews as Positive, Negative, or Neutral.

## 🧠 Model Architecture

```python
model = Sequential()

model.add(Embedding(
    input_dim=len(tokenizer.word_index) + 1,
    output_dim=16
))

model.add(SimpleRNN(32))

model.add(Dense(3, activation='softmax'))
```

## 📊 Model Performance

- Test Accuracy: **41.67%**
- Training Epochs: 30
- Sentiment Classes: 3

*Note: The dataset contains only 60 sample reviews, so the model's performance is limited. More training data and further model tuning are needed to improve accuracy.*

## 🔍 Sample Predictions

| Customer Review | Predicted Sentiment |
|---|---|
| I hate this product | Negative |
| This product is very average | Neutral |
| Great product | Positive |

## 🚀 How to Run This Project

1. Download or clone this repository.
2. Open `RNN.ipynb` in Google Colab or Jupyter Notebook.
3. Upload `rnn_sentiment_analysis_dataset.csv`.
4. Install the required libraries if needed.
5. Run all notebook cells.
6. Test the model using your own customer reviews.

## 📌 Key Learnings
- Basics of Natural Language Processing (NLP).
- Text cleaning and preprocessing.
- Tokenization and Padding.
- Label Encoding and One-Hot Encoding.
- Building an RNN model using TensorFlow and Keras.
- Training and evaluating a Deep Learning model.
- Making predictions on new text data.

## 👩‍💻 Author
**Nikita Sharma**

Aspiring Machine Learning & Deep Learning Enthusiast.

**Skills:** Python | SQL | Machine Learning | Deep Learning | TensorFlow | NLP

---
⭐ If you find this project useful, feel free to explore the repository!

