# Name Language Classifier (CharRNN)

This project is a simple character-level RNN model that predicts the language (country) of a given name.

## Features
- Character-level one-hot encoding
- Trains on names from different languages
- Predicts the most likely language for a given name

## Dataset
- Text files in `data/names/` folder
  - `english.txt` → English names
  - `korean.txt` → Korean names
  - (Optional) add more languages by creating new text files

## Usage
```python
# Load dataset
alldata = NamesDataset("data/names")

# Train model
all_losses = train(rnn, train_set, n_epoch=10, learning_rate=0.15, n_batch_size=4)

# Test random names
test_random_samples(rnn, n_samples=10)
```
