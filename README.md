# Agnos_test

# 🏥 AI Medical Chatbot with RAG

This project is a **Retrieval-Augmented Generation (RAG) Medical Chatbot**.  
It uses **forum Q&A data**, a **vector store (FAISS)**, and a **quantized Llama-3.1-8B model** to provide context-aware answers with medical disclaimers.

---

## 🚀 How to Run

### 1. Scraping the Dataset
- First, run **`webscrap.py`** and **`forumscrap.py`**  
- These scripts will collect forum data and generate a JSON file (`posts_with_content.json`)  

---

### 2. Recommended Environment
- Best to run on **Google Colab (T4 GPU or higher)**  
- If running locally, **remove `!`** before pip install commands in the notebook  

---

### 3. Preparing the Dataset
- On Colab: **drag `posts_with_content.json`** (created from the scraping step) into the Colab working folder  
- The chatbot requires this file to build its vector store  

---

### 4. Running the Notebook
- Run all cells in the notebook **from top to bottom**  
- Setup will take around **10–15 minutes** depending on your environment  

---

### 5. Asking Questions
- In the **last cell**, you can change the `question` variable  

---

- **`model_streamlit.py`**  
  - ⚠️ Experimental file that **tries to build a Streamlit interface**  
  - Currently **buggy and cannot be used**  
  - You can still check the code for reference  

