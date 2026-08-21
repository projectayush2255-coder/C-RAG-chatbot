# 💬 C++ RAG Chatbot using Ollama

A simple **Retrieval-Augmented Generation (RAG) chatbot for C++** built using **Python, Streamlit, LangChain, FAISS, HuggingFace Embeddings, and Ollama**.

The chatbot retrieves relevant information from a local `C++_Introduction.txt` document and uses the **Gemma 2 2B** model through Ollama to generate answers based on the retrieved context.

---

## 🚀 Features

* 💬 Interactive Streamlit chatbot interface
* 📚 Uses a custom C++ knowledge document
* 🔎 Semantic similarity search using FAISS
* 🧠 HuggingFace `all-MiniLM-L6-v2` embeddings
* 🤖 Local LLM inference using Ollama
* ⚡ Uses `gemma2:2b` for response generation
* 🔐 Runs locally without requiring an external API key
* 📖 Displays the retrieved context used to generate the answer

---

## 🛠️ Technologies Used

| Technology            | Purpose                               |
| --------------------- | ------------------------------------- |
| Python                | Main programming language             |
| Streamlit             | Web application interface             |
| LangChain             | RAG application framework             |
| FAISS                 | Vector database and similarity search |
| HuggingFace           | Text embeddings                       |
| Sentence Transformers | Embedding model                       |
| Ollama                | Local LLM execution                   |
| Gemma 2 2B            | Language model                        |

---

## 🧠 How RAG Works

This project follows a simple Retrieval-Augmented Generation pipeline:

```text
                 C++_Introduction.txt
                         │
                         ▼
                   Load Document
                         │
                         ▼
                  Split into Chunks
                         │
                         ▼
              HuggingFace Embeddings
                         │
                         ▼
                    FAISS Database
                         │
                         ▼
                    User Question
                         │
                         ▼
                 Similarity Search
                         │
                         ▼
                Top Relevant Chunks
                         │
                         ▼
                Context + Question
                         │
                         ▼
                  Ollama / Gemma 2
                         │
                         ▼
                   Generated Answer
```

---

## 📁 Project Structure

```text
C++-RAG-Chatbot/
│
├── app.py
├── C++_Introduction.txt
├── README.md
└── requirements.txt
```

### File Description

* **`app.py`** — Main Streamlit application.
* **`C++_Introduction.txt`** — Knowledge base containing C++ information.
* **`requirements.txt`** — Python dependencies required for the project.
* **`README.md`** — Project documentation.

---

## ⚙️ Requirements

Before running the project, make sure you have:

* Python 3.9+
* Ollama
* Git
* VS Code or another Python IDE

---

## 📥 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/C++-RAG-Chatbot.git
```

Go into the project directory:

```bash
cd C++-RAG-Chatbot
```

---

### 2. Create a Virtual Environment

Windows:

```powershell
python -m venv .venv
```

Activate it:

```powershell
.venv\Scripts\activate
```

---

### 3. Install Python Dependencies

Install the required packages:

```powershell
pip install -r requirements.txt
```

If you don't have a `requirements.txt` file yet, install them manually:

```powershell
pip install streamlit langchain langchain-community langchain-text-splitters langchain-huggingface langchain-ollama faiss-cpu sentence-transformers
```

---

## 🤖 Set Up Ollama

Install Ollama and make sure it is available from your terminal.

Check the installation:

```powershell
ollama --version
```

Download the Gemma 2 2B model:

```powershell
ollama pull gemma2:2b
```

Check that the model is available:

```powershell
ollama list
```

You should see something similar to:

```text
NAME
gemma2:2b
```

You can also test the model:

```powershell
ollama run gemma2:2b
```

---

## ▶️ Run the Application

From the project directory, run:

```powershell
python -m streamlit run app.py
```

Streamlit will start the application and provide a local URL such as:

```text
http://localhost:8501
```

Open the URL in your browser.

---

## 💬 Example

Enter a question such as:

```text
What is C++?
```

or:

```text
What are the features of C++?
```

or:

```text
What is object-oriented programming in C++?
```

The application will:

1. Receive the user's question.
2. Search the FAISS vector database.
3. Retrieve the three most relevant document chunks.
4. Send the retrieved context and question to Gemma 2.
5. Generate an answer.
6. Display the answer in Streamlit.

---

## 🔍 Retrieval Process

The application uses:

```python
HuggingFaceEmbeddings(
    model_name="all-MiniLM-L6-v2"
)
```

to convert the C++ document chunks into numerical vectors.

FAISS then performs similarity search to find the most relevant chunks for the user's question.

The application retrieves:

```python
docs = db.similarity_search(query, k=3)
```

This means the **top 3 relevant chunks** are provided as context to the LLM.

---

## 🤖 LLM

This project uses:

```text
Gemma 2 2B
```

through Ollama.

The model is run locally, allowing the application to generate responses without sending the question to a cloud-based LLM API.

---

## 🔐 Privacy

The project is designed to run locally.

Your:

* Questions
* C++ document
* Embeddings
* FAISS database
* LLM inference

can all be processed on your local machine.

---

## ⚠️ Troubleshooting

### Ollama is not responding

Check whether Ollama is installed:

```powershell
ollama --version
```

Check available models:

```powershell
ollama list
```

Try running the model directly:

```powershell
ollama run gemma2:2b
```

Then restart Streamlit:

```powershell
python -m streamlit run app.py
```

---

### Streamlit command not found

Instead of:

```powershell
streamlit run app.py
```

use:

```powershell
python -m streamlit run app.py
```

This is especially useful when Streamlit is installed inside a virtual environment.

---

### `C++_Introduction.txt` not found

Make sure the file is in the same directory as `app.py`:

```text
C++-RAG-Chatbot/
│
├── app.py
└── C++_Introduction.txt
```

---

## 🔮 Future Improvements

Possible improvements for this project include:

* 💾 Persistent FAISS vector database
* 📄 Support for PDF and multiple document formats
* 💬 Chat history
* 🎨 Improved Streamlit UI
* 🔄 Streaming LLM responses
* 📊 Retrieval similarity scores
* 🧩 Support for multiple programming languages
* 📝 Code-generation capabilities
* 🔍 Better document chunking
* 🌐 Deployment to a cloud platform

---

## 🎯 Learning Objectives

This project demonstrates how to build a basic RAG application and understand the interaction between:

```text
Documents
   ↓
Embeddings
   ↓
Vector Database
   ↓
Semantic Search
   ↓
Retrieved Context
   ↓
Large Language Model
   ↓
Answer
```

It is useful for learning the fundamentals of **Generative AI, RAG, vector databases, embeddings, LangChain, and local LLMs**.

---

## 👨‍💻 Author

**Ayush**

Built as a learning project to explore **Generative AI and Retrieval-Augmented Generation using C++ documentation**.

---

## ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub!
