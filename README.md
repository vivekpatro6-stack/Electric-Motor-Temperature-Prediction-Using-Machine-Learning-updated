# Motor Dashboard ⚙️

A full-stack machine learning web application built with Flask for predicting electric motor performance metrics (specifically the PM - Permanent Magnet temperature) based on various sensor measurements.

## Project Structure

The project has been structured according to best practices:

```text
motor project/
├── app.py                   # Main Flask backend application
├── data/                    # Directory for storing large datasets (e.g., measures_v2.csv)
├── models/                  # Stored machine learning models and scalers
│   ├── model.save           # Pickled DecisionTreeRegressor model
│   └── transform.save       # Pickled MinMaxScaler
├── requirements.txt         # Python dependencies needed to run the project
├── scripts/                 
│   └── train_model.py       # ML Training code for generating synthetic data and training
├── static/                  # For CSS, JS, and image assets
│   ├── css/
│   └── js/
└── templates/               # For HTML templates
    ├── Sensorpredict.html   # Main prediction dashboard UI
    └── manualpredict.html   # Alternative input form structure
```

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   cd "motor project"
   ```

2. **Create a virtual environment (Recommended):**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Running the Application

1. **Generate the model (if `models/model.save` is missing):**
   This script generates synthetic sensor data, trains a Decision Tree Regressor, and saves the model artifacts.
   ```bash
   python scripts/train_model.py
   ```

2. **Run the Flask Web Server:**
   ```bash
   python app.py
   ```

3. **Access the Application:**
   Open your browser and navigate to: `http://127.0.0.1:5000/`

## Understanding the Features

The model uses 7 inputs to predict the **Rotor Temperature (PM)**:
- **Ambient**: Ambient temperature
- **Coolant**: Coolant temperature
- **u_d**: Voltage d-component
- **u_q**: Voltage q-component
- **Motor Speed**: Speed in RPM
- **i_d**: Current d-component
- **i_q**: Current q-component

## Technologies Used

* **Backend**: Python 3.x, Flask
* **Machine Learning**: Scikit-learn, Pandas, NumPy
* **Frontend**: HTML5, Vanilla CSS, JavaScript
