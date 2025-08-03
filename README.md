# Essay Evaluation Using LangGraph and LangChain + Ollama

This project demonstrates how to build a **parallel essay evaluation workflow** using `LangGraph`, `LangChain`, and an Ollama-supported LLM (`mistral`) to assess essays on multiple criteria including:

- Language Quality
- Depth of Analysis
- Clarity of Thought

It uses structured output models (`pydantic`) for consistent and reliable feedback and scoring.

---

### 📂 Files

- `llms_langgraph.ipynb`: Contains the implementation of a LangGraph workflow to evaluate essays in parallel across multiple dimensions and provide summarized feedback.
- `prompt_chaining.ipynb`: (Assumed) Demonstrates how to chain prompts for structured tasks using LangChain and Ollama.

---

### ⚙️ Setup Instructions

1. Install the required packages:
   ```bash
   pip install langgraph langchain langchain_ollama pydantic
  
2 Make sure Ollama is installed and running locally:

Install Ollama

Pull the mistral model:
```
bash
ollama pull mistral
```

### 🧠 How it Works
Essay Structure Evaluation
A Pydantic model (Evaluation_schema) defines the expected structured output: feedback and a score (1–10).

The LLM (mistral) is wrapped using .with_structured_output() to ensure it adheres to the schema.

LangGraph Workflow
A parallel evaluation pipeline is built using LangGraph with the following structure:

START

 ├── evaluate_language
 
 ├── evaluate_analysis
 
 ├── evaluate_thought
 
 └──→ final_eval → END
 
Each of the three evaluation nodes runs in parallel, and the final node:

  Summarizes the feedback

  Computes the average score

### 📝 Example Essay (Bad Essay Sample)
An intentionally flawed essay is provided (bad_essay) to showcase how the pipeline can detect and give constructive feedback on:

Grammar and language

Logical flow and depth

Clarity and expression

### 🖨️ Sample Output
The system outputs:

Individual feedback and score for each evaluation axis

A synthesized overall feedback

The average score

### 🧩 Dependencies
Python ≥ 3.8

langchain

langchain_ollama

langgraph

pydantic

ollama (local LLM runner)

### 🙌 Credits
Built using:

LangChain

LangGraph

Ollama

### 📌 Note
Make sure to update the bad_essay or input new essays to test with real or student-written content.
