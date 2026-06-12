# LangSmith Learning & Practice

This repository contains my hands-on practice with LangSmith, LangChain, and Google's Gemini models.

## Topics Covered

- LangSmith setup and tracing
- Environment variable configuration
- LangChain integration with Gemini
- Creating prompt templates
- Pushing prompts to LangSmith Hub
- Pulling prompts from LangSmith Hub
- Dynamic prompt formatting
- LLM invocation using Gemini

## Technologies Used

- Python
- LangSmith
- LangChain
- Google Gemini
- Jupyter Notebook

## Project Workflow

### 1. Configure API Keys

```python
os.environ["LANGSMITH_API_KEY"] = "YOUR_API_KEY"
os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY"
```

### 2. Enable LangSmith Tracing

```python
os.environ["LANGSMITH_TRACING"] = "true"
```

### 3. Create a Prompt Template

```python
prompt = ChatPromptTemplate.from_template(
    "Tell me a brief {style} joke about {topic}."
)
```

### 4. Push Prompt to LangSmith

```python
url = client.push_prompt(
    "gemini-joke-generator",
    object=chain
)
```

### 5. Pull Prompt from LangSmith

```python
prompt = client.pull_prompt(
    "gemini-joke-generator"
)
```

### 6. Generate Response

```python
response = llm.invoke(joke_prompt)
```

## Learning Outcomes

Through this project I learned:

- How LangSmith tracks and monitors LLM applications.
- How prompt versioning works.
- How to store prompts in LangSmith Hub.
- How to retrieve and reuse prompts.
- How LangChain integrates with Gemini models.
- How tracing helps debug LLM workflows.

## Installation

```bash
pip install langsmith
pip install langchain
pip install langchain-google-genai
```

## Author

Meghana Ravalkol