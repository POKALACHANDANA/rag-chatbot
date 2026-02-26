# 📄 RAG Chatbot — Chat with your PDF

An AI-powered chatbot that lets you upload any PDF and have a conversation with it!

## 🚀 Live Demo
[Click here to try it](your-streamlit-link-here)

## 🤖 How it works
1. Upload any PDF document
2. The app splits it into chunks and converts them into embeddings
3. When you ask a question, it finds the most relevant chunks
4. Sends them to LLaMA 3 (via Groq API) to generate an answer

## 🛠️ Tech Stack
- **LangChain** — RAG pipeline
- **Groq API** — LLaMA 3 language model (free)
- **FAISS** — Vector database for storing embeddings
- **Sentence Transformers** — Text embeddings
- **Streamlit** — Web interface
- **Python** — Backend

## ⚙️ Run Locally

Clone the repo
```
git clone https://github.com/YOURUSERNAME/rag-chatbot.git
cd rag-chatbot
```

Install dependencies
```
pip install -r requirements.txt
```

Add your Groq API key in a .env file
```
GROQ_API_KEY=your_key_here
```

Run the app
```
streamlit run app.py
```

## 🔑 Get Free API Key
Get your free Groq API key at [console.groq.com](https://console.groq.com)
