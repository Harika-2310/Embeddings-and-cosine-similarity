# Embeddings-and-cosine-similarity
# QueryPDF

Ask questions about any PDF in plain English and get answers grounded in the document, built with Python, Retrieval-Augmented Generation (RAG) and the Google Gemini API.

## Why I built it

LLMs can answer confidently from the wrong context. QueryPDF retrieves the relevant passages from your document first and gives only those to the model, so answers stay tied to what the PDF actually says.

## Features

- Upload a PDF and ask questions in natural language
- RAG pipeline that retrieves relevant chunks before generating an answer
- Structured prompt templates to reduce hallucinations
- Tuned chunking strategy, tested across different document formats
- Powered by the Google Gemini API

## How it works

```
PDF → extract text → split into chunks → embed chunks
                                              ↓
Question → embed question → retrieve top-k similar chunks
                                              ↓
              prompt template + retrieved chunks → Gemini → answer
```

1. **Extract and chunk:** the PDF text is split into overlapping chunks.
2. **Embed and retrieve:** chunks and the question are turned into embeddings, and the most similar chunks are found with cosine similarity.
3. **Generate:** a structured prompt gives Gemini only the retrieved context and asks it to answer from that context.

## Tech stack

- Python
- Google Gemini API
- NLP / LLM / RAG
- [EDIT] PDF library (e.g. PyPDF2), vector store (e.g. FAISS), UI (e.g. Streamlit)

## Getting started

```bash
git clone https://github.com/Harika-2310/QueryPDF.git
cd QueryPDF
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file with your Gemini API key (never commit this file):

```
GEMINI_API_KEY=your_key_here
```

Run the app:

```bash
python app.py   # [EDIT] your actual start command, e.g. streamlit run app.py
```

## What I learned

- Wrong answers usually come from retrieval, not the model: check what the LLM was given before blaming it.
- Chunk size and overlap change which passages come back for the same question.
- Evaluating outputs across different PDFs showed problems that a single test document hid.
  <img width="500" height="500" alt="embeddings_cosine_similarity" src="https://github.com/user-attachments/assets/9d24b071-aa57-4346-8d88-0458203d6c58" />



## Roadmap

- [ ] Add a vector store for faster retrieval
- [ ] Measure retrieval quality with RAGAS or DeepEval
- [ ] Show source passages and page numbers with each answer

## Author

Harika Podakandla · [LinkedIn](https://www.linkedin.com/in/harika-podakandla2310) · [GitHub](https://github.com/Harika-2310)
