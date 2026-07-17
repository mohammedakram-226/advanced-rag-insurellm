# Advanced RAG Insurellm Assistant

An advanced Retrieval-Augmented Generation (RAG) assistant built for the Insurellm knowledge base.

This project demonstrates a complete RAG pipeline with semantic chunking, document preprocessing, query rewriting, query expansion, reranking, Chroma vector storage, and a Gradio user interface.

It was built as part of Week 5 of an LLM Engineering learning track to explore how modern RAG systems can be improved, evaluated, and iterated using retrieval metrics and answer-quality evaluation.

---

## Features

- Load a local Markdown knowledge base
- Create semantic chunks using an LLM
- Add generated headlines and summaries to improve retrieval
- Store embeddings in a local Chroma vector database
- Use OpenAI embeddings for semantic search
- Rewrite user questions for better retrieval
- Expand retrieval using both the original and rewritten query
- Merge and deduplicate retrieved chunks
- Rerank candidate chunks using an LLM
- Generate grounded answers from retrieved context
- Display retrieved source context in the UI
- Support a Gradio-based chat interface
- Include an evaluation workflow for measuring RAG quality

---

## Project Structure

```text
advanced-rag-insurellm/
├── app.py
├── evaluator.py
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
│
├── knowledge-base/
│   ├── employees/
│   ├── products/
│   ├── contracts/
│   └── company/
│
├── pro_implementation/
│   ├── __init__.py
│   ├── ingest.py
│   └── answer.py
│
└── evaluation/
    ├── __init__.py
    ├── eval.py
    ├── test.py
    └── tests.jsonl
```

---

## How It Works

The RAG pipeline follows this flow:

```text
User question
↓
Query rewriting
↓
Retrieve context using the original question
↓
Retrieve context using the rewritten question
↓
Merge and deduplicate chunks
↓
Rerank retrieved chunks
↓
Select the most relevant final chunks
↓
Build the final RAG prompt
↓
Generate the answer
↓
Return the answer and retrieved context
```

---

## Advanced RAG Techniques Used

### Semantic Chunking

Instead of splitting documents only by character count, the system uses an LLM to create chunks based on meaning.

### Document Preprocessing

Each chunk includes:

```text
headline
summary
original text
```

This improves retrieval because the vector database stores richer text for semantic search.

### Query Rewriting

The user's question is rewritten into a more focused knowledge-base search query.

### Query Expansion

The system searches using both:

```text
1. The original user question
2. The rewritten question
```

This improves recall and reduces the risk of losing useful context.

### Deduplication

Retrieved chunks from multiple queries are merged, and duplicate chunks are removed.

### Reranking

An LLM reranks the retrieved chunks by relevance before passing them to the final answer generation step.

### Final Top-K Selection

After reranking, only the most relevant chunks are passed to the answer model to reduce noise and improve answer quality.

---

## Setup

### 1. Clone the Repository

```bash
git clone  https://github.com/mohammedakram-226/advanced-rag-insurellm.git
cd advanced-rag-insurellm
```

Replace `YOUR_USERNAME` with your GitHub username.

If you are running the project locally before uploading it to GitHub, skip this step and open the project folder directly.

---

### 2. Create a Virtual Environment

On Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then activate the environment again:

```powershell
.venv\Scripts\Activate.ps1
```

On Windows CMD:

```cmd
python -m venv .venv
.venv\Scripts\activate
```

On macOS or Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Create the Environment File

Copy the example environment file.

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

On Windows CMD:

```cmd
copy .env.example .env
```

On macOS or Linux:

```bash
cp .env.example .env
```

Then open `.env` and add your OpenAI API key:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

---

## Build the Vector Database

Before running the app, build the local Chroma vector database.

```bash
python pro_implementation/ingest.py
```

This will:

```text
1. Load the Markdown files from knowledge-base/
2. Create semantic chunks
3. Generate embeddings
4. Store the vectors in ChromaDB
```

After this step, a local folder will be created:

```text
preprocessed_db/
```

This folder is generated locally and is not included in the GitHub repository.

---

## Run the App

Start the Gradio interface:

```bash
python app.py
```

Then open the local URL shown in the terminal, usually something like:

```text
http://127.0.0.1:7860
```

---

## Example Questions

You can try questions such as:

```text
Who is Avery?
Who won the IOTY award?
Who went to the University of Manchester?
What products does Insurellm offer?
Who is the CTO of Insurellm?
What does Maxine Thompson do?
```

---

## Evaluation

This project includes an evaluation workflow for measuring RAG quality.

The evaluation focuses on two main areas.

### Retrieval Evaluation

Measures whether the system retrieves the right context.

Example metrics:

```text
MRR
NDCG
Keyword Coverage
```

### Answer Evaluation

Measures whether the generated answer is accurate, complete, and relevant.

Example metrics:

```text
Accuracy
Completeness
Relevance
```

To run the evaluator:

```bash
python evaluator.py
```

Make sure the evaluator imports from the advanced implementation:

```python
from pro_implementation.answer import answer_question, fetch_context
```

---

## Environment Variables

Create a `.env` file with:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

Optional, if you want to experiment with other providers:

```env
GROQ_API_KEY=your_groq_api_key_here
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

---

## Requirements

Main libraries used:

```text
openai
python-dotenv
chromadb
litellm
pydantic
tenacity
gradio==5.50.0
tqdm
numpy

```markdown
This project pins Gradio to version 5.50.0 because the UI code was built for the Gradio 5 API.
---

## Files Not Included in Git

The generated vector database is not committed to GitHub.

Do not commit:

```text
.env
.venv/
preprocessed_db/
__pycache__/
```

To recreate the vector database, run:

```bash
python pro_implementation/ingest.py
```

---

## Future Improvements

Possible improvements include:

- Add hybrid search using vector search plus keyword search
- Add stronger reranking models
- Add multi-query expansion with more than one rewritten query
- Add hierarchical RAG using summary documents
- Add category-aware retrieval strategies
- Improve numerical and holistic question performance
- Add source citations directly inside final answers
- Add automated evaluation reports
- Add a cleaner deployment-ready interface

---

## License

This project is for educational and portfolio purposes.