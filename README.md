Crop Water Requirement Prediction

This is a machine learning project where I predicted how much water crops need based on features like temperature, humidity, rainfall, etc. It’s useful for anyone interested in agriculture or agri-tech.

Dataset

I used the Crop Water Requirement dataset from Kaggle:
https://www.kaggle.com/datasets/prateekkkumar/crop-water-requirement

The dataset includes different crops and environmental data. The target is water requirement in mm, ranging from 0 to around 3000.

What I did

- Cleaned the data and handled missing values
- Split features into categorical and numerical columns
- Scaled numerical features and one-hot encoded categorical ones
- Log-transformed the target because the water values were very skewed
- Trained a Linear Regression model using a pipeline
- Evaluated the model using R², RMSE, and a ±10% tolerance metric
- Plotted Actual vs Predicted to check performance

Results

R² Score: 0.915
RMSE: 1.17
Predictions within ±10% tolerance: 54.51%

The high R² shows that the model captures most of the patterns in the data. The ±10% metric is lower for very small values but overall the model works well.

Visualization

The notebook includes a scatter plot of Actual vs Predicted values. Most points lie close to a straight line from 0 to 3000, showing the model predicts accurately across the full range.

How to use it

1. Clone the repo:
git clone https://github.com/amoghawadhut452-prog/crop-water-requirement-prediction.git

2. Install dependencies:
pip install -r requirements.txt

3. Open crop_water_requirement.ipynb in Colab or VS Code
4. Run all cells

The trained model is saved as crop_water_requirement_model.pkl if you want to use it without retraining.

Files in the repo

- crop_water_requirement.ipynb — full notebook with preprocessing, training, and evaluation
- crop_water_requirement_model.pkl — trained Linear Regression model
- requirements.txt — Python dependencies
- dataset_link.txt — link to the Kaggle dataset

Final thoughts

This project was a great way to practice ML pipelines, handling skewed targets, and working with real data. The model performs well and is suitable as an intern-level project.

Author: Amogh Awadhut
