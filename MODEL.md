# Model Documentation
## Approach
This project uses a hybrid entity-specific NLP pipeline:
1. Build an entity-aware text representation from `entity`, optional metadata, and `context`.
2. Encode each example with a sentence-transformer embedding model.
3. Check for an exact labeled training example match.
4. Check for a high-similarity nearest labeled example match.
5. Fall back to a multinomial logistic-regression classifier on embeddings.
6. Predict one of `positive`, `negative`, `neutral`, `mixed`, or `unclear`.
7. Return a response similar to the Go API: `sentiment`, `confidence`, and `reasoning`.
## Embedding model
The notebook uses:
```text
sentence-transformers/all-MiniLM-L6-v2
```
This model is small, mature, and suitable for local experimentation. It can be swapped for a larger sentence-transformer model if higher quality is needed.
## Classifier
The notebook trains:
```text
sklearn.linear_model.LogisticRegression
```
The classifier uses class balancing and probability outputs. If classifier confidence is below `CONFIDENCE_THRESHOLD`, the notebook returns `unclear`.

Before logistic regression runs, the notebook applies two labeled-example checks:
- Exact match: if the canonical model text exactly matches a row from `sample_data.csv`, the row label is returned with confidence `1.0`.
- Nearest-neighbor match: if the encoded input is similar enough to a labeled row, controlled by `NEAREST_NEIGHBOR_THRESHOLD`, the nearest row label is returned and confidence is cosine similarity.

This prevents exact or near-identical labeled examples from being forced to `unclear` because of weak probability calibration.
## Entity-specific classification
The task is not whole-document sentiment analysis. The input representation explicitly includes:
- `entity`
- `entity_description`
- `matched_term`
- `language`
- `context`
This helps the classifier learn sentiment toward the supplied entity rather than unrelated sentiment in the same text.
## Output labels
Supported labels:
- `positive`
- `negative`
- `neutral`
- `mixed`
- `unclear`
Unknown labels should be normalized to `unclear`.
## Evaluation
The notebook performs a stratified train/test split when possible and prints:
- classification report
- confusion matrix
- sample predictions

Evaluation primarily reflects the logistic-regression fallback. Exact-match and nearest-neighbor behavior should also be tested with representative examples after dataset changes.
For production use, expand the dataset and maintain a separate holdout set.
## Notebook formatting
Use Black with Jupyter support:
```bash
python -m black --ipynb aeo-sentiment-classification.ipynb
python -m black --check --ipynb aeo-sentiment-classification.ipynb
```
## Limitations
- The included sample data is for local experimentation and should not be treated as production-ready.
- Exact training-example matches are deterministic and may mask classifier weaknesses on novel phrasing.
- Nearest-neighbor matching depends on embedding similarity; similar wording can still carry different sentiment.
- A linear classifier can miss subtle target-dependent sentiment.
- Class probabilities are approximate confidence scores, not calibrated guarantees.
- Confidence values have different meanings by path: exact match is `1.0`, nearest neighbor is cosine similarity, and classifier fallback is probability.
- Multilingual behavior requires representative multilingual data.
- The lookup table, embeddings, nearest-neighbor behavior, and classifier must be rebuilt after dataset or embedding-model changes.
