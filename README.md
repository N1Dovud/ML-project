# Honey Bee Winter Mortality Prediction

Machine Learning coursework project to predict winter mortality rates in honey bee colonies using a dataset from a scientific study. Includes data preprocessing, exploratory analysis, model training (Linear Regression, Random Forest, Gradient Boosting), and a Streamlit web interface.

## Project Structure

```
├── app.py                          # Streamlit app entry point
├── pages/
│   ├── Data_Exploration.py         # EDA: distributions, correlations, missing values
│   ├── Preprocessing.py            # Preprocessed dataset overview and statistics
│   ├── ModelTraining.py            # Load and evaluate trained models
│   ├── Model_Evaluation.py         # Metrics, predicted vs actual, residual plots
│   └── predict.py                  # Make predictions with user inputs
├── data/
│   └── 883eax2-sup-0002.xlsx      # Raw dataset (source: scientific publication)
├── model.ipynb                     # Jupyter notebook: full pipeline from EDA to modeling
├── requirements.txt                # Python dependencies
├── *.pkl / *.npy                   # Saved models, preprocessor, and processed arrays
└── README.md
```

## Getting Started

```bash
# Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # macOS / Linux

# Install dependencies
pip install -r requirements.txt

# Launch the Streamlit app
streamlit run app.py
```

## Dataset

The dataset (`data/883eax2-sup-0002.xlsx`) is sourced from supporting information of a published study on honey bee colony winter mortality. It contains features such as:

- **Ordinal:** Age, Beekeeping experience, Bee population size, Apiary size, etc.
- **Binary:** Qualification, Training, Varroa mites, Queen problems, diseases, etc.
- **Categorical:** Activity type, Country, Bee breed, Management practice, etc.
- **Target:** `Winter_mortality` — continuous mortality rate

## Models Trained

| Model                | File                    |
|----------------------|-------------------------|
| Linear Regression    | `lr_model.pkl`          |
| Random Forest        | `rf_best_model.pkl`     |
| Gradient Boosting    | `gb_best_model.pkl` / `best_model.pkl` |

All models are evaluated on held-out validation and test sets using RMSE, MAE, and R².

## Usage

- **Explore data:** Open the app → *Data Exploration* page
- **View preprocessed data:** *Preprocessing* page
- **Compare models:** *ModelTraining* or *Model_Evaluation* pages
- **Make predictions:** *Predict Winter Mortality* page — fill in feature values and get a prediction from the best model

To re-run the full pipeline from scratch, execute the cells in `model.ipynb`.

## Requirements

Python 3.8+ and packages listed in `requirements.txt` (pandas, numpy, scikit-learn, streamlit, xgboost, lightgbm, catboost, plotly, etc.).
