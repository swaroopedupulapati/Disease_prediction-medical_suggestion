# ⚕️ Personalized Medical Recommendation System

> This project is a machine learning-powered platform designed to assist users by predicting potential diseases based on their reported symptoms and providing personalized recommendations for precautions, medications, diet, and workouts. It uses a highly accurate **Support Vector Classifier (SVC)** and is deployed via a **Flask** web application.

## ✨ Features

  * **Disease Prediction:** Predicts one of **41 different diseases** based on a set of 132 symptoms using a trained ML model.
  * **High Accuracy:** The core model (SVC) achieved **100% accuracy** on the test set.
  * **Comprehensive Recommendations:** Provides detailed information upon prediction:
      * Disease Description
      * **Precautions** (4 steps)
      * **Medications**
      * **Recommended Diet**
      * **Suggested Workout/Lifestyle**
  * **Web Interface:** User-friendly web application built with **Flask** for submitting symptoms and receiving results.
  * **Multi-Model Evaluation:** Includes scripts to compare performance across multiple classic ML classifiers (Random Forest, SVC, Naive Bayes, etc.).

-----

## ⚙️ Technology Stack

| Category | Tool / Library | Purpose |
| :--- | :--- | :--- |
| **Machine Learning** | `scikit-learn` (`SVC`, `RandomForestClassifier`, etc.) | Training and evaluating disease prediction models. |
| **Data Processing** | `pandas`, `numpy` | Data loading, manipulation, and processing symptom vectors. |
| **Model Persistence** | `pickle` | Saving and loading the trained `SVC` model for deployment. |
| **Web Framework** | `Flask` | Serves the web application, handles user input, and displays recommendations. |
| **Frontend** | `HTML`, `CSS` (via `index.html`, etc.) | User interface for input and result presentation. |

-----

## 💻 Getting Started

### Prerequisites

You must have **Python 3.x** installed.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [YOUR_REPOSITORY_URL]
    cd medical-recommendation-system
    ```
2.  **Install the required libraries:**
    ```bash
    pip install pandas numpy scikit-learn Flask
    ```

### Data and Model Setup

This project requires a specific file structure to run the Flask application:

1.  **Place the Training Data:** Ensure your primary training dataset is available (e.g., `Training.csv`).
2.  **Database Files:** Create a `datasets/` folder and place all supporting CSV files inside it (as referenced in `app.py`):
      * `datasets/symtoms_df.csv`
      * `datasets/precautions_df.csv`
      * `datasets/workout_df.csv`
      * `datasets/description.csv`
      * `datasets/medications.csv`
      * `datasets/diets.csv`
3.  **Frontend Templates:** Create a `templates/` folder and place your HTML files (`index.html`, `about.html`, `contact.html`, `developer.html`, `blog.html`).

-----

## 🧠 Training & Model Generation

The training process is detailed in the IPython Notebook (`models.ipynb`):

1.  **Data Preprocessing:** The `Training.csv` file, containing 132 binary (0/1) symptom columns, is loaded.
2.  **Label Encoding:** The target column, `'prognosis'` (disease name), is converted into numerical labels using `LabelEncoder`.
3.  **Train-Test Split:** Data is split with a **70% training** and **30% testing** ratio (`test_size=0.3`).
4.  **Model Selection:** Multiple classifiers are evaluated (SVC, Random Forest, etc.), confirming **SVC** as the optimal model with **100% accuracy**.
5.  **Model Saving:** The trained **SVC model** is saved as **`svc.pkl`** using `pickle`. **This file must be in the root directory for `app.py` to load it.**

To re-train the model, execute the blocks in the notebook/script dedicated to training.

-----

## 🌐 Web Deployment (`app.py`)

The Flask application serves as the interactive frontend for the system.

### Prediction Flow

1.  **Input:** The user enters a comma-separated list of symptoms via the web form.
2.  **Preprocessing:** The input symptoms are converted into a **132-dimension binary vector** (`input_vector`), where `1` indicates the symptom is present.
3.  **Prediction:** This vector is fed to the loaded `svc.pkl` model via the `get_predicted_value` function.
4.  **Recommendation Retrieval:** The predicted disease name is used to query the various CSV database files (precautions, medications, etc.) via the `helper` function.
5.  **Output:** The disease name, description, and the full set of recommendations are passed to the `index.html` template for display.

### Running the App

1.  Ensure **`svc.pkl`** and the `datasets/` folder are correctly placed.
2.  Run the Flask application:
    ```bash
    python app.py
    ```
3.  Access the application at the local host URL (typically `http://127.0.0.1:5000/`) and enter your symptoms.

-----

## 🤝 Contribution

We welcome contributions\! Please feel free to open issues or submit pull requests for:

  * Adding new models or using deep learning for improved accuracy.
  * Enhancing the web interface and user experience.
  * Expanding the recommendation database (diets, workouts, etc.).
