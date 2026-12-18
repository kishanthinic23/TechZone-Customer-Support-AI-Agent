# TechZone – AI-Powered Customer Support Agent 🤖

## About the Project

Customer support is an important part of every business. However, answering repeated questions and handling customer issues manually can take time.

To make this process easier, I developed **TechZone – AI-Powered Customer Support Agent** using n8n and Google Gemini.

This project helps customers get quick answers using company FAQs. When the AI cannot find the required information or a customer needs additional assistance, it sends an escalation email to the human support team through Gmail.

The project consists of two connected workflows that work together to provide an automated customer support experience.

---

## Project Workflows

### 1. FAQ Ingestion Workflow 📚

This workflow prepares the company's FAQ information so the AI Agent can use it when answering customer questions.

**How it works:**

- Retrieves FAQ questions and answers from Google Sheets.
- Converts the information into documents.
- Uses Google Gemini Embeddings to generate text embeddings.
- Stores the embeddings in a Simple Vector Store.

**Purpose:**

This workflow creates the knowledge base for the customer support chatbot, allowing it to retrieve relevant information based on customer queries.

### 2. Customer Support Workflow 💬

This workflow handles customer conversations and provides assistance using Google Gemini.

**How it works:**

- Receives customer messages through the n8n Chat Trigger.
- Uses the AI Agent to understand customer questions.
- Searches the Simple Vector Store for relevant FAQ information.
- Generates responses using Google Gemini.
- Sends escalation emails through Gmail when human assistance is required.

**Purpose:**

This workflow connects automated AI responses with human support, helping customers receive assistance even when their questions cannot be resolved using the available FAQ.

---

## Key Features

- 💬 Automated customer conversations.
- 📚 FAQ-based question answering.
- 🔍 Semantic search using vector embeddings.
- 🧠 AI-powered responses using Google Gemini.
- 📧 Automatic email escalation through Gmail.
- 🤝 Human support for unresolved customer issues.

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI-powered responses |
| Google Sheets | FAQ data storage |
| Google Gemini Embeddings | Text embeddings |
| Simple Vector Store | FAQ information retrieval |
| Gmail | Customer support escalation |

## What I Learned

Building this project helped me understand how AI agents, prompt engineering, embeddings, vector databases, and workflow automation work together.

I also gained practical experience integrating different applications and creating an AI-powered solution for a real-world customer support scenario.

## Future Improvements

- Expand the FAQ knowledge base.
- Maintain customer conversation history.
- Store escalation records in Google Sheets.
- Integrate a persistent vector database.
- Improve the chatbot with additional customer support features.

---
