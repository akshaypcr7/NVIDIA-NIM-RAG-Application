# NVIDIA NIM RAG Application

A Retrieval-Augmented Generation (RAG) application powered by **NVIDIA NIM** and **LLaMA 3 70B**, built with LangChain and Streamlit. Upload PDF documents and ask natural language questions — the app retrieves the most relevant content and generates accurate answers using a hosted large language model.

---

## What It Does

This project has two components:

- **`app.py`** — A quick test script that connects directly to NVIDIA NIM and runs a streaming completion using LLaMA 3 70B via the OpenAI-compatible API.
- **`app1.py`** — The full Streamlit RAG application that loads PDF documents, embeds them into a FAISS vector store using NVIDIA Embeddings, and answers user questions by retrieving the most relevant document chunks.

---

## Tech Stack

| Component | Technology |
|---|---|
| LLM | LLaMA 3 70B (via NVIDIA NIM) |
| Embeddings | NVIDIA Embeddings |
| Vector Store | FAISS |
| Framework | LangChain |
| UI | Streamlit |
| Document Loader | PyPDFDirectoryLoader |
| Language | Python |

---

## Project Structure

```
├── app.py              # Quick NVIDIA NIM API test script (streaming)
├── app1.py             # Full Streamlit RAG application
├── requirements.txt    # Python dependencies
├── .env                # API keys (not committed)
└── us_census/          # Directory for PDF documents to query
```

---

## Getting Started

### Prerequisites

- Python 3.8+
- An [NVIDIA NIM API key](https://build.nvidia.com)

### 1. Clone the repository

```bash
git clone https://github.com/akshaypisal/nvidia-nim-rag.git
cd nvidia-nim-rag
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up your environment variables

Create a `.env` file in the root directory:

```
NVIDIA_API_KEY=your_nvidia_api_key_here
```

> **Important:** Never commit your `.env` file or API keys to GitHub. Add `.env` to your `.gitignore`.

### 4. Add your PDF documents

Place the PDF files you want to query inside a folder called `us_census/` in the root directory. The app loads all PDFs from this directory.

### 5. Run the test script (optional)

```bash
python app.py
```

This sends a simple hello message to LLaMA 3 70B and streams the response to your terminal.

### 6. Launch the Streamlit app

```bash
streamlit run app1.py
```

The app will open at `http://localhost:8501`

---

## How It Works

1. Click **Documents Embedding** to load and process your PDFs into a FAISS vector store using NVIDIA Embeddings.
2. Type a question in the input box.
3. LangChain retrieves the most relevant document chunks from the vector store.
4. The retrieved context is passed to **LLaMA 3 70B via NVIDIA NIM** to generate an accurate answer.
5. The answer is displayed along with the matching document excerpts in an expandable panel.

---

## Example

> **Question:** What was the uninsured rate in Texas in 2022?
>
> **Answer:** According to the documents, the uninsured rate in Texas in 2022 was 16.6 percent...

---

## Dependencies

```
openai
langchain_nvidia_ai_endpoints
langchain_community
faiss-cpu
python-dotenv
streamlit
pypdf
```

---

## Security Note

Never expose your API keys in code or commit them to version control. Always use environment variables and a `.env` file. If you have accidentally committed an API key, revoke it immediately from your NVIDIA dashboard and generate a new one.

---

## Author

**Akshay Pisal** — [LinkedIn](https://linkedin.com/in/akshaypisal) | [GitHub](https://github.com/akshaypisal)
