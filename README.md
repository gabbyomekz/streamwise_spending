# 🎬 Predicting Customer Spending Behaviour in Streaming Services

This project explores how **Machine Learning** and **Deep Learning** can predict **customer spending behavior** for streaming services such as Netflix, Hulu, and Disney+. By analyzing various user and service-related factors, we aim to understand **which features influence spending** and how accurately models can forecast it.

---

## 📊 Dataset

**Source:** [Streaming Service Dataset](https://www.kaggle.com/datasets/akashanandt/streaming-service-data)

* Contains data on users’ streaming habits and subscription preferences.
* Includes both **categorical** (e.g., Gender, Region, Payment_Method) and **numerical** (e.g., Age, Subscription_Length, Support_Tickets_Raised, Satisfaction_Score, Discount_Offered, Last_Activity) variables.
* Target variable: **Customer Spending** (`Monthly_Spend`).

---

## 🎯 Project Goal

The goal is to:

* Identify the key factors influencing customer spending on streaming platforms.
* Build and compare multiple **regression models** (traditional ML + ANN).
* Evaluate model performance and discuss insights for business decision-making.

---

## ⚙️ Methodology

### 1. Data Loading & Exploration

* Loaded the dataset into pandas DataFrame.
* Performed exploratory data analysis (EDA) to:

  * Understand data shape, columns, and missing values.
  * Visualize distributions of spending and key demographic features.
  * Identify correlations between numeric variables.

### 2. Data Preprocessing

* Handled **missing values** and outliers.
* Encoded categorical variables using **LabelEncoder / OneHotEncoder**.
* Standardized numerical variables using **StandardScaler**.
* Split dataset into **training** and **testing** subsets for model evaluation.

### 3. Model Development

#### 🔹 Traditional Machine Learning Models

Trained and evaluated the following supervised regression models:

* **Linear Regression**
* **Decision Tree Regressor**
* **Random Forest Regressor**
* **Gradient Boosting Regressor**
* **Support Vector Regressor**

Each model was tested with:

* **Only numerical features**
* **Both numerical and categorical features**

#### 🔹 Deep Learning Model

Developed a **feedforward Artificial Neural Network (ANN)** using TensorFlow/Keras:

* Input layer based on feature count (both numerical and categorical features).
* 1 hidden layer (64 units) with ReLU activation.
* Dropout layer (0.2) to prevent overfitting.
* Output layer with a single neuron (for regression output).
* Optimizer: `adam`
* Loss: `mean_squared_error`

---

## 📈 Model Evaluation

**Metrics Used:**

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score (Coefficient of Determination)

**Key Observations:**

* Multiple Linear Regression (numerical features only) achieved the best performance with high R².
* Closely followed by Muiltiple Linear Regression (both numerical and categorical features)
* Then ANN, and Gradient Boosting (both numerical and categorical features), in that order
* Spending behavior is most strongly influenced by **Satisfaction_Score**, then **subscription_Length**, and **Discount_Offered** respectively.

---

## 💡 Insights & Business Implications

* Premium subscribers with good review (Satisfaction_Score) show **significantly higher spending**.
* Subscription plan and region contribute meaningfully to pricing strategy.
* The model can be used to **predict customer lifetime value (CLV)** or to **optimize marketing spend**.

---

## 🚀 How to Run

### Clone the Repository

```bash
git clone https://github.com/gabbyomekz/streamwise_spending.git
cd streamwise_spending
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Jupyter Notebook

```bash
jupyter notebook streaming_spending_behaviour.ipynb
```

---

## 🧠 Tech Stack

* **Programming Language:** Python
* **Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn, tensorflow, keras
* **Models Used:** Regression Models & Artificial Neural Network

---

## 📊 Results
Showing results for the top 3 most performing models among the many tested

| Model                                      |  MAE   | RMSE   | R² Score |
| :----------------------------------------- | :--:   | :--:   | :------: |
| Multiple Linear Regression (num)           | 1.4040 | 3.2534 |   0.8829 |
| Multiple Linear Regression (num & cat)     | 1.4211 | 3.2580 |   0.8826 |
| Artificial Neural Network (num & cat)      | 1.4586 | 3.2636 |   0.8822 |


---

## 🧩 Future Improvements

* Perform hyperparameter tuning on ANN (e.g., hidden layers, learning rate, etc).
* Expand the ANN architecture with dropout and regularization.
* Deploy the model as a **Streamlit or Flask web app** for real-time prediction.

---

## 👨‍💻 Author

Developed by [Gabriel Omeke]
📧 Contact: [gabrielomeke92@gmail.com](mailto:gabrielomeke92@gmail.com)
🔗 GitHub: [github.com/gabbyomekz](https://github.com/gabbyomekz)

---

## 🏁 License

This project is released under the **MIT License**.
You are free to use, modify, and distribute it with proper attribution.

