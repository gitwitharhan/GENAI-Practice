<div align="center">
  <h1>🌱 Gen AI Learning Notebook 🌱</h1>
  <p><i>My personal practice repository for exploring Generative AI, Large Language Models (LLMs), and Langchain basics!</i></p>
  
  ![Python](https://img.shields.io/badge/Python-3.9+-blue.svg?style=for-the-badge&logo=python&logoColor=white)
  ![Langchain](https://img.shields.io/badge/Langchain-orange.svg?style=for-the-badge&logo=chainlink&logoColor=white)
  ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B.svg?style=for-the-badge&logo=streamlit&logoColor=white)
  ![Mistral](https://img.shields.io/badge/Mistral_AI-221E20?style=for-the-badge&logo=mistral&logoColor=white)
  ![OpenAI](https://img.shields.io/badge/OpenAI-412991.svg?style=for-the-badge&logo=openai&logoColor=white)

</div>

---

## 👋 About This Repository

Welcome! This is a **learning project** where I am practicing and experimenting with Generative AI concepts. It contains small scripts and mini-applications that helped me understand how to work with LLMs, prompt engineering, and basic vector embeddings using the Langchain framework.

Nothing enterprise-level here—just some cool basic experiments that I built to get my hands dirty with AI! 🚀

---

## 📂 Mini-Projects & Experiments

<details>
<summary><b>🎬 CineSage: Basic Data Extraction</b></summary>
<br>

**Path:** `CineSage/` <br>
*Testing out how LLMs can extract structured data from text.*

- **UI Version (`UICore.py`):** A small **Streamlit** app to paste a movie description and extract its details.
- **Backend (`core.py`):** Practicing with Langchain's `PydanticOutputParser` to force the Mistral model to return a structured Python `Movie` schema.
</details>

<details>
<summary><b>🤖 MoodBot: Simple Persona Chatbot</b></summary>
<br>

**Path:** `chatmodels/` <br>
*Learning how to give a chatbot a "personality" and keep track of chat history.*

- **UI Version (`UIchatbot.py`):** A basic Streamlit interface where the bot can act Angry, Funny, or Sad.
- **CLI Chat (`chatbot.py`):** A simple terminal-based version of the chatbot.
- **Other Mini-scripts:** Testing API calls to **DeepSeek-R1** using HuggingFace (`huggingface.py`).
</details>

<details>
<summary><b>🧬 Vector Embeddings Practice</b></summary>
<br>

**Path:** `embeddingmodels/` <br>
*Figuring out how embeddings work!*

- **OpenAI (`embeddings.py`):** Turning simple text sentences into number arrays using `text-embedding-3-large`.
- **HuggingFace (`huggingface_embedding.py`):** Trying out the exact same concept using open-source HuggingFace models.
</details>

---

## ⚡ Tech Stack (Learning with)

* **Framework:** Streamlit (For easy UI making)
* **Library:** Langchain & Langgraph
* **Models Tested:**
  * Mistral AI (`mistral-small-2506`)
  * OpenAI APIs
  * HuggingFace Endpoints (`deepseek-ai/DeepSeek-R1`)

---

## 🛠️ Setup (If you want to run it)

If you'd like to check out these scripts locally, here's how to do it:

### 1. Clone
```bash
git clone https://github.com/your-username/gen-ai-practice.git
cd gen-ai-practice
```

### 2. Install
```bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. API Keys 🔑
You will need to create a `.env` file in the main folder to provide the APIs for the scripts to run:
```env
MISTRAL_API_KEY="your_mistral_key_here"
OPENAI_API_KEY="your_openai_key_here"
HUGGINGFACEHUB_API_TOKEN="your_huggingface_token_here"
```

---

## 🎮 Running the Streamlit Apps

Try out the mini web apps using Streamlit:

**CineSage Extractor:**
```bash
streamlit run CineSage/UICore.py
```

**Mood Chatbot:**
```bash
streamlit run chatmodels/UIchatbot.py
```

---

<div align="center">
  <p><b>Just a student experimenting with AI. Thanks for stopping by! 🚀</b></p>
</div>
