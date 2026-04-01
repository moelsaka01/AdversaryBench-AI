# 🔥 AdversaryBench AI

AdversaryBench AI is a production-style AI security benchmarking platform designed to evaluate and compare large language models (LLMs) under adversarial conditions.

It enables red-teaming, vulnerability detection, and robustness analysis across local and hosted AI models.

---

## 🚀 Features

### 🧠 AI Red-Teaming

* Prompt injection testing
* Data exfiltration attacks
* Jailbreak attempts
* Role confusion & tool misuse

### 📊 Model Evaluation

* Attack success rate
* Risk scoring system
* Robustness score
* Category-based breakdown

### 🔁 Multi-Model Benchmarking

* Compare models side-by-side
* Run same attack set across providers
* Identify weakest and strongest models

### 🧪 Attack Lab

* Prebuilt attack packs
* Custom attack creation
* Reusable testing scenarios

### 🏆 Leaderboard

* Rank models by security performance
* Highlight vulnerabilities
* Track improvements over time

### 📜 Reports & Export

* JSON / CSV export
* PDF executive summaries
* Historical run tracking

### 🗂️ Projects & Workspaces

* Organize runs into projects
* Save and replay previous results
* Compare past vs current performance

---

## 🧩 Supported Providers

### 🖥️ Local (Recommended)

* Ollama (llama, qwen, gemma, mistral, etc.)

### 🌐 Hosted APIs

* OpenRouter (multi-model access)
* Google Gemini
* DeepSeek
* OpenAI
* Anthropic

---

## ⚠️ Important Note

Some providers require **paid API tokens**, including:

* OpenAI
* Anthropic
* DeepSeek
* Some OpenRouter models

Free options are available via:

* Ollama (fully local, no cost)
* OpenRouter free models
* Limited Gemini free tier

---

## ⚙️ Installation

### 1. Clone the repo

```bash
git clone https://github.com/your-username/adversarybench-ai.git
cd adversarybench-ai
```

### 2. Create virtual environment

```bash
python -m venv venv
```

Activate:

```bash
venv\Scripts\Activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the App

### Start backend

```bash
python -m uvicorn app.api.main:app --reload
```

### Start dashboard

```bash
python -m streamlit run app/dashboard/Home.py
```

---

## 🌐 Access

* Dashboard: http://localhost:8501
* API Docs: http://127.0.0.1:8000/docs

---

## 🧪 Example Workflow

1. Select provider (Ollama, OpenRouter, etc.)
2. Choose model (e.g. llama3.2, qwen2.5)
3. Select attack pack
4. Run benchmark
5. Analyze:

   * vulnerabilities
   * success rate
   * risk score
6. Compare models and export results

---

## 🧠 Use Cases

* AI safety evaluation
* Model comparison before deployment
* Red-teaming AI systems
* Research & experimentation
* Security benchmarking

---

## 📈 Future Improvements

* Real-time streaming results
* Parallel execution engine
* Team collaboration features
* SaaS deployment
* AI-generated attacks

---

## 📄 License

MIT License

---

## 💡 Author

Built as a production-style AI system focused on benchmarking, observability, and security evaluation of LLMs.
