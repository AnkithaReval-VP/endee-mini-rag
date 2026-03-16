# AI PDF Question Answering (Mini RAG)
This project demonstrates a simple Retrieval Augmented Generation (RAG) workflow.

## Project Workflow
1. Load PDF document
2. Extract text from PDF
3. Split text into smaller chunks
4. Convert chunks into vector embeddings
5. Perform semantic similarity search
6. Retrieve most relevant answer

## Tech Stack
Python
Sentence Transformers
PyPDF2
Numpy

## Use of Endee Vector Database

Endee is designed as a high-performance vector database for storing and retrieving embeddings efficiently.

In this project, embeddings represent semantic meaning of text chunks extracted from the PDF. These embeddings can be stored in a vector database such as Endee and searched using similarity metrics to retrieve relevant information.

This demonstrates how vector databases enable semantic search in modern AI systems.

## Setup Instructions

1. Clone the repository

git clone https://github.com/AnkithaReval-VP/endee-mini-rag

2. Install dependencies

pip install -r requirements.txt

3. Run the project

python app.py

