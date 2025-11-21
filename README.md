# Language Classification Pipeline

A machine learning-based language detection system that can identify the language of input text from 7 different languages: Dutch, English, French, German, Italian, Spanish, and Swedish.

## Installation

Clone the rpeo

```bash
conda env create -f environment.yml
conda activate languagepred
```

Run the jupyter notebook model.ipnyb

Click on the created gradio interface

## Documentation

This project uses a Logistic Regression classifier with TF-IDF vectorization to detect languages from text input. The model was trained on multilingual financial text data and provides a simple Gradio web interface for real-time predictions.

Model Performance
Overall Accuracy: ~89%

Works best with longer paragraphs and complete sentences
