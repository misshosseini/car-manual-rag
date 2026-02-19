# 🔧 Car Manual RAG Assistant

This project implements a **Retrieval-Augmented Generation (RAG)** system to answer questions from a car manual HTML document using **OpenAI GPT-4o-mini**.  
It allows users to quickly understand vehicle warnings and maintenance instructions by retrieving relevant information from the manual.

## 📄 Dataset / Input Document

The system uses a car manual HTML file (`data/mg-zs-warning-messages.html`) containing:

- Gasoline Particulate Filter warnings  
- Maintenance instructions  
- Vehicle system alerts  

The manual is stored in the `data/` folder and loaded directly in the pipeline.

## 🧠 Model Architecture

The architecture combines:

- **OpenAI Embeddings (`text-embedding-3-small`)** to vectorize text chunks  
- **Chroma Vector Store** to store and retrieve relevant text  
- **GPT-4o-mini** to generate concise answers based on the retrieved context  

## ⚙️ Processing Pipeline

1. Load the car manual HTML using `UnstructuredHTMLLoader`.  
2. Split text into manageable chunks using `RecursiveCharacterTextSplitter`.  
3. Embed chunks and store them in the **Chroma vector store**.  
4. Set up a **Retriever** to fetch relevant chunks for each user query.  
5. Feed retrieved context into **GPT-4o-mini** to produce concise answers.

## 📈 Example Query

```python
query = "The Gasoline Particular Filter Full warning has appeared. What does this mean and what should I do about it?"
answer = rag_chain.run(query)
print(answer)
