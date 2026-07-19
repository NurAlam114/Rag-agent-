# Rag-agent-
customer support for company

# RAG-Based AI Customer Support System (n8n)

## Project Overview

This project is a Retrieval-Augmented Generation (RAG) based AI Customer Support System built with n8n.

The system stores company knowledge in Pinecone and uses AI to answer customer questions. Users submit their queries through a Lovable form, and the AI retrieves relevant information from the knowledge base before sending an email response.

---

## Technologies Used

- n8n
- Google Drive
- Google Gemini
- Pinecone
- Gmail
- Lovable
- Webhook

---

# Workflow 1 – Google Drive to Pinecone Knowledge Base


Purpose:
Store company knowledge into Pinecone.

Flow:

Google Drive (Google Docs)
→ Google Gemini Embeddings
→ Pinecone Vector Database

Description:

- Reads company information from Google Docs.
- Converts the text into vector embeddings using Google Gemini Embeddings.
- Stores the vectors in Pinecone for future retrieval.

This workflow only needs to run when the knowledge base is created or updated.

---

# Workflow 2 – Loveable Form to RAG Email

Purpose:
Answer customer questions using the stored knowledge.

Flow:

Lovable Form
→ Webhook
→ AI Agent
→ Pinecone
→ Google Gemini
→ Gmail

Description:

- Receives customer queries from a Lovable form.
- Uses Pinecone to retrieve relevant company information.
- Google Gemini generates an answer based on the retrieved information.
- Sends the response to the customer's email using Gmail.

This workflow runs whenever a customer submits a query.

---

## Project Architecture

Workflow 1: Google Drive to Pinecone Knowledge Base


Google Docs
→ Gemini Embeddings
→ Pinecone

Workflow 2:

Lovable Form
→ Webhook
→ AI Agent
→ Pinecone
→ Gemini
→ Gmail

---

## Features

- RAG-based AI customer support
- Google Drive knowledge base
- Pinecone vector search
- Google Gemini AI responses
- Automated email replies
- n8n workflow automation

---

## Repository Contents

- workflow1-knowledge-ingestion.json
- workflow2-rag-customer-support.json
- README.md

---

## Author

Developed as part of an AI Automation & RAG Assignment using n8n.
