# AI Programming Foundations Project — NYC Airbnb Data Workflow

## Project Description

This project is a simple, repeatable data workflow built in a Jupyter Notebook. It loads New York City Airbnb listings, cleans the data, explores prices by borough and room type, and creates three charts. The workflow is meant to be a clean starting point for future machine learning projects.

**Dataset:** New York City Airbnb Open Data (AB_NYC_2019.csv) — https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data

## Project Files

- `data_workflow.ipynb` — the notebook with the full workflow
- `AB_NYC_2019.csv` — the dataset
- `requirements.txt` — the Python packages needed
- `module_summary.pdf` — the written report
- `figures/` — charts saved by the notebook

## How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/Idjwi001/ai-programming-foundations-project.git
   cd ai-programming-foundations-project
   ```

2. (Optional) Create and turn on a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: venv\Scripts\activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter notebook data_workflow.ipynb
   ```

5. In Jupyter, click **Kernel → Restart & Run All** to run every cell from top to bottom.

`requirements.txt` was created with `pip freeze > requirements.txt`.
