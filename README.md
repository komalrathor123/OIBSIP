# Autocomplete and Autocorrect Data Analytics

NLP analysis comparing Bigram/Trigram autocomplete models and Levenshtein Edit Distance vs. Difflib SequenceMatcher autocorrect algorithms on a Project Gutenberg text corpus.

## Highlights
- **Autocomplete:** Built Bigram and Trigram frequency predictors and evaluated Top-3 Precision & Recall across 10 test prefixes.
- **Autocorrect:** Evaluated custom Levenshtein Edit Distance (with corpus frequency tie-breaking) against `difflib` on 20 misspelled words, visualising results with a before/after confusion matrix.