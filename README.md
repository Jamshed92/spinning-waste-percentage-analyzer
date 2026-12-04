# Spinning Waste Percentage Analyzer

**Course:** AI234 – Artificial Intelligence  
**Department:** Textile Engineering, Mehran University of Engineering and Technology (MUET), Jamshoro  
**Assigned Roll Number:** 25TE077

## Project description

The Spinning Waste Percentage Analyzer is a software-based Streamlit application. It calculates the amount and percentage of waste generated in three textile spinning processes:

- Blow Room
- Carding
- Combing

The user enters the initial input fiber weight and the waste weight from each process. The app calculates total waste, total waste percentage, and the remaining usable fiber. It also displays a process-wise table, a pie chart showing each process's share of total waste, and a bar chart showing waste percentage by process.

## Calculation method

Let:

- `IW` = Initial input fiber weight
- `BW` = Blow room waste
- `CW` = Carding waste
- `ComW` = Combing waste

**Total waste:**

`Total Waste = BW + CW + ComW`

**Total waste percentage:**

`Waste Percentage = (Total Waste / IW) × 100`

**Usable fiber:**

`Usable Fiber = IW - Total Waste`

Each process-wise waste percentage is calculated against the initial input fiber weight:

`Process Waste Percentage = (Process Waste / IW) × 100`

## Important assumption

All weights must use the same unit (kg is recommended) and must belong to the same batch. The three waste values must be separate and must not count the same waste more than once. The app checks that total waste does not exceed initial input fiber weight.

## Files

- `app.py` – Streamlit application
- `requirements.txt` – Python package dependencies
- `README.md` – Project information and instructions

## Run the application on your computer

1. Install Python.
2. Download or clone this repository.
3. Open a terminal in the project folder.
4. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

5. Start the application:

   ```bash
   streamlit run app.py
   ```

6. Streamlit will open the application in your browser.

## Deploy on Streamlit Community Cloud

1. Upload these three files to a **public GitHub repository**.
2. Sign in to [Streamlit Community Cloud](https://share.streamlit.io/) using your GitHub account.
3. Choose **Create app** and select your repository.
4. Select `app.py` as the main file.
5. Deploy the app and wait for the public URL.
6. Open the URL and test the application before submitting your presentation.

## Limitations & Responsible Use

This app uses a basic calculation, not a trained machine-learning model. Its results depend on the accuracy of the entered weights and the stated calculation assumptions. It should be used for educational estimation, not as a substitute for verified textile mill records or laboratory testing.
