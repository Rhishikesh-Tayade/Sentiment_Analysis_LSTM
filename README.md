🎥 LSTM Movie Review Sentiment Classifier
An end-to-end Natural Language Processing (NLP) project that uses a Long Short-Term Memory (LSTM) recurrent neural network to classify movie reviews as either Positive or Negative sentiment.

✨ Key Features
Deep Learning Architecture: Utilizes a single-layer LSTM model for sequence modeling, effective at capturing long-term dependencies in text.
Dataset: Trained on the industry-standard IMDB Movie Reviews dataset (25,000 training, 25,000 testing).

Files
"best_imdb_lstm_model1.h5" this file is attached you can download the model (size --> 16.5 MB)

🚀 Model Details and Architecture
The sentiment classifier is built using a Keras Sequential model with the following layer stack:

Layer

Type

Configuration

Purpose

Input

Embedding

VOCAB_SIZE=10000, MAX_LENGTH=250

Converts word indices into dense, semantic vectors (128 dimensions).

Hidden

LSTM

units=64

The core layer that processes the sequence of words and captures context dependencies.

Hidden

Dropout

rate=0.4

Randomly drops units during training to prevent overfitting.

Output

Dense

units=1, activation='sigmoid'

Final classification layer, outputting a single probability (0 = Negative, 1 = Positive).

Hyperparameters
Max Vocabulary Size (VOCAB_SIZE): 10,000

Max Sequence Length (MAX_LENGTH): 250 words

Epochs (Training Runs): 15

Loss Function: binary_crossentropy

Optimizer: adam

🔮 How to Predict Manually
If you wanted to use the model directly in a Python script (outside of Gradio), you would follow these steps (included in train_and_predict.py):

Load the model using tensorflow.keras.models.load_model('best_imdb_lstm_model1.h5').

Tokenize the new raw text input using the original imdb.get_word_index().

Pad the resulting sequence of integers to the required MAX_LENGTH.

Call model.predict(padded_sequence).

Interpret the output: a score greater than 0.5 is Positive.
