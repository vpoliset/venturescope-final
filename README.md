# Venture Scope

VC startup evaluation tool: PDF in → multi-agent analysis + ML prediction → investment recommendation.

## Project Structure

```
venture-scope/
├── pdfs/                              # your test pitch decks
├── dataset/
│   ├── startup_success_dataset.csv    # combined Crunchbase dataset by running build_dataset.py
│   └── crunchbase_raw/                # raw Crunchbase CSVs
│       ├── objects.csv
│       ├── funding_rounds.csv
│       └── investments.csv
├── models/
│   └── success_model.pkl              # produced by train_model.py
├── scripts/
│   ├── build_dataset.py               # one-time: builds 15-feature CSV
│   └── train_model.py                 # one-time: trains LightGBM
├── src/
│   ├── app.py                         # Streamlit UI
│   ├── pipeline.py                    # Orchestrates the pipeline
│   ├── main.py                        # Stage 1: Calls Gemini API to extract PDF facts
│   ├── agents.py                      # Stage 2: Bull, Bear, Summarizer Agents
│   ├── benchmark.py                   # Peer comparisons against startup
│   ├── vitality.py                    # Computes the vitality score using ML + facts + agents.
│   ├── config.py                      # Sets up Gemini client
│   ├── ml_model.py                    # Loads the model and runs it
│   
├── requirements.txt
├── .gitignore                         # Specifies what not to upload to GitHub
└── .env                               # GEMINI_API_KEY=...
```


## Key Files

- **pipeline.py**: Orchestrates analysis in 6 stages from fact extraction → peer benchmark → bull/bear debate → ML prediction → vitality score → investment memo.  All other files are called from this one.
- **agents.py**: Prompts for the three agents: Bull (optimistic), Bear (skeptical), and Summarizer (final memo) are sent to Gemini and returned.
 
- **vitality.py**: Scores the startup 0–100 using a weighted formula: "40% ML + 30% peer rate + 30% agent balance" given that ML results were calculated for that input PDF. It falls back to a 50/50 peer/agent split when ML is skipped.

- **ml_model.py**: Loads the trained model and runs predictions. Given a startup's features, it returns a success probability (0–100), a risk label, and the top 3 factors that most influenced the score with each flagged as a positive or negative signal relative to similar companies in the same sector.
  
## Setup

### 1. Install dependencies
bash
pip install -r requirements.txt

### 2. Add your Gemini API key
Create .env in the project root:
GEMINI_API_KEY=your_key_here

You will need to enable payment ($5-10) to work with the Gemini model used in our project.
Get a key at https://aistudio.google.com/apikey.

### 3. Build dataset from Crunchbase
Skip this step if you already have `dataset/startup_success_dataset.csv` 

Download from https://www.kaggle.com/datasets/justinas/startup-investments and place these three files in `dataset/crunchbase_raw/`:
- `objects.csv`
- `funding_rounds.csv`
- `investments.csv`

Then:
macOs/Linux `python scripts/build_dataset.py`

 Windows `py scripts/build_dataset.py`


### 4. Train the ML model
bash
python scripts/train_model.py

~1 minute. Produces `models/success_model.pkl`.

### 5. Run

**CLI:**
bash
`python src/main.py`

`py src/main.py` for Windows


### Streamlit UI (Preferred)

Upload PDFs directly through the interface.

`streamlit run src/app.py`



