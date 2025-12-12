# GenAI_RAG_pipeline
---
This project applies Generative AI and Retrieval-Augmented Generation (RAG) to build a system that retrieves information from a PDF and uses it to generate accurate, context-based answers. I selected Rich Dad Poor Dad, one of my favorite finance books, because it provides clear, practical lessons that allow the RAG pipeline to show how retrieval improves answer quality.

The main objectives are to load the PDF, split it into text chunks, create embeddings, store them in a FAISS vector database, and use a generative model to answer questions using the retrieved context. The project also compares RAG-generated answers with generic model responses to highlight the value of grounding outputs in actual document content.
