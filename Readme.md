# Credit Card Statement Parser 

A Python application that quickly extracts essential information from your credit card PDFs for multiple Indian banks—ICICI, HDFC, Axis, Citi, Silk, and more.

***

##  Features

- Supports major Indian banks (and easy to extend)
- Smart extraction: cardholder name, last 4 digits, credit limit, total amount due, payment due date
- Detects bank and layout automatically—no manual selection needed
- Batch upload of multiple PDF statements
- Exports clean summary as JSON and CSV
- Modern UI (drag-drop upload, instant parsing, downloadable output)
- Works locally—no privacy risks

***

##  How to Run

1. **Clone the repository:**
    ```bash
    git clone <YOUR_REPO_URL>
    cd CREDITCARDPARSER-MAIN
    ```

2. **Create and activate a virtual environment (optional but recommended):**
    
    python -m venv venv
    # Windows:
    venv\Scripts\activate
    # macOS/Linux:
    source venv/bin/activate
    ```

3. **Install dependencies:**
    
    pip install -r requirements.txt
    ```

4. **Start the application:**
   
    python app.py
    ```

5. **Open your browser at** [http://localhost:5000](http://localhost:5000) **to use the UI.**

***

- Upload one or more PDF statements, click "Parse", and get instant exportable results!
- Results are also saved automatically as `.json` and `.csv` for convenience.

***

Add new banks or statement formats by simply updating pattern JSONs—no major code changes required.