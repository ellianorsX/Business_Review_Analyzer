# Business Review Analyzer

A lightweight NLP portfolio project for analyzing customer feedback from restaurants, online stores, and other businesses in English and Korean.

## Features

- Automatic language detection and binary sentiment classification (positive / negative)
- Overall sentiment percentages and per-review confidence scores
- Product mentions matched against an editable catalog
- Price extraction and rule-based price opinion classification
- Interactive Gradio dashboard

## Models and evaluation

| Language | Model | Method |
| --- | --- | --- |
| English | DistilBERT (distilbert-base-uncased) | Fine-tuned on Yelp Polarity |
| Korean | daekeun-ml/koelectra-small-v3-nsmc | Pretrained sentiment model |

English training used 2,000 reviews, one epoch, and a 500-review evaluation subset of Yelp Polarity. The recorded evaluation accuracy was **92.2%** (loss: 0.2448). Korean business-domain accuracy has not been measured.

## Run in Google Colab

Open [Business_Review_Analyzer.ipynb](Business_Review_Analyzer.ipynb) in Colab and execute the cells in order. A GPU is optional but recommended for the English fine-tuning step. The notebook saves the trained English checkpoint to Google Drive; model weights are not committed to GitHub. The final cell launches a temporary, password-protected Gradio demo.

Enter one review per line and optionally provide comma-separated product names. Click **Analyze reviews** to see the report.

## Stack

Python, PyTorch, Hugging Face Transformers, Datasets, langdetect, regular expressions, Gradio, Google Colab.

## Limitations

This is an educational MVP, not a sales forecasting tool. Product mentions are not sales counts; price opinions use keyword rules, not a learned price model. Unsupported languages are skipped. Do not submit private customer information to the demo.
