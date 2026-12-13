# Exploration in Artificial Intelligence — Lab Experiments 1–13

Python programs transcribed from the AD/AM/IT/CB/CZ/CS6102 lab manual (Sep–Dec 2026).

## Files

| File | Experiment |
|---|---|
| `experiment_01.py` | 1. Student Marks, Percentage, Grade and Academic Performance |
| `experiment_02.py` | 2. Electricity Billing System Using Conditional Statements and Loops |
| `experiment_03.py` | 3. Menu-Driven Student Information Management |
| `experiment_04.py` | 4. Student Record Management Using Lists, Tuples, Dictionaries, Files and CSV |
| `experiment_05.py` | 5. IoT Sensor Data Analysis Using NumPy |
| `experiment_06.py` | 6. Analysis of Student Dataset Using Pandas Series and DataFrames |
| `experiment_07.py` | 7. Data Cleaning and Exploratory Data Analysis Using Pandas (in-memory dataset) |
| `experiment_07_colab_version.py` | 7. Alternative CSV-based version shown in the Colab section |
| `experiment_08.py` | 8. Data Cleaning, Exploratory Data Analysis and Visualization Using Pandas and Matplotlib |
| `experiment_09.py` | 9. Data Visualization Using Matplotlib |
| `experiment_10.py` | 10. Prompt Design and Evaluation Using Generative AI |
| `experiment_11.py` | 11. Role-Based, Zero-Shot, One-Shot and Few-Shot Prompting |
| `experiment_12.py` | 12. AI-Assisted Generation of Technical Content and Python Programs |
| `experiment_13.py` | 13. AI-Powered Study Assistant Using Python and Generative AI |

## Setup

Use Python 3.10 or newer. Install the dependencies (only needed by experiments that use them):

```bash
pip install -r requirements.txt
```

Run a program from this folder, for example:

```bash
python experiment_01.py
```

Experiments 8–13 read CSV files whose names are specified in the lab manual. Those CSV datasets are not embedded as complete text in the supplied PDF, so place the corresponding CSV file in this folder before running the relevant script. Experiments 10–13 use CSV input; Experiment 8 and 9 also require their named input datasets.

## Notes

- The manual's Google Colab `files.upload()` statements are retained where present; scripts that import `google.colab` are intended to run in Colab.
- The code is transcribed from the manual. PDF line wrapping and formatting may require small corrections; review each script before submission.
- Experiment 11 and Experiment 13 explicitly state that their demonstrations use predefined Python rules / keyword matching, not a live Generative AI model.
