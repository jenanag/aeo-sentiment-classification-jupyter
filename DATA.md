# Data Documentation
## Dataset
The project uses a CSV file of labeled entity/context sentiment examples.
Current sample file:
- `sample_data.csv`
## Schema
| Column | Type | Required | Description |
| --- | --- | --- | --- |
| `context` | string | Yes | Text containing the entity mention and sentiment evidence. |
| `entity` | string | Yes | Confirmed entity to classify sentiment toward. |
| `entity_description` | string | No | Optional disambiguating description of the entity. |
| `matched_term` | string | No | Mention text found in `context`; when provided, it should appear in `context`. |
| `language` | string | Yes | Lowercase ISO-639-1-style two-letter language code, for example `en`. |
| `sentiment` | string | Yes | One of `positive`, `negative`, `neutral`, `mixed`, or `unclear`. |
| `reasoning` | string | No | Human explanation for the label. |
Example:
```csv
context,entity,entity_description,matched_term,language,sentiment,reasoning
Atlas Phone is fast, but the screen scratches easily.,Atlas Phone,Smartphone,Atlas Phone,en,mixed,Positive speed and negative durability.
```
## Label definitions
| Label | Meaning |
| --- | --- |
| `positive` | The context expresses approval, praise, satisfaction, recommendation, or benefit toward the entity. |
| `negative` | The context expresses criticism, complaint, dissatisfaction, failure, or harm related to the entity. |
| `neutral` | The context states factual information about the entity without positive or negative judgment. |
| `mixed` | The context contains both positive and negative sentiment toward the same entity. |
| `unclear` | The context mentions the entity but lacks enough evidence to assign sentiment, or the sentiment target is ambiguous. |
## Labeling guidelines
- Label sentiment toward the supplied `entity`, not the whole sentence or document.
- Use `neutral` for factual statements with enough entity context but no opinion.
- Use `unclear` when the entity is only mentioned, sentiment evidence is missing, or the target of sentiment is not clear.
- Use `mixed` only when positive and negative evidence both apply to the target entity.
- Keep `matched_term` as the exact text span that appears in `context` when possible.
- Keep private or sensitive user data out of training examples.
## Updating the dataset
1. Add or edit rows in `sample_data.csv`.
2. Validate that required fields are present.
3. Confirm labels match the supported label set.
4. Re-run the notebook to retrain and evaluate the classifier.
5. Re-test representative entity/context pairs.

Dataset rows affect three runtime behaviors:
- Exact labeled example lookup.
- Nearest-neighbor labeled example matching.
- Logistic-regression classifier training.

Use realistic, diverse examples. Avoid adding many templated rows that only differ by entity name because nearest-neighbor matching can overfit to repetitive wording.
