# 📄 PDF RAG Chatbot

Ask questions from any PDF using AI — 
no hallucinations, only document-grounded answers.


## ⚙️ How it Works
1. Upload PDF → saved to server
2. Document loaded & split into chunks
3. Chunks converted to vector embeddings
4. User asks question → question embedded
5. Similarity search finds most relevant chunks
6. Context + question sent to LLM
7. Precise, grounded answer returned

## 🛠️ Tech Stack
- Python + Streamlit (UI)
- LangChain (RAG pipeline)
- HuggingFace Embeddings (all-MiniLM-L6-v2)
- Groq API — Llama 3.3 70B (LLM)
- LangChain InMemoryVectorStore

## 🚀 Run Locally
git clone https://github.com/sairamadrangi/pdf-rag-chatbot
pip install -r requirements.txt
streamlit run app.py

## 🔑 Environment Variables
Create a .env file:
GROQ_API_KEY=your_key_here
