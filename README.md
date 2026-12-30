# Waste Segregation & Municipal Policy Assistant

A notebook-based AI learning project for waste segregation and municipal waste-management guidance. It uses retrieval-augmented generation (RAG) over user-supplied policy PDFs and includes an interactive quiz for practicing waste classification and disposal concepts.

## Overview

- Load and split PDF policy documents into overlapping text chunks.
- Create embeddings with IBM Slate through watsonx.ai and index them in Chroma.
- Retrieve relevant passages and generate context-informed answers using Llama 3.3 through watsonx.ai.
- Show source filenames and retrieval information for answers.
- Generate practice questions and keep quiz scores in a Gradio interface.

## Architecture

```text
Policy PDFs -> PDF loader -> Text chunks -> IBM Slate embeddings -> Chroma
                                                                      |
Question -> Retrieval -> Context + question -> watsonx.ai Llama -> Answer
                                                                       
Quiz interface -> Generated questions -> Answer evaluation -> Score
```

## Getting started

1. Open [the project notebook](Waste%20Segregation%20%26%20Municipal%20Policy%20Assistant.ipynb) in Google Colab.
2. Run the dependency installation cell.
3. Add `WATSONX_API_KEY` and `WATSONX_PROJECT_ID` to **Colab Secrets**, and configure the watsonx.ai region if needed. Never commit API keys or private documents.
4. Upload appropriate waste-management policy PDFs that you have permission to use.
5. Run the document loading, embedding and generation cells in order, then the quiz interface.

The notebook requires valid watsonx.ai access, available models and internet connectivity. Dependencies may need updating for the current Colab environment. Retrieved passages are only as reliable and current as the source documents provided.

## Project status

Educational prototype, not a deployed municipal service or an official source of legal or disposal advice. The notebook source has been reviewed for this README; live cloud execution has not been re-tested. Check applicable official municipal instructions for specific disposal decisions.

## Technology stack

Python · Google Colab · IBM watsonx.ai · LangChain · Chroma · PyPDF · Gradio · IBM Slate · Llama
