# Netflix Content Type Classification

## Project Overview

This project classifies Netflix titles as Movies or TV Shows using metadata, genre information, country data, and text-based features from content descriptions.

The goal was to build an interpretable machine learning model and analyze classification errors.

---

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- TF-IDF

---

## Project Workflow

- Loaded and explored the Netflix dataset.
- Cleaned missing values in director, cast, country, rating, duration, and date fields.
- Engineered features from director, cast, country, genre, duration, and date columns.
- Applied MultiLabelBinarizer for country and genre features.
- Cleaned text descriptions using NLP preprocessing.
- Converted descriptions into TF-IDF features.
- Removed data leakage features.
- Trained a Logistic Regression classifier.
- Evaluated the model using accuracy, F1-score, and cross-validation.
- Performed error analysis on misclassified titles.

---

## Results

- Final Accuracy: **99.60%**
- Mean Cross-Validation F1 Score: **0.986**
- Misclassified samples: **7**

---

## Key Findings

- Movie and TV Show descriptions contain strong semantic differences.
- Genre labels and metadata provide useful classification signals.
- Very high performance was achieved after removing leakage-related features.
- Most errors occurred in ambiguous content types, such as documentaries, children’s content, and comedy-style formats.

---

## Conclusion

The model achieved strong and stable performance in classifying Netflix titles as Movies or TV Shows.

The results suggest that Netflix metadata and content descriptions contain clear patterns that separate movies from TV shows. Misclassifications were mostly related to borderline or ambiguous content types.

---

## Author

**Shamil Emirov**

Data Analyst | Python | NLP | Machine Learning

GitHub: https://github.com/ShamilEmirov

LinkedIn: https://www.linkedin.com/in/shamil-emirov-0b071032b/
