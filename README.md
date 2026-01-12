# intelligent-study-assistant..
AI-powered study assistant using LLMs
# 🧠 Intelligent Study Assistant

**Intelligent Study Assistant** automatically generates study materials from textbook summaries or chapters using AI.

---

## Features
- Extracts **core ideas** from chapters
- Compresses ideas into **conceptual bullets**
- Synthesizes a **clear final summary**
- Generates:
  - **Flashcards** (Q&A style)
  - **Key terms**
  - **Exam questions**
  - **Study insights** (concept maps, common mistakes, what to study next)
- User-friendly **Gradio interface** with tabs

---

## How to Use

### Option 1: Run in Google Colab
1. Open the Colab notebook included in this repo.
2. Run all cells sequentially.
3. Paste your summary in the input box.
4. Click **Generate Study Material** and explore the outputs in the tabs.

### Option 2: Run Locally
1. Install required packages:
```bash
pip install gradio nltk groq


export GROQ_API_KEY="your_api_key_here"  # Linux/Mac
set GROQ_API_KEY="your_api_key_here"     # Windows

textbook-study-assistant/
│
├─ Chapter 1 and 2.txt       # Example input chapters
├─ study_assistant.ipynb     # Colab notebook with full pipeline
├─ requirements.txt          # Python dependencies
├─ README.md                 # Project documentation

