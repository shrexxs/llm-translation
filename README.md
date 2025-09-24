# 🌍 LLM Translation App using LangChain & Google Gemini

A simple, interactive multilingual translation app powered by [LangChain](https://github.com/langchain-ai/langchain) and [Google Gemini](https://ai.google.dev/gemini-api/docs/). This project demonstrates how to leverage LLMs for real-time language translation with customizable prompts and multiple target languages.

---

## 🚀 Features

- **Modern LLM Integration**: Uses LangChain's chat model interface with Google Gemini (`gemini-2.5-flash`).
- **Prompt Templates**: Cleanly separates system and user instructions using `SystemMessage` and `HumanMessage`.
- **Multiple Language Support**: Translate from English into French, Spanish, German, Hindi, and more!
- **Interactive Notebook**: Run and test translations directly in the notebook.
- **API Key Security**: Prompts for your Google Gemini API key for secure authentication.

---

## 📦 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shrexxs/llm-translation.git
   cd llm-translation
   ```

2. **Install required packages:**
   ```bash
   pip install -qU "langchain[google-genai]"
   ```

3. **(Optional) Create and activate a Python virtual environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows, use .venv\Scripts\activate
   ```

---

## 🔑 Setup

- **Google Gemini API Key**  
  The notebook will prompt you to enter your Google Gemini API key when you run it for the first time.  
  [Get your API key here](https://ai.google.dev/gemini-api/docs/get-api-key).

---

## 💻 Usage

1. **Open the notebook:**
   ```bash
   jupyter notebook LLM_Translation_Final.ipynb
   ```

2. **Run all cells** to install dependencies, set up the model, and test translations.

3. **Try translating!**  
   The notebook includes:
   - Hardcoded examples (English → Spanish, German, Hindi)
   - An interactive input cell for custom translation:
     - Enter the English text
     - Specify the target language (e.g., French, Spanish, German, Hindi)
     - View the translation instantly!

---

## 🧑‍💻 Example

```python
print(translate_text("Good morning!", "Spanish"))
# Output: ¡Buenos días!

print(translate_text("How are you?", "German"))
# Output: Wie geht es dir?
```

---

## 📝 Project Highlights

- Developed a **multilingual translation app** using LangChain and Google Gemini LLMs.
- Implemented **prompt templates** for structured LLM instructions.
- Built a flexible `translate_text` function for dynamic translations.
- Included an interactive notebook cell for user-driven translation.
- Explored LLM workflows and prompt engineering with LangChain.

---

## 📄 License

This project is under the [MIT License](LICENSE).

---

## 🤝 Contributions

Contributions, issues, and feature requests are welcome!  
Feel free to fork the repo and submit a pull request.

---

## 📬 Contact

For questions, connect with [shrexxs](https://github.com/shrexxs).