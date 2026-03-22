# ArvyaX ML Assignment — Human-Aware Decision System

## Overview

This project builds an intelligent system that goes beyond prediction.
It understands human emotional states from messy real-world inputs and recommends meaningful actions with appropriate timing.

The system follows a three-stage pipeline:

**Understand → Predict → Decide**

---

## Approach

### 1. Emotional Understanding

We use a **hybrid feature approach**:

* **Text Features**: Extracted from `journal_text` using TF-IDF
* **Metadata Features**: Includes sleep, stress, energy, time of day, and previous mood

This combination allows the system to handle both:

* noisy human text
* structured contextual signals

---

### 2. Intensity Prediction

Intensity is treated as a **regression problem (1–5 scale)**.

Why regression?

* Emotional intensity is continuous in nature
* Captures subtle variations better than classification

Model used:

* Random Forest Regressor

---

### 3. Decision Engine (Core)

A rule-based decision system determines:

* **What to do** (e.g., breathing, journaling, deep work)
* **When to do it** (now, within 15 min, later today, etc.)

This layer uses:

* predicted emotion
* intensity
* stress level
* energy level
* time of day

The decision system is designed to mimic practical human reasoning.

---

### 4. Uncertainty Handling

The system outputs:

* **confidence score (0–1)**
* **uncertain_flag (0/1)**

If model confidence is low (< 0.5), predictions are marked as uncertain.
This prevents overconfident recommendations.

---

## Feature Engineering

* Text cleaned (lowercasing, noise removal)
* TF-IDF vectorization (max_features=300)
* Categorical encoding using LabelEncoder
* Numerical features used directly (sleep, stress, energy, duration)

---

## Model Choices

| Task                 | Model                   |
| -------------------- | ----------------------- |
| Emotion Prediction   | Logistic Regression     |
| Intensity Prediction | Random Forest Regressor |

Reason:

* Lightweight and fast
* Works well with small datasets
* Suitable for edge deployment

---

## Ablation Study

| Model Type      | Observation                                              |
| --------------- | -------------------------------------------------------- |
| Text-only       | Struggles with vague or short inputs                     |
| Text + Metadata | Better understanding using context (stress, sleep, etc.) |

Conclusion:

> Metadata significantly improves performance in real-world noisy scenarios.

---

## How to Run

1. Install dependencies:

```
pip install pandas scikit-learn openpyxl
```

2. Place data files in `data/` folder:

* train.xlsx
* test.xlsx

3. Run training:

```
python train.py
```

4. Generate predictions:

```
python predict.py
```

5. Output file:

```
predictions.csv
```

---

## Output Format

The system generates:

* id
* predicted_state
* predicted_intensity
* confidence
* uncertain_flag
* what_to_do
* when_to_do

---

## Key Strengths

* Handles messy, short, and noisy text
* Combines text + contextual signals
* Includes decision-making layer (not just prediction)
* Aware of uncertainty
* Designed for real-world usage

---

## Future Improvements

* Use advanced embeddings (BERT or local SLM)
* Learn decision policy using reinforcement learning
* Personalization using user history
* Better handling of extremely short inputs

---

## Conclusion

This system is not just a model.
It is a step toward building AI that understands humans and guides them meaningfully.
