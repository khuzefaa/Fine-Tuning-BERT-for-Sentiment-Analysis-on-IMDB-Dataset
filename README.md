# Fine-Tuning-BERT-for-Sentiment-Analysis-on-IMDB-Dataset
This project demonstrates how to fine-tune a pre-trained BERT model (bert-base-uncased) for sentiment analysis on the IMDB movie reviews dataset using Hugging Face's transformers, datasets, accelerate, and evaluate libraries. 
Usage





Clone or download the repository containing the notebook (2025_07_28.ipynb).



Ensure all dependencies are installed (see Installation).



Open the notebook in Jupyter or Google Colab.



Run the cells sequentially to:





Install libraries.



Load and preprocess the IMDB dataset.



Train and evaluate the frozen BERT model.



Train and evaluate the fine-tuned BERT model.



Compare performance metrics (accuracy and validation loss).

Dataset

The IMDB dataset is sourced from Hugging Face's datasets library, containing:





25,000 labeled training reviews (positive/negative).



25,000 labeled test reviews.



50,000 unlabeled reviews (not used in this example).

A subset of 2,000 training samples and 1,000 test samples is used for faster experimentation.

Results





Frozen BERT Model: Only the classification head is trained, resulting in faster training but lower accuracy (e.g., ~44.1% accuracy).



Fine-Tuned BERT Model: The entire model is trained, achieving higher accuracy (e.g., ~90.6%) but requiring more computational resources.
