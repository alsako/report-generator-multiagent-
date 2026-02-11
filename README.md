
# LLM Research Agents (Phi-3.5 + arXiv) — Notebook

This repository contains a Jupyter notebook that implements a small multi-agent literature exploration pipeline:

Clarify → Plan → Retrieve (arXiv API) → Filter by relevance (embeddings) → Synthesize from abstracts.

## What the notebook does

-   Loads the `microsoft/Phi-3.5-mini-instruct` model using Hugging Face Transformers
    
-   Uses a Planner agent to produce structured JSON search intents
    
-   Retrieves candidate papers from the arXiv API
    
-   Filters papers using semantic similarity (Sentence-Transformers + cosine similarity)
    
-   Generates a final synthesis using only the retrieved abstracts
    

## Files

-   `report-generator-llm.ipynb` — main notebook
    
-   `requirements.txt` — dependencies
    

## Setup

1.  Create a virtual environment.
    

On Windows:  
python -m venv .venv  
.venv\Scripts\activate

On macOS or Linux:  
python3 -m venv .venv  
source .venv/bin/activate

2.  Install dependencies:  
    pip install -r requirements.txt
    

## Run

1.  Start Jupyter:  
    jupyter notebook
    
2.  Open the notebook
    
3.  Run the cells from top to bottom:
    

-   First run the **Setup** section
    
-   Then run the **Run** section
    

The notebook will prompt you to enter a research question.  
If needed, it will ask one clarification question before proceeding.

## Notes

- The project was originally run in Google Collab for university purposes.

-   If you do not have a GPU, the model will run on CPU (slower).
    
-   The first run may download model weights.
    
-   arXiv results depend on network access and the arXiv API.
