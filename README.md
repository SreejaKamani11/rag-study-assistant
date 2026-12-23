\# RAG-Based Python Study Assistant



A Retrieval-Augmented Generation (RAG) study assistant built over the official Python documentation. It retrieves relevant tutorial sections, reranks evidence, generates grounded answers, and abstains when sufficient supporting information is unavailable.



\## Features



\- Data collection from six official Python tutorial chapters.

\- Extraction and processing of 73 documentation sections.

\- Two chunking strategies:

&#x20; - 60 words, no overlap.

&#x20; - 120 words, 25-word overlap.

\- Hybrid retrieval using BM25 and semantic embeddings.

\- Reciprocal Rank Fusion (RRF).

\- Cross-encoder reranking.

\- Answer generation using Qwen 2.5 3B through Ollama.

\- Evidence-based answers with source references.

\- Abstention when relevant evidence is insufficient.

\- Evaluation using 16 questions.



\## Project Structure



```text

rag-study-assistant/

├── data/

│   ├── raw/

│   └── processed/

├── evaluation/

├── notebooks/

│   └── rag\_study\_assistant\_clean.ipynb

├── requirements.txt

├── .gitignore

└── README.md

```



\## Technology Stack



\- Python

\- Retrieval-Augmented Generation (RAG)

\- BM25

\- Sentence Transformers

\- Cross-Encoder

\- Reciprocal Rank Fusion

\- PyTorch

\- Ollama

\- Qwen 2.5 3B

\- Jupyter Notebook



\## Setup



1\. Clone the repository:



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

cd rag-study-assistant

```



2\. Create and activate a virtual environment:



```bash

python -m venv .venv

.venv\\Scripts\\activate

```



3\. Install dependencies:



```bash

pip install -r requirements.txt

```



4\. Install and start Ollama, then pull the model:



```bash

ollama pull qwen2.5:3b

```



5\. Launch Jupyter:



```bash

python -m notebook

```



6\. Open `notebooks/rag\_study\_assistant\_clean.ipynb` and follow its execution order.



\## Evaluation



The project includes 16 evaluation questions and saved evaluation artifacts in the `evaluation/` directory, including final results, a scorecard, and failure analysis.



\## Current Limitations



\- The system is evaluated on a focused Python documentation dataset.

\- Answer quality and citation coverage are not perfect.

\- The project is an experimental study assistant, not a production-grade application.



\## Future Improvements



\- Improve citation coverage and answer faithfulness.

\- Expand the documentation dataset.

\- Improve retrieval and reranking evaluation.

\- Develop a user-friendly interface.



\## Dataset Source



\[Official Python Tutorial](https://docs.python.org/3/tutorial/)



\## Author



Sreeja Kamani  

\[GitHub](https://github.com/SreejaKamani11)



