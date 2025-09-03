# RAG (Retrieval-Augmented Generation) with LangChain

This repository contains a Jupyter Notebook that demonstrates how to implement a **RAG (Retrieval-Augmented Generation)** system using **LangChain**. The project uses the transcript of a YouTube video as the knowledge base to answer questions about its content.

---

## What is RAG?

**Retrieval-Augmented Generation (RAG)** is a technique that enhances the capabilities of large language models (LLMs) by providing them with specific, external information (the *retrieval* part) before they generate a response (the *generation* part).  

This approach allows the LLM to provide more accurate and up-to-date answers by grounding its knowledge in a given context, rather than relying solely on its pre-trained data.

In this project, we are essentially building a **custom knowledge base from a video transcript**. When a user asks a question:

1. We **retrieve** the most relevant pieces of information from the transcript.  
2. We **augment** the LLM's prompt with this context.  
3. The LLM then generates a **well-informed and targeted answer**.

---

## Prerequisites

Before running the notebook, ensure you have:

- **Python**: Version 3.7 or newer  
- **OpenAI API Key**: [Get it here](https://platform.openai.com/)

---

## Installation

Install all required libraries:

```bash
pip install -q youtube-transcript-api langchain-community langchain-openai faiss-cpu tiktoken python-dotenv
