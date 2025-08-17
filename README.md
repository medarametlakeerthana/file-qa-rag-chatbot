# 📄 File QA RAG Chatbot 🤖

An interactive **Streamlit chatbot** that lets you upload **PDF files** and ask natural language questions.  
The app uses **LangChain, ChromaDB, and GPT-4o-mini** to perform **Retrieval-Augmented Generation (RAG)**.

---

## 🚀 Features
- 📂 Upload multiple PDFs
- 🔍 Split documents into chunks and generate embeddings
- 🧠 Store & retrieve chunks using **ChromaDB**
- 💬 Chat with GPT-4o-mini using context from your PDFs
- 📊 Displays sources (top 3 docs) for transparency

---

## 🛠️ Installation
Clone the repo and install dependencies:
```bash
git clone https://github.com/<your-username>/file-qa-rag-chatbot.git
cd file-qa-rag-chatbot
pip install -r requirements.txt

----
Run the App
Start the Streamlit app:
streamlit run app.py
