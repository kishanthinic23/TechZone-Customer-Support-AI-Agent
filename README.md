# TechZone – AI-Powered Customer Support Agent 🤖

## About the Project

Have you ever had to wait a long time just to get an answer to a simple customer support question? That's the problem I wanted to address with this project.

**TechZone Customer Support AI Agent** is an AI-powered customer support system built using n8n. It helps customers get quick answers to their questions using company FAQ documents. When the AI cannot find a suitable answer or a customer needs additional assistance, it can escalate the issue to the human support team through Gmail.

My goal with this project was to create a simple and useful support system that combines AI automation with human assistance.

## What Can It Do?

- 💬 **Answer Customer Questions:** Provides answers based on the available TechZone FAQ.
- 🔍 **Find Relevant Information:** Uses vector search to retrieve information related to customer queries.
- 🧠 **Understand Customer Queries:** Uses Google Gemini to process questions and generate responses.
- 📧 **Escalate Issues:** Sends emails to the support team when human assistance is needed.
- 🤝 **Connect AI with Human Support:** Makes sure customers can receive additional help when the AI cannot resolve their issues.

## Technologies Used

- n8n – Workflow automation
- Google Gemini – AI-powered responses
- Google Sheets – FAQ data storage
- Simple Vector Store – Information retrieval
- Google Gemini Embeddings – Text embeddings
- Gmail – Customer support escalation

## How It Works

The project uses two main workflows:

**1. FAQ Ingestion Workflow**

Collects FAQ information from Google Sheets, converts it into documents, generates embeddings, and stores the information in a vector database.

**2. Customer Support Workflow**

Receives customer messages, searches the stored FAQ information, and uses Google Gemini to generate relevant answers. If the issue needs human attention, it sends an escalation email through Gmail.

## What I Learned

Building this project helped me understand how AI agents, vector databases, embeddings, and workflow automation can work together. It also gave me practical experience connecting different services to create an automated customer support solution.

## Future Improvements

- Expand the FAQ knowledge base.
- Maintain a customer complaint history.
- Add a Google Sheets escalation log.
- Improve conversation memory and customer experience.
- Integrate a persistent vector database.

---

**Built with curiosity and a passion for exploring AI automation. 🚀**
