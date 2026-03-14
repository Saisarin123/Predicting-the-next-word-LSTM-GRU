# Predicting-the-next-word-LSTM
## Project Overview
This project builds a Next Word Prediction model using an LSTM (Long Short-Term Memory) neural network.  
The model learns patterns from a text dataset and predicts the next word based on the sequence of previous words.

## Objective
The objective of this project is to train a deep learning model capable of predicting the next word in a sentence by learning contextual relationships between words.

## Dataset
The model is trained using a text dataset:

Dataset: Hamlet by William Shakespeare

The text data is processed and converted into numerical sequences so that it can be used to train the LSTM model.

## Technologies and Libraries Used
•⁠  ⁠Python
•⁠  ⁠TensorFlow
•⁠  ⁠Keras
•⁠  ⁠NumPy
•⁠  ⁠Pickle
•⁠  ⁠Jupyter Notebook

## Project Files
experiments.ipynb  
Notebook containing data preprocessing, sequence generation, model training, and prediction testing.

hamlet.txt  
Text dataset used for training the model.

next_word_lstm.h5  
Saved trained LSTM model.

tokenizer.pickle  
Tokenizer used to convert text into numerical sequences.

requirements.txt  
Contains all required Python libraries to run the project.

## Model Workflow
1.⁠ ⁠Load the text dataset.
2.⁠ ⁠Convert the text into sequences using a tokenizer.
3.⁠ ⁠Create input-output sequences for training.
4.⁠ ⁠Train an LSTM neural network on the sequences.
5.⁠ ⁠Use the trained model to predict the next word.

## Example

Input:
To be or not to

Predicted Output:
be

## How to Run the Project
1.⁠ ⁠Install the required libraries using:
pip install -r requirements.txt

2.⁠ ⁠Open the notebook:
experiments.ipynb

3.⁠ ⁠Run the cells to train the model or test predictions.
