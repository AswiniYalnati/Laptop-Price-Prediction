# 💻 Laptop Price Prediction

A Machine Learning project that predicts the estimated price of a laptop based on its technical specifications such as brand, laptop type, RAM, weight, touchscreen, IPS display, screen size, screen resolution, CPU, GPU, storage, and operating system.

The trained model is integrated into a **Streamlit web application**, allowing users to enter laptop specifications and obtain a predicted price.

---

## 📌 Project Overview

Laptop prices vary depending on several hardware and software specifications. This project uses Machine Learning to identify the relationship between these specifications and laptop prices.

The project covers the complete Machine Learning workflow:

**Data Collection → Data Preprocessing → Exploratory Data Analysis → Feature Engineering → Model Training → Model Evaluation → Model Saving → Streamlit Deployment**

---

## 🎯 Objective

The main objective of this project is to build a Machine Learning regression model that can estimate the price of a laptop based on its specifications.

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

### Deployment / Web Application

* Streamlit

### Other Tools

* Jupyter Notebook
* Pickle

---

## 📊 Dataset

The project uses a laptop specifications dataset containing information such as:

* Company
* Laptop Type
* RAM
* Weight
* Screen Resolution
* Screen Size
* CPU
* GPU
* Operating System
* Memory/Storage
* Price

The dataset is stored in:

```text
laptop_data.csv
```

---

## ⚙️ Data Preprocessing

Several preprocessing and feature-engineering techniques were performed on the dataset.

### 🔹 RAM

The `Ram` column was cleaned by removing the `GB` unit and converting the values into numerical form.

Example:

```text
8GB → 8
16GB → 16
```

### 🔹 Weight

The `Weight` column was converted into numerical values by removing the `kg` unit.

Example:

```text
2.5kg → 2.5
```

### 🔹 CPU Brand

The CPU information was processed to extract the CPU brand.

Example:

```text
Intel Core i5 → Intel
AMD Ryzen 5 → AMD
```

### 🔹 GPU Brand

The GPU information was processed similarly to extract the GPU brand.

### 🔹 Screen Resolution

The screen resolution was separated into horizontal and vertical resolutions.

Example:

```text
1920x1080

X Resolution = 1920
Y Resolution = 1080
```

### 🔹 PPI Feature

A new **Pixels Per Inch (PPI)** feature was created using screen resolution and screen size.

PPI provides information about the pixel density of the laptop display.

### 🔹 Storage

The `Memory` column was processed to separate different storage types.

For example:

```text
1TB HDD + 256GB SSD
```

is transformed into:

```text
HDD = 1000 GB
SSD = 256 GB
```

Separate features were created for:

* HDD
* SSD
* Hybrid
* Flash Storage

### 🔹 Touchscreen and IPS Display

These categorical features were converted into binary values:

```text
Yes → 1
No  → 0
```

---

## 🤖 Machine Learning

The project uses a Machine Learning regression approach to predict laptop prices.

Categorical features are transformed into numerical representations using preprocessing techniques such as **One-Hot Encoding**.

The preprocessing and prediction model are combined into a Machine Learning pipeline.

The trained pipeline is saved as:

```text
pipe.pkl
```

---

## 📈 Model Evaluation

The trained model is evaluated using regression metrics such as:

* R² Score
* Mean Absolute Error (MAE)

These metrics help measure how accurately the model predicts laptop prices.

---

## 🌐 Streamlit Web Application

The trained model is deployed using **Streamlit**.

The application provides an interactive interface where users can select or enter laptop specifications.

### Input Features

Users can provide:

* Brand
* Laptop Type
* RAM
* Weight
* Touchscreen
* IPS Display
* Screen Size
* Screen Resolution
* CPU Brand
* HDD
* SSD
* GPU Brand
* Operating System

After clicking:

```text
Predict Price
```

the application processes the inputs and displays the estimated laptop price.

---

## 🔄 Application Workflow

```text
User enters laptop specifications
              ↓
       Input preprocessing
              ↓
       Feature engineering
              ↓
      Saved ML pipeline
              ↓
        Model prediction
              ↓
     Convert prediction value
              ↓
      Display estimated price
```

---

## 📁 Project Structure

```text
Laptop-Price-Prediction/
│
├── Laptop_Price_Prediction.ipynb
├── app.py
├── laptop_data.csv
├── pipe.pkl
├── df.pkl
└── README.md
```

### File Description

| File                            | Description                                                                      |
| ------------------------------- | -------------------------------------------------------------------------------- |
| `Laptop_Price_Prediction.ipynb` | Data analysis, preprocessing, feature engineering, model training and evaluation |
| `app.py`                        | Streamlit application for laptop price prediction                                |
| `laptop_data.csv`               | Dataset used for the project                                                     |
| `pipe.pkl`                      | Saved Machine Learning pipeline                                                  |
| `df.pkl`                        | Saved DataFrame used by the Streamlit application                                |
| `README.md`                     | Project documentation                                                            |

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-github-repository-link>
```

### 2. Navigate to the Project Folder

```bash
cd Laptop-Price-Prediction
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn streamlit
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

### 5. Open the Application

After running the command, Streamlit will provide a local URL, usually:

```text
http://localhost:8501
```

Open it in your browser to use the application.

---

## 🖥️ Application

The Streamlit application provides an easy-to-use interface for entering laptop specifications and predicting the estimated price.

### Example

```text
Brand: Dell
Type: Notebook
RAM: 16 GB
Weight: 2.0 kg
Touchscreen: No
IPS Display: Yes
Screen Size: 15.6 inches
Resolution: 1920x1080
CPU: Intel
HDD: 0 GB
SSD: 512 GB
GPU: Nvidia
OS: Windows
```

The application then generates the estimated laptop price.

---

## ✨ Key Features

* 📊 Exploratory Data Analysis
* 🧹 Data Cleaning
* 🔧 Feature Engineering
* 🖥️ PPI Calculation
* 💾 HDD/SSD Storage Extraction
* 🔢 Categorical Feature Encoding
* 🤖 Machine Learning Regression
* 📈 Model Evaluation
* 💻 Interactive Streamlit Interface
* 📦 Saved Machine Learning Pipeline

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

* Data preprocessing
* Exploratory Data Analysis
* Feature engineering
* Regression models
* Model evaluation
* Scikit-learn pipelines
* Model serialization using Pickle
* Streamlit application development
* Deploying a Machine Learning model as an interactive application

---

## 🔮 Future Improvements

Possible improvements include:

* Adding more laptop specifications
* Testing additional regression algorithms
* Hyperparameter tuning
* Improving model performance
* Adding data visualizations to the application
* Adding model explainability
* Deploying the application online
