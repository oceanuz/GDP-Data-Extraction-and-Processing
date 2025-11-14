# Practice Project: GDP Data Extraction and Processing

This repository contains a small practice project for the IBM Data Science course.

The goal is to:
- Read a GDP table from an archived Wikipedia page,
- Select the top 10 countries by nominal GDP,
- Convert GDP values from **million USD** to **billion USD**,
- Save the result as a CSV file called `Largest_economies.csv`.

## Project Structure

- `src/gdp_extraction.py` – main Python script for data extraction and processing  
- `Largest_economies.csv` – output file (created after running the script)  
- `requirements.txt` – required Python packages  

## How to Run

1. (Optional) Create and activate a virtual environment.

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
