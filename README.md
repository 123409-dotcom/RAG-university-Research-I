research-assistant/
├── README.md
├── requirements.txt
├── .env.example              # API key names only, never real keys
├── .gitignore                # .env, data/, vectorstore/, venv/
│
├── data/
│   ├── raw/                  # PDFs the student uploads
│   ├── processed/            # extracted text + metadata (JSON)
│   └── outputs/              # generated summaries, drafts, question sets
│
├── vectorstore/              # local vector database (ChromaDB files)
│
├── src/
│   ├── config.py             # loads .env, model names, chunk size, top_k
│   │
│   ├── ingestion/
│   │   ├── loader.py         # read PDFs, extract text per page
│   │   ├── cleaner.py        # remove headers/footers, fix hyphenation, drop references noise
│   │   ├── metadata.py       # title, authors, year, source file, page numbers
│   │   └── chunker.py        # split text into overlapping chunks, keep page + section
│   │
│   ├── embeddings/
│   │   ├── embedder.py       # turns chunks and queries into vectors
│   │   └── vector_store.py   # add, search, delete documents in ChromaDB
│   │
│   ├── retrieval/
│   │   ├── retriever.py      # top-k search, optional filter by paper
│   │   └── reranker.py       # (optional) re-order results for relevance
│   │
│   ├── llm/
│   │   ├── client.py         # one wrapper for the LLM provider (Gemini, Claude, etc.)
│   │   └── prompts.py        # all prompt templates in one place
│   │
│   ├── features/
│   │   ├── qa.py             # answer a question using retrieved chunks, with citations
│   │   ├── summarizer.py     # per-paper summary: aim, method, findings, limitations
│   │   ├── research_writer.py# multi-paper synthesis, literature review draft
│   │   ├── question_gen.py   # generate study/discussion/exam questions from a paper
│   │   └── citations.py      # format sources (APA/Harvard) from metadata
│   │
│   └── utils/
│       ├── logger.py
│       └── helpers.py
│
├── app/
│   ├── main.py               # Streamlit UI (upload, chat, summary, questions tabs)
│   └── api.py                # (optional) FastAPI backend if you add a frontend later
│
├── scripts/
│   ├── ingest.py             # CLI: python scripts/ingest.py data/raw
│   └── reset_index.py        # wipe and rebuild the vector store
│
├── tests/
│   ├── test_chunker.py
│   ├── test_retriever.py
│   └── test_question_gen.py
│
└── notebooks/
    └── experiments.ipynb     # try chunk sizes, prompts, and embeddings here
