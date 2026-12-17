# AI Internship – Task 03
## Evaluate Grounded Responses

### Project Overview
This project evaluates grounded responses in a simulated support knowledge assistant using synthetic practice data.

### Objective
Run held-out questions including unknown requests and score correctness.

### Tools Used
- Python
- Google Colab
- Pandas
- CSV files

### Input Files
- practice-data.csv
- validation-template.csv
- mock-input.json

### Workflow
1. Load the practice dataset.
2. Inspect records and missing values.
3. Create an evaluation table.
4. Test normal, billing, and unknown questions.
5. Compare expected and observed results.
6. Calculate validation score.
7. Save evaluation and validation results as CSV files.

### Results
- Practice records: 24
- Validation cases: 3
- Validation status: PASS / FAIL
- Output: evaluation-table.csv
- Output: validation-results.csv

### Assumptions
The practice data is synthetic and represents a fictional support assistant.
Observed results in the baseline evaluation are simulated for demonstration.

### Limitations
- No real customer support system is connected.
- The evaluation is based on supplied practice data.
- The three validation cases do not represent all possible questions.
- Simulated observed results are not independent AI model predictions.

### Reproducibility
The project can be reproduced using Google Colab, Python, Pandas, and the supplied CSV and JSON files.

### Conclusion
This task demonstrates a basic workflow for evaluating grounded responses, checking unknown requests, validating test cases, and recording correctness.
