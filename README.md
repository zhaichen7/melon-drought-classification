# Project Documentation for Melon Drought Classification

## Project Overview
This project aims to classify drought conditions using melon-related data. It utilizes machine learning techniques to analyze various factors affecting melon growth and health under different drought scenarios.

## Data Structure
- **Data Format**: CSV
- **Features**:
  - Temperature: Average temperature in Celsius
  - Humidity: Average humidity percentage
  - Rainfall: Total rainfall in mm
  - Melon Yield: Expected yield in tons
  - Soil Type: Indicates the type of soil (e.g., sandy, clay)
  - Irrigation Status: Indicates whether irrigation was used (yes/no)

## Usage Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/zhaichen7/melon-drought-classification.git
   ```
2. Install required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the classification script:
   ```bash
   python classify.py
   ```

## Results
The classification model is evaluated using accuracy, precision, and recall metrics. Detailed results and model performance can be found in the `results` folder.