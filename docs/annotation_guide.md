# Sentiment Annotation Guidelines

## 1. Objective
Classify short customer reviews and comments into four mutually exclusive sentiment categories: **Positive**, **Negative**, **Neutral**, and **Mixed**.

---

## 2. Label Definitions & Examples

### Positive
* **Criteria:** The author expresses clear approval, satisfaction, excitement, or recommendation.
* **Include:** Explicit praise, star-rating mentions ("Five stars"), and positive emojis.
* **Examples:**
  * *"Battery lasts two days. Love it!"*
  * *"Five stars. Will buy again 😊"*

### Negative
* **Criteria:** The author expresses frustration, disappointment, defects, poor service, or sarcastic criticism.
* **Include:** Delivery complaints, broken features, and **sarcasm** where positive words are used to criticize.
* **Examples:**
  * *"Arrived late and the box was crushed."*
  * *"Oh great, another update that breaks everything. Fantastic."* *(Tagged Negative due to sarcastic intent)*

### Neutral
* **Criteria:** The text conveys factual information or asks a question without expressing positive or negative emotion.
* **Include:** Objective hardware/product specifications and general customer inquiries.
* **Examples:**
  * *"The phone has a 6.1-inch screen and 128GB storage."*
  * *"Does it come with a charger?"*

### Mixed
* **Criteria:** The review contains **both** a clear positive sentiment and a clear negative sentiment about different aspects of the experience.
* **Rule:** Do not average conflicting sentiments into `Neutral`; assign `Mixed`.
* **Examples:**
  * *"Great camera, but the battery barely lasts a day."*
  * *"Terrible service, though the food was delicious."*

---

## 3. Tie-Breaking Rules
1. **Surface Words vs. Context:** Always prioritize the speaker's true intent over literal keywords (crucial for sarcasm).
2. **Questions:** Unless a question is clearly rhetorical and hostile, classify standard product questions as `Neutral`.
