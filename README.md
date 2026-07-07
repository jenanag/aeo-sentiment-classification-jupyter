# AEO Sentiment Classification Jupyter
A Jupyter prototype for entity-specific sentiment classification using sentence-transformer embeddings, labeled-example matching, and a small trained classifier.
This project mirrors the interface of the `aeo-sentiment-classification-api-go` service, but runs locally in a notebook for experimentation, data review, and model iteration.
## Project structure
```text
.
├── aeo-sentiment-classification.ipynb  # Main notebook
├── sample_data.csv                     # Labeled entity sentiment examples
├── requirements.txt                    # Python dependencies
├── DATA.md                             # Dataset documentation
├── MODEL.md                            # Model and classification notes
└── .gitignore
```
## Requirements
- Python 3.10 or newer recommended
- Jupyter Notebook or JupyterLab
- Internet access on first run to download the embedding model
Install dependencies:
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name aeo-sentiment-classification --display-name "AEO Sentiment Classification"
```
## Usage
1. Open `aeo-sentiment-classification.ipynb` in Jupyter or the IDE.
2. Select the project virtual environment/kernel.
3. Run the notebook cells from top to bottom.
4. Use `classify_entity_sentiment(...)` to classify new entity/context pairs.

Classification order:
1. Exact labeled training example match from `sample_data.csv`.
2. High-similarity nearest labeled example match using sentence-transformer cosine similarity.
3. Logistic-regression fallback with a low-confidence `unclear` threshold.

Because of this hybrid flow, `sample_data.csv` is both training data and a labeled example memory. Re-run the full notebook after editing the CSV so the lookup table, embeddings, nearest-neighbor index, and classifier are rebuilt.

The notebook `examples` cell is a holdout evaluation set, not training data. These examples are intentionally absent from `sample_data.csv` so they test generalization rather than exact-match lookup. Each example includes `expected_sentiment`; the cell prints expected vs predicted labels and builds `example_results_df`. Only add a holdout example to `sample_data.csv` when you intentionally want to promote a recurring failure into training data, then replace it with a new unseen holdout case.
Example input fields:
- `context`: `Atlas Phone is fast, but the screen scratches easily.`
- `entity`: `Atlas Phone`
- `entity_description`: `Smartphone`
- `matched_term`: `Atlas Phone`
- `language`: `en`
Expected response shape:
```json
{
  "sentiment": "mixed",
  "confidence": 0.74,
  "reasoning": "Predicted mixed with 0.74 probability for entity 'Atlas Phone'."
}
```
For exact matches, confidence is `1.0`. For nearest-neighbor matches, confidence is cosine similarity. For classifier fallback, confidence is the classifier probability.
## Sentiment labels
- `positive`
- `negative`
- `neutral`
- `mixed`
- `unclear`
The classifier is entity-specific. It classifies sentiment toward the supplied `entity` in the supplied `context`; it is not whole-document sentiment analysis.
## Code formatting
Notebook Python cells are formatted with Black's Jupyter support.
Format the notebook:
```bash
python -m black --ipynb aeo-sentiment-classification.ipynb
```
Check formatting without modifying files:
```bash
python -m black --check --ipynb aeo-sentiment-classification.ipynb
```
Run the formatter before committing notebook changes.
## Documentation
- See `DATA.md` for dataset schema and labeling guidance.
- See `MODEL.md` for model, evaluation, and classification details.
