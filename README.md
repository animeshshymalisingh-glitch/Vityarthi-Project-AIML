# Jaundice Prediction System

A machine learning application that predicts the likelihood of jaundice in a patient based on self-reported symptoms and clinical indicators. Built using Python and Scikit-learn's Random Forest Classifier as part of the *Fundamentals of AI and ML* course capstone project.

---

## What It Does

The program asks a user (or healthcare worker) to input a patient's symptoms — such as yellow eyes, dark urine, and elevated bilirubin — and returns a prediction of whether the patient is likely to have jaundice, along with an estimated risk percentage.

---

## How It Works

1. A **Random Forest Classifier** is trained on a small labelled dataset of patient symptom records.
2. The user enters patient details through a simple command-line interface.
3. The trained model predicts the outcome and displays a formatted result.

**Input Features:**
| Feature | Description |
|---|---|
| Elevated Bilirubin | Blood bilirubin level above normal (0 = No, 1 = Yes) |
| Yellow Eyes | Scleral icterus (yellowing of the eyes) |
| Yellow Skin | Jaundiced skin appearance |
| Age | Patient age in years |
| Dark Urine | Tea-coloured or dark urine |
| Fatigue | Persistent tiredness or weakness |
| Abdominal Pain | Pain in the abdominal region |

**Output:**
- Prediction: Jaundice Likely / No Jaundice Detected
- Risk percentage
- List of reported symptoms (if jaundice detected)

---

## Requirements

- Python 3.7 or higher
- pip (Python package manager)

**Python Libraries:**
```
pandas
scikit-learn
numpy
```

---

## Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/your-username/jaundice-prediction.git
cd jaundice-prediction
```

### 2. Install dependencies
```bash
pip install pandas scikit-learn numpy
```


### 3. How to Run

```bash
python jaundice_prediction.py
```

You will be prompted to answer a series of yes/no questions about the patient's symptoms. Enter `0` for No and `1` for Yes for each symptom. Enter the patient's age as a number.

---

### Example Session

```
========================================
      JAUNDICE PREDICTION SYSTEM
    Fundamentals of AI and ML
========================================

Enter patient details (answer each question with 0 for No or 1 for Yes):

Elevated bilirubin level? (0=No, 1=Yes): 1
Yellow eyes?              (0=No, 1=Yes): 1
Yellow skin?              (0=No, 1=Yes): 1
Age (years): 30
Dark-coloured urine?      (0=No, 1=Yes): 1
Fatigue or weakness?      (0=No, 1=Yes): 1
Abdominal pain?           (0=No, 1=Yes): 0

========================================
          PREDICTION RESULT
========================================
  Outcome  : JAUNDICE LIKELY DETECTED
  Risk     : 80%

  Symptoms reported:
    - Elevated bilirubin
    - Yellow eyes
    - Yellow skin
    - Dark-coloured urine
    - Fatigue

  *** Please consult a doctor immediately. ***
========================================

DISCLAIMER: This tool is for educational purposes only.
Always consult a qualified medical doctor for any diagnosis or treatment.
```

---

## Project Structure

```
jaundice-prediction/
│
├── jaundice_prediction.py   # Main script (model training + prediction)
├── README.md                # Project documentation
└── Project_Report.docx      # Full project report
```

---

## Limitations

- The training dataset is small (15 samples) and synthetic — this model is **not suitable for clinical use**.
- No persistent storage; the model is re-trained each time the script runs.
- Binary symptom inputs (0/1) are simplified representations of real medical measurements.

---

## Disclaimer

This project is built for **educational purposes only** as part of a university course. It is **not a medical device** and should **never** be used to replace professional medical diagnosis or advice.

---

## Author

**Animesh Singh**  
Course: Fundamentals of AI and ML  
Institution: VIT Bhopal University  