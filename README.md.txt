# Handwritten Character Generation using CNN

## Project Overview

This project uses a Convolutional Neural Network (CNN) to recognize handwritten characters and generate character sequences.

The dataset contains handwritten digits, uppercase letters, and lowercase letters.

## Dataset

- Total images: 3,410
- Number of classes: 62
- Digits: 0–9
- Uppercase letters: A–Z
- Lowercase letters: a–z
- Image size: 64 × 64 grayscale

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Pillow
- Jupyter Notebook

## Model

A CNN was trained to recognize the 62 handwritten character classes.

The model achieved a test accuracy of **56.16%**.

## Generated Output

Example generated character sequence:

`dUUYf6uBnzCPTQV8Cq0ZQHsG3p6RPL`

## Project Files

- `handwritten_text_generation.ipynb` — Jupyter Notebook
- `handwritten_character_model.keras` — Trained CNN model
- `label_encoder.pkl` — Character label mapping
- `requirements.txt` — Required Python libraries

## Note

The dataset contains individual handwritten characters rather than complete handwritten sentences. Therefore, the project generates character sequences rather than grammatically meaningful English sentences.

## Author

Harishni R

