# 🍽️ Food Nutrition Estimator

> **AI-Powered Calorie Prediction from Food Ingredients**  
> A machine learning project that predicts nutritional content using ensemble learning techniques.

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Features](#-features)
- [Demo](#-demo)
- [Installation](#-installation)
- [Usage](#-usage)
- [Model Performance](#-model-performance)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

**Food Nutrition Estimator** is an intelligent web application that predicts calorie content from basic food ingredients using Machine Learning. Built with Python and deployed using Streamlit, this project demonstrates practical applications of regression algorithms in nutritional science.

### Why This Project?
- 🏋️ **Health & Fitness**: Help users track their calorie intake
- 🧠 **ML Education**: Showcase regression techniques in real-world scenarios
- 📊 **Data Science**: End-to-end ML pipeline from data generation to deployment

---

## ✨ Features

### 🔮 Smart Prediction
- **Real-time calorie estimation** from 30+ ingredients
- **Interactive ingredient selection** with categorization
- **Quick recipe presets** (Protein Bowl, Salad, Pasta)

### 📊 Data Visualization
- **Pie charts** showing calorie distribution
- **Bar graphs** for ingredient comparison
- **Interactive filters** and search functionality

### 💾 Export & Analysis
- Download nutrition reports as CSV
- Detailed ingredient breakdown
- Calories per 100g calculation

### 🎨 Modern UI
- Gradient design with purple/blue theme
- Responsive layout for all devices
- Intuitive user experience

---

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Step 1: Clone Repository
```bash
git clone https://github.com/abhigyabs2/Food-Nutrition-Estimator.git
cd Food Nutrition Estimator
```

### Step 2: Create Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 3: Generate Dataset & Train Model
```bash
# Generate synthetic food data
python create_dataset.py

# Train the ML model
python train_model.py
# OR use Jupyter Notebook
jupyter notebook nutrition_model.ipynb
```

### Step 4: Run Application
```bash
streamlit food.py
```

The app will open in your browser at `http://localhost:8501`

---

## 💻 Usage

### Quick Start
1. **Select Ingredients**: Choose from 30 common ingredients grouped by category
2. **Enter Amounts**: Input ingredient quantities in grams
3. **View Results**: Get instant calorie predictions with visual breakdowns
4. **Download Report**: Export your nutrition data as CSV

### Example Recipe
```python
Chicken Breast: 150g
Rice: 100g
Broccoli: 80g
Olive Oil: 10g
-------------------
Total Calories: ~450 kcal
```

### API Usage (Python)
```python
import joblib
import numpy as np

# Load model
model = joblib.load('nutrition_model.pkl')
scaler = joblib.load('scaler.pkl')

# Prepare ingredients (in grams)
ingredients = {
    'chicken_breast': 150,
    'rice': 100,
    'broccoli': 80,
    'olive_oil': 10
}

# Predict
features = [ingredients.get(ing, 0) for ing in ingredient_list]
features_scaled = scaler.transform(np.array(features).reshape(1, -1))
calories = model.predict(features_scaled)[0]

print(f"Predicted Calories: {calories:.0f} kcal")
```

---

## 📈 Model Performance

### Dataset Statistics
- **Total Samples**: 500 food recipes
- **Features**: 30 ingredients (amounts in grams)
- **Target**: Total calories (kcal)

### Models Compared
| Model | MAE (calories) | RMSE (calories) | R² Score |
|-------|----------------|-----------------|----------|
| Linear Regression | 12.45 | 18.32 | 0.9823 |
| Ridge Regression | 12.38 | 18.21 | 0.9825 |
| **Lasso Regression** | **11.92** | **17.84** | **0.9831** |
| Random Forest | 13.15 | 19.05 | 0.9812 |
| Gradient Boosting | 12.87 | 18.76 | 0.9818 |

### Best Model: **Lasso Regression**
- ✅ **98.3% accuracy** (R² Score)
- ✅ Average error of only **~12 calories**
- ✅ Robust to overfitting with L1 regularization

---

## 🛠️ Tech Stack

### Machine Learning
- **Scikit-learn**: Model training and evaluation
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations

### Web Application
- **Streamlit**: Interactive web interface
- **Plotly**: Data visualization and charts

### Development Tools
- **Jupyter Notebook**: Exploratory data analysis
- **Joblib**: Model serialization
- **Python 3.8+**: Core programming language

---

## 📁 Project Structure

```
food-nutrition-estimator/
│
├── app.py                      # Streamlit web application
├── create_dataset.py           # Dataset generation script
├── train_model.py             # Quick model training script
├── nutrition_model.ipynb      # Detailed training notebook
│
├── nutrition_model.pkl        # Trained ML model
├── scaler.pkl                 # Feature scaler
├── ingredients.json           # Ingredient list
├── food_nutrition_data.csv    # Generated dataset
│
├── README.md                  # Project documentation
└── LICENSE                    # MIT License
```

---

## 🔮 Future Enhancements

### Planned Features
- [ ] **Macronutrient Prediction**: Add protein, carbs, and fat estimation
- [ ] **Recipe Database**: Integration with real food databases (USDA, OpenFoodFacts)
- [ ] **User Authentication**: Save favorite recipes and history
- [ ] **Mobile App**: React Native or Flutter implementation
- [ ] **Image Recognition**: Upload food photos for automatic detection
- [ ] **Meal Planning**: Weekly meal plan generator
- [ ] **API Endpoint**: RESTful API for third-party integration
- [ ] **Multi-language Support**: I18n for global users

### Advanced ML Features
- [ ] Deep Learning models (Neural Networks)
- [ ] Cooking method impact analysis
- [ ] Portion size recommendations
- [ ] Nutritional deficiency alerts

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create your feature branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

### Contribution Guidelines
- Follow PEP 8 style guide
- Add unit tests for new features
- Update documentation accordingly
- Keep code clean and commented

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- Inspired by nutritional science and ML applications
- Built as part of **#30DaysOfProjects** challenge
- Thanks to the open-source community

---


ields.io/github/followers/yourusername?style=social)](https://github.com/yourusername)

</div>
