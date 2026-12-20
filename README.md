# 🚀 AeroSentinel AI
### Intelligent UAV Engine Digital Twin & Predictive Maintenance System

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--Learn-orange)
![3D Visualization](https://img.shields.io/badge/3D-Three.js-black?logo=threedotjs)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow?logo=javascript)
![Domain](https://img.shields.io/badge/Domain-Aerospace%20AI-red)

**AeroSentinel AI** is an intelligent UAV engine monitoring and predictive maintenance platform that combines 3D Digital Twin technology, physics-informed simulation, and Machine Learning to analyze engine health, identify potential faults, and estimate Remaining Useful Life (RUL).

The platform is designed around MALE (Medium-Altitude Long-Endurance) UAV aero piston engine simulation, providing an interactive environment for understanding engine performance and predictive maintenance.

## 🌟 Key Features

### 1. Interactive 3D Digital Twin
- Interactive 3D engine visualization using Three.js.
- Engine component inspection and exploded-view visualization.
- Dynamic thermal visualization of engine components.
- Rotating propeller simulation.
- Interactive telemetry dashboard.

### 2. AI-Based Predictive Maintenance
- Machine Learning-based engine fault classification.
- Remaining Useful Life (RUL) estimation.
- Random Forest classification and regression.
- Isolation Forest-based anomaly detection.
- Identification of overheating, oil leakage, and misfire conditions.

### 3. Physics-Informed Engine Simulation
- Synthetic UAV engine telemetry generation.
- Multi-cylinder temperature monitoring.
- Simulated flight missions and engine operating conditions.
- Thermal inertia and correlated sensor noise.
- Sensor glitch simulation.

### 4. Advanced Feature Engineering
- Brake Specific Fuel Consumption (BSFC).
- Oil viscosity ratio.
- Cylinder Head Temperature (CHT) spread.
- Exhaust Gas Temperature (EGT) spread.
- Rolling sensor trends.
- Sensor denoising and preprocessing.

### 5. Flight-Level Model Validation
- GroupKFold cross-validation for fault classification.
- Flight-based train/test separation for anomaly detection.
- Feature importance analysis.

## 🧠 System Architecture

```text
       UAV ENGINE TELEMETRY
                 |
                 v
     PHYSICS-BASED DATA GENERATOR
                 |
                 v
       FEATURE ENGINEERING
       - Sensor Denoising
       - BSFC Calculation
       - Temperature Analysis
                 |
                 v
         MACHINE LEARNING
          /            \
         v              v
   FAULT DETECTION    RUL ESTIMATION
         \              /
          v            v
       ENGINE HEALTH ANALYSIS
                 |
                 v
       3D DIGITAL TWIN DASHBOARD
                 |
                 v
       INTERACTIVE VISUALIZATION
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend processing and simulation |
| NumPy | Numerical computation |
| Pandas | Data processing |
| Scikit-learn | Machine Learning |
| SciPy | Signal processing |
| JavaScript | Dashboard functionality |
| Three.js | 3D engine visualization |
| HTML5 & CSS3 | Dashboard interface |
| Pickle | Trained model serialization |

## 📂 Project Structure

```text
AeroSentinel-AI/
│
├── index.html
├── style.css
├── app.js
│
├── engine_data_generator.py
├── feature_engineering.py
├── 02_train_uav_models.py
├── anomaly_detector.py
│
├── uav_engine_dataset.csv
├── uav_engine_features.csv
├── uav_engine_anomaly_results.csv
│
├── uav_fault_classifier.pkl
├── uav_rul_regressor.pkl
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/AeroSentinel-AI.git

cd AeroSentinel-AI
```

### Step 2: Install dependencies

```bash
pip install numpy pandas scipy scikit-learn
```

### Step 3: Generate engine telemetry

```bash
python engine_data_generator.py
```

### Step 4: Perform feature engineering

```bash
python feature_engineering.py
```

### Step 5: Train Machine Learning models

```bash
python 02_train_uav_models.py
```

### Step 6: Run anomaly detection

```bash
python anomaly_detector.py
```

### Step 7: Launch the dashboard

Open `index.html` in your web browser.

## 📊 Engine Parameters Monitored

| Parameter | Description |
|---|---|
| RPM | Engine rotational speed |
| CHT | Cylinder Head Temperature |
| EGT | Exhaust Gas Temperature |
| Oil Pressure | Lubrication pressure |
| Oil Temperature | Engine oil temperature |
| Vibration | Engine vibration levels |
| Fuel Flow | Fuel consumption |
| AFR Lambda | Air-fuel ratio |
| Altitude | UAV flight altitude |
| RUL | Estimated Remaining Useful Life |

## 🎯 Project Objectives

- Explore the application of AI in aerospace engine monitoring.
- Demonstrate predictive maintenance using Machine Learning.
- Visualize engine conditions through a 3D Digital Twin.
- Identify abnormal engine behaviour using telemetry data.
- Estimate engine Remaining Useful Life.
- Demonstrate physics-informed synthetic data generation.

## 🔬 Important Note

This project currently uses simulated engine telemetry and synthetic flight data. It is an experimental research and demonstration platform, not a certified aviation monitoring or safety-critical flight system.

Machine Learning predictions should not be interpreted as validated real-world engine failure predictions.

## 🚀 Future Scope

- Real-time sensor integration.
- Live UAV telemetry streaming.
- Advanced deep learning-based fault prediction.
- Historical engine health analytics.
- Cloud-based monitoring.
- Multi-engine fleet monitoring.
- Automated maintenance alerts.

## 👨‍💻 Contributors

Contributions, suggestions, and improvements are welcome!

## 📜 License

MIT License (add a LICENSE file before claiming formal MIT licensing).
