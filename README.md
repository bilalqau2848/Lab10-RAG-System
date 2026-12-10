# Lab 10 – Retrieval Augmented Generation (RAG) System

## Project Overview
This project implements a simple Retrieval Augmented Generation (RAG) system using LangChain and Gemini. The system retrieves relevant information from company policy documents and uses it to generate context-based answers.

## Objectives
- Load and process multiple text documents.
- Split documents into smaller chunks.
- Implement keyword-based document retrieval.
- Build a RAG question-answering pipeline.
- Test questions using company policy documents.
- Compare responses with and without RAG.
- Handle questions whose answers are not available in the documents.

## Technologies Used
- Python
- LangChain
- LangChain Community
- LangChain Text Splitters
- Gemini API
- Kaggle Notebook

## Project Structure
```text
Lab10-RAG-System/
│
├── week10-rag-system.ipynb
└── README.md
```

## Documents Used
The project uses three sample company policy documents:

1. `hr_policy.txt` – Human Resources policies.
2. `benefits.txt` – Employee benefits information.
3. `it_policy.txt` – IT and security policies.

## Implementation
The project includes the following steps:

1. Installing required libraries.
2. Creating sample company policy documents.
3. Loading documents using LangChain.
4. Splitting documents into chunks.
5. Implementing keyword-based search.
6. Initializing the Gemini language model.
7. Building the RAG question-answering function.
8. Testing questions using retrieved context.
9. Comparing answers with and without RAG.

## Key Results
- Successfully loaded 3 documents.
- Generated 3 text chunks.
- Implemented a working keyword-based search function.
- Built and tested the RAG pipeline.
- Retrieved accurate answers from the provided policy documents.
- Correctly identified questions whose answers were not available in the documents.
- Observed improved context-based responses when using RAG.

## Conclusion
This project demonstrates how Retrieval Augmented Generation combines document retrieval with a language model to produce context-based answers. The system reduces unsupported responses by grounding its answers in the available company policy documents.

## Author
MPhil Student  
Course: Artificial Intelligence  
Lab: Week 10
