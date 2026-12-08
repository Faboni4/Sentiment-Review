# Customer Review Sentiment Analysis Dataset

## Project Overview
A curated sentiment classification dataset of consumer product and service reviews annotated in **Label Studio**. Rather than relying only on straightforward positive/negative text, this dataset intentionally captures real-world linguistic nuances—including **sarcasm, mixed feedback, product questions, factual descriptions, and emojis**—to demonstrate high-precision annotation guidelines.

* **Annotation Tool:** Label Studio
* **Task Type:** Multi-Class Text Classification (Sentiment Analysis)
* **Export Format:** CSV
* **Label Classes:** `Positive`, `Negative`, `Neutral`, `Mixed`

---

## Annotation Preview
![Label Studio Sentiment Preview](examples/Sentiment Review - Screenshot .png)

---

## Sentiment Label Schema

| Sentiment Label | Definition | Dataset Example |
| :--- | :--- | :--- |
| **`Positive`** | Expresses clear satisfaction, praise, or intent to repurchase (including positive emojis). | *"Battery lasts two days. Love it!"* |
| **`Negative`** | Expresses dissatisfaction, complaints, product/delivery issues, or **negative sarcasm**. | *"Oh great, another update that breaks everything. Fantastic."* |
| **`Neutral`** | Purely objective product specifications or general inquiries with no emotional valence. | *"Does it come with a charger?"* |
| **`Mixed`** | Contains both explicit praise and explicit criticism within the same review. | *"Great camera, but the battery barely lasts a day."* |

---

## Key Annotation Guidelines & Edge Cases
Full labeling standards are documented in [`docs/annotation_guide.md`](docs/annotation_guide.md). Key rules applied during annotation:
* **Sarcasm Detection:** Labeled by *underlying intent* rather than surface words (e.g., *"Oh great... Fantastic"* regarding a broken update is tagged `Negative`, not `Positive`).
* **Mixed vs. Neutral:** Reviews balancing contrasting opinions (*"Terrible service, though the food was delicious"*) are separated into `Mixed` rather than averaged out as `Neutral`.
* **Questions & Specs:** Factual descriptions (*"6.1-inch screen"*) and pre-purchase questions (*"Does it come with a charger?"*) are strictly tagged `Neutral`.
* **Emojis as Sentiment Signals:** Emojis (e.g., `😊`) are evaluated alongside text to confirm emotional tone.

---

## Repository Structure
* `data/sentiment_annotations.csv` — Annotated dataset exported from Label Studio with task metadata and lead times.
* `docs/annotation_guide.md` — Complete annotation guidelines, decision rules, and edge-case examples.
* `examples/preview.png` — Visual screenshot of the labeling interface in Label Studio.
