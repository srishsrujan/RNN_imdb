# IMDB Review Sentiment Analysis

A Streamlit app that uses a trained SimpleRNN model to classify a movie review as positive or negative.

## Files

- `main.py` — Streamlit app and review preprocessing.
- `simple_rnn_imdb.h5` — trained model loaded by the app.
- `embedding.ipynb`, `simplernn.ipynb`, `prediction.ipynb` — notebooks for the project.

## Run on Windows

The model was saved in an older Keras format. Use Python 3.11 with TensorFlow 2.15.1 to load it:

```cmd
cd /d "D:\Course Udemy Krish Naik\My Works\RNN_imdb"
py -3.11 -m venv .venv
.\.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install "tensorflow==2.15.1" streamlit numpy
python -m streamlit run main.py
```

Enter a review in the app and select **Classify** to see its sentiment and prediction score.
