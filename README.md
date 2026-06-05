# Phishing Email Detector

A phishing email detection system built with a fine-tuned DistilBERT model.

---

## File Structure

```
Datasets/
├── finetune_distilbert_sample.ipynb   # DistilBERT fine-tuning notebook
├── datasets.ipynb                     # Dataset preparation
│
├── hazir_egitim.csv                   # Training set
├── hazir_test_ceas.csv                # Test set — CEAS
├── hazir_test_ling.csv                # Test set — Ling
├── hazir_test_spam.csv                # Test set — SpamAssassin
│
├── CEAS_08.csv                        # Raw dataset
├── Enron.csv                          # Raw dataset
├── Ling.csv                           # Raw dataset
├── Nazario.csv                        # Raw dataset
├── Nigerian_Fraud.csv                 # Raw dataset
├── SpamAssasin.csv                    # Raw dataset
└── phishing_email.csv                 # Raw dataset
```

> 📦 **Dataset Source:** [Kaggle — Phishing Email Dataset](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset)

---

## Model: phishing_distilbert

🤗 **Hugging Face:** [susinyusuf/phising_distilbert](https://huggingface.co/susinyusuf/phising_distilbert)

Fine-tuned on `hazir_egitim.csv` using `finetune_distilbert_sample.ipynb`.

- **Architecture:** DistilBERT (binary classification)
- **Output:** LABEL_0 (ham) / LABEL_1 (phishing)
- **Language:** English only

### Test Results

| Dataset | Phishing Recall | False Positive (Ham) |
|---|---|---|
| CEAS | 100% | 7.5% |
| Ling | 99.5% | 1.0% |
| SpamAssassin | 100% | 17.5% |

---

## Setup

```bash
pip install transformers torch
```

### Download the model

```python
from huggingface_hub import snapshot_download
snapshot_download(repo_id="susinyusuf/phising_distilbert", local_dir="./phishing_distilbert")
```

### Run inference

```python
from transformers import pipeline

classifier = pipeline("text-classification", model="./phishing_distilbert", tokenizer="./phishing_distilbert")

classifier("URGENT: Your account will be suspended. Verify now.")
# → [{'label': 'LABEL_1', 'score': 0.99}]  (phishing)

classifier("Hi team, meeting is moved to 3pm.")
# → [{'label': 'LABEL_0', 'score': 0.99}]  (ham)
```

---

## Notes

- Model is designed for **English emails only**
