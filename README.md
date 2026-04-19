# IoT Intrusion Detection System using Deep Learning

## Overview

This project implements a machine learning-based Intrusion Detection System (IDS) for IoT networks using a hybrid deep learning architecture.

The system leverages:
- Convolutional Neural Networks (CNN) for feature extraction  
- Long Short-Term Memory (LSTM) networks for sequential pattern learning  

The goal is to detect and classify malicious network activity in IoT environments, improving security against cyber threats.

---

## Problem Statement

IoT networks are highly vulnerable to cyberattacks due to:
- Limited device-level security  
- High network complexity  
- Continuous and dynamic data flow  

This project addresses the problem by:
- Detecting malicious network traffic  
- Classifying different attack types  
- Learning both spatial and temporal patterns in network behavior  

---

## Dataset

- Dataset: RT-IoT2022  
- Records: 123,117  
- Features: 85  
- Target: Attack Type (Normal vs Malicious)

The dataset includes:
- Packet-level network data  
- Flow duration and traffic statistics  
- Protocol-level information (MQTT, TCP/IP, etc.)

---

## System Architecture

IoT Devices
- Network Traffic Monitoring
- Data Preprocessing
- CNN (Feature Extraction)
- LSTM (Sequence Learning)
- Intrusion Detection System
- Attack Classification

---

## Approach

### Data Preprocessing
- Missing value handling and imputation  
- Feature normalization  
- One-hot encoding for categorical variables  
- Feature selection using Random Forest  

---

### Model Design

**CNN Layer**
- Extracts spatial features from network traffic data  

**LSTM Layer**
- Captures temporal dependencies in sequential data  

This hybrid approach allows the system to detect:
- Pattern-based attacks  
- Time-dependent anomalies  

---

### Baseline Models
- K-Nearest Neighbors (KNN)  
- Random Forest  
- Gradient Boosting  

Used for benchmarking before implementing deep learning models.

---

## Results

- Achieved ~98% accuracy  
- Strong performance on frequent attack types  
- Reduced performance on rare attack classes due to class imbalance  

### Key Insight
> Model performance is heavily influenced by class imbalance, with rare attack types being harder to detect accurately.

---

## Visual Insights

### Attack Type Distribution
Shows the distribution of different attack types in the dataset, highlighting the dominance of DoS-based attacks.

![Attack Distribution](images/Attack_Type_Distribution.jpg)

---

### Network Flow Patterns
Illustrates packet flow behavior over time, helping identify anomalies and irregular traffic patterns associated with attacks.

![Flow Patterns](images/Packet_Flow_Pattern.jpg)

---

### Model Prediction Accuracy
Displays the comparison between correct and incorrect predictions, demonstrating overall model performance.

![Prediction Accuracy](images/Prediction_Accuracy.jpg)

---

## Technologies Used

- Python  
- Pandas, NumPy  
- Scikit-learn  
- TensorFlow / Keras  
- Matplotlib, Seaborn  

---

## Project Structure

├── iot_intrusion_detection.ipynb

├── images/

│ ├── attack_type_distribution.png

│ ├── flow_pattern_analysis.png

│ ├── prediction_accuracy.png

├── README.md

---

## How to Run

1. Clone the repository:
`git clone https://github.com/EeshaKulkarni77/IoT-Intrusion-Detection-System.git`
3. Open the notebook:
`IoT_Intrusion_Detection_System.ipynb`
5. Run all cells  

---

## Key Takeaways

- Deep learning can effectively detect complex intrusion patterns  
- Combining CNN and LSTM improves performance on sequential data  
- Class imbalance remains a major challenge in security datasets  
- Real-world deployment requires optimization for scalability  

---

## Future Improvements

- Improve detection of rare attack types  
- Apply anomaly detection techniques  
- Optimize model for real-time deployment  
- Explore lightweight models for edge devices  

---

## Disclaimer

This project is a research prototype and not intended for production-level cybersecurity deployment.
