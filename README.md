# Industrial Accidents Analysis Dashboard

This Streamlit application provides an interactive dashboard for analyzing industrial accidents data across India.

## Features

- Interactive filters for State and Accident Severity
- Multiple visualization tabs for different aspects of the data
- Overview statistics
- State-wise accident distribution on Indian map

## Setup

1. Install the required dependencies:
```bash
pip install -r requirements.txt
```

2. Run the Streamlit app:
```bash
streamlit run app.py
```

## Data Structure

The application analyzes the following columns from the dataset:
- Year
- Day of Week
- Shift
- Country
- State
- Local
- Industry Sector
- Accident Severity
- Potential Severity
- Accident Type
- Gender
- Age
- Employee Type
- Critical Risk
- Damage Index
- Hour Type
- Safety Gear

## Usage

1. Use the sidebar filters to select specific states and accident severities
2. Navigate through different tabs to view various visualizations
3. The Overview tab provides summary statistics
4. Each subsequent tab contains specific visualizations for different aspects of the data 