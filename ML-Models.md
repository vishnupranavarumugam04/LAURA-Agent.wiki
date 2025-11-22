Machine Learning Models Used in LAURA

📊 1. Productivity Prediction Model

* Type: Regression

  * Input features:

  * Sleep hours

  * Stress score

  * Focus hours

  * Previous productivity

* Output: Productivity score (0–100)

Used for:

* Daily dashboard metrics

* Personalized suggestions

📊 2. Task Success Prediction Model

* Type: Classification

  * Input features:

  * Task category

  * Duration

  * Priority

  * User behavior patterns

* Output: Probability of successful completion

Used in:

* Scheduler

* AI task recommendations

🛠 Training

Training occurs in train_models.py, using:

  * scikit-learn models

  * MinMax scalers

  * Metadata stored in JSON

All pre-trained models are located inside:

/models/