Emotion Detection Using Machine Learning and Deep Learning
This project aims to classify emotions from text into predefined categories using both classical Machine Learning models (Logistic Regression, SVM) and advanced Deep Learning models (LSTM, BiLSTM). The models are trained and evaluated on a labeled dataset of sentences annotated with one of six emotions.

📁 Dataset
The dataset consists of labeled text data with multi-class classification:

Emotions: anger, fear, joy, love, sadness, surprise

Files:

train.txt – Training data

test.txt – Testing data

val.txt – Validation data

🛠️ Preprocessing Steps
Lowercasing text

Removing punctuation, numbers, and extra spaces

Optional stopword removal

Tokenization for ML/DL models

Label Encoding of emotions to integers

Padding sequences for deep learning models

🧠 Machine Learning Models
Logistic Regression
Accuracy: 86%
Macro Avg F1-Score: 0.79
Strength: Simple and effective for baseline classification

Support Vector Machine (SVM)
Accuracy: 89%
Macro Avg F1-Score: 0.84
Strength: High accuracy and better handling of multiple emotion classes

🔬 Deep Learning Models
Long Short-Term Memory (LSTM)
Peak Validation Accuracy: 91.10%
Strength: Captures long-term dependencies in text sequences

Bidirectional LSTM (BiLSTM)
Peak Validation Accuracy: 90.20%
Strength: Leverages context from both past and future words for better understanding

📊 Evaluation Metrics
For ML: Accuracy, Precision, Recall, and F1-Score (using classification_report)

For DL: Accuracy and Loss curves plotted over training epochs

📈 Model Comparison
Model	Accuracy	Macro F1 Score	Strength
Logistic Regression	86%	0.79	Baseline, easy to implement
SVM	89%	0.84	Robust multi-class performance
LSTM	91.10%	-	Best generalization for this dataset
BiLSTM	90.20%	-	Rich contextual understanding

🧪 Requirements
Python 3.8+

TensorFlow

Scikit-learn

NumPy

Pandas

Matplotlib

Install all dependencies:

bash
Copy
Edit
pip install -r requirements.txt
