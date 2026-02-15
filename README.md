# Wearable IoT-Based Athlete Activity and Recovery Monitoring using Data Analytics

This project explores the use of wearable IoT devices for monitoring athlete activity and recovery, leveraging data analytics to provide insights into performance and well-being.

## Project Structure

The repository is organized into several key components:

- **`data/`**: The dataset used for this project is the PPG-DaLiA download it from https://archive.ics.uci.edu/dataset/495/ppg+dalia. 
- **`analysis.ipynb`**: Contains Jupyter notebook for data exploration and analysis.
- **`processed_data.csv`**: Contains processed data which included feature engineered columns. This would be used for the Tableau visualization.
- **`README.md`**: This file, providing an overview of the project.

## Getting Started

### Prerequisites

Ensure you have the following installed:

- Python 3.x
- Jupyter Notebook
- Required Python libraries (see `requirements.txt`)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/USDMSAAI2025RiyazKhorasi/Wearable_IoT-Based_Athlete_Activity_and_Recovery_Monitoring_using_DataAnalytics.git
   cd Wearable_IoT-Based_Athlete_Activity_and_Recovery_Monitoring_using_DataAnalytics
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Data Exploration

Explore the dataset using the Jupyter notebook in the `analysis.ipynb` file.

### Analysis

The analysis notebooks cover:

- **Data Loading**: Loading the dataset from the pickel files.
- **Activity Mapping**: Mapping raw sensor data to meaningful activity labels.
- **Data Exploration**: Initial exploration of activity patterns and sensor data characteristics.
- **Heart Rate Analysis**: Deep learning-based estimation of heart rate from PPG and motion data.
- **Recovery Analysis**: Analyzing recovery metrics and their relationship with activity levels.

## Dataset

The data was collected using two wearable devices: 
1. RespiBAN (Chest-worn device) 
o Sensors: ECG (electrocardiogram), respiration, and 3-axis accelerometer 
o Sampling rate: 700 Hz 
2. Empatica E4 (Wrist-worn device) 
o Sensors: Blood Volume Pulse (PPG, 64 Hz), Electrodermal Activity (EDA, 4 
Hz), skin temperature (4 Hz), and 3-axis accelerometer (32 Hz) 
Participants wore both devices while performing daily activities in real-life environments. 
The chest ECG signal provides accurate “ground truth” heart rate measurements, while the 
wrist device simulates consumer wearable data similar to smartwatches and fitness trackers. 

All sensor streams are time-synchronized. 

### Number of Observations 
The dataset includes multiple hours of continuous sensor recordings from 15 subjects. Each 
subject’s data contains thousands of time-series observations due to high sampling rates, 
resulting in millions of sensor samples across all participants. 

### Variables in the Dataset 
Key variables include: 
• Physiological Signals: 
o ECG (heart electrical activity) 
o PPG/BVP (blood flow for heart rate estimation) 
o Respiration rate 
o Electrodermal activity (stress/sweat response) 
o Skin temperature 
• Motion Signals: 
o 3-axis accelerometer data from both chest and wrist 
• Activity Labels: 
o Ground truth labels such as sitting, walking, cycling, and stair climbing

These variables allow analysis of physical activity, heart rate, stress, and recovery patterns. 

The data is available from the UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/495/ppg+dalia


## Contributing
Riyaz Khorasi
Ashis Das
Nishchal P
