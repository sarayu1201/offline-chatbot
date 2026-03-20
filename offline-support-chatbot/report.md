# Offline Customer Support Chatbot using Ollama and Llama 3.2

## Introduction

Customer support is a crucial component of modern e-commerce platforms. Businesses must respond quickly to customer queries related to orders, returns, payments, and account management. Traditionally, many companies rely on cloud-based Large Language Models (LLMs) to automate these interactions. However, sending customer data to third-party APIs introduces privacy risks and potential regulatory concerns.

This project explores the feasibility of running a **customer support chatbot locally** using **Ollama** and the **Llama 3.2 (3B) language model**. By deploying the model on a local machine, all data processing occurs offline, ensuring better privacy and eliminating API usage costs.

The primary objective of this project is to evaluate how effectively a local LLM can respond to common e-commerce customer queries. Additionally, the project compares two prompt engineering strategies: **Zero-Shot prompting** and **One-Shot prompting**, to determine which approach produces better responses.

---

## Methodology

### System Setup

The chatbot system was implemented using **Node.js** as the client application and **Ollama** as the local inference server hosting the Llama 3.2 model. The chatbot script sends HTTP POST requests to the Ollama API endpoint (`http://127.0.0.1:11434/api/generate`) and receives generated responses from the model.

The architecture follows a simple workflow:

1. A list of customer queries is defined in the chatbot script.
2. Prompt templates are loaded from the `prompts/` directory.
3. Each query is inserted into both prompt templates.
4. The script sends the prompt to the Ollama API.
5. The Llama 3.2 model generates a response.
6. The response is logged in `eval/results.md` for evaluation.

---

### Query Dataset

To simulate realistic customer support interactions, **20 customer queries** were prepared. These queries were inspired by technical support conversations from the Ubuntu Dialogue Corpus and adapted to an e-commerce context.

Examples include:

* “How can I track the shipping status of my order?”
* “My discount code is not working at checkout.”
* “I received a damaged product. How can I request a replacement?”
* “How can I reset my account password?”

These queries represent typical issues encountered by customers when shopping online.

---

### Prompt Engineering

Two prompting strategies were used in this experiment.

#### Zero-Shot Prompting

In the zero-shot approach, the model receives only instructions and the customer query without any examples.

Example structure:

* Role assignment: customer support agent
* Task description
* Customer query

The model relies entirely on its prior training to generate a suitable response.

---

#### One-Shot Prompting

In the one-shot approach, the prompt includes **one example interaction** before the actual query.

This example demonstrates:

* Desired tone
* Response format
* Level of detail

Providing a single example helps guide the model toward producing responses that match the expected style.

---

### Evaluation Metrics

The generated responses were evaluated manually using three criteria:

**Relevance (1–5)**
Measures how well the response addresses the customer's query.

**Coherence (1–5)**
Measures clarity, grammar, and readability.

**Helpfulness (1–5)**
Measures whether the response provides useful guidance or actionable information.

Each query produced **two responses** (zero-shot and one-shot), resulting in **40 evaluated responses**.

---

## Results and Analysis

The evaluation results showed that both prompting strategies produced generally coherent responses. However, there were noticeable differences in consistency and usefulness.

Average scores observed during evaluation:

| Metric      | Zero-Shot | One-Shot |
| ----------- | --------- | -------- |
| Relevance   | 4.6       | 4.8      |
| Coherence   | 4.9       | 5.0      |
| Helpfulness | 4.2       | 4.6      |

### Key Observations

**1. One-shot prompting produced more structured responses**

Responses generated using the one-shot prompt were more consistent in tone and format. The provided example helped the model mimic a customer support style.

**2. Zero-shot responses sometimes lacked precision**

In several cases, zero-shot responses were slightly vague or suggested contacting support rather than providing specific steps.

**3. Both methods produced grammatically correct responses**

The Llama 3.2 model consistently produced coherent and readable answers, indicating strong language capabilities even in a small 3B parameter model.

---

## Limitations

Although the chatbot performed well for general queries, several limitations were identified.

**No access to real customer data**

The chatbot cannot retrieve order details, shipping status, or account information because it is not connected to a backend database.

**Potential hallucination**

As with many LLMs, the model occasionally invents store policies or contact details when they are not explicitly provided.

**Performance limitations**

Running the model locally on CPU results in slower response times compared to cloud-based GPU systems.

---

## Conclusion

This project demonstrates that a **locally deployed LLM can effectively simulate a customer support chatbot** for common e-commerce questions. Using Ollama and the Llama 3.2 model, it is possible to build a privacy-preserving AI system that operates entirely offline.

The experiment also shows that **one-shot prompting improves response quality** compared to zero-shot prompting. Providing a single example helps guide the model toward producing more helpful and consistent answers.

Overall, while local LLMs have limitations, they represent a promising solution for organizations that prioritize **data privacy, cost control, and offline AI capabilities**.

---

## Future Improvements

Several improvements could enhance the chatbot further:

* Integrating a product or order database to provide real-time information
* Implementing retrieval-augmented generation (RAG) for policy documents
* Comparing multiple local models such as Mistral or Phi-3
* Deploying the chatbot with a web interface for real customer interactions

These enhancements would bring the system closer to a production-ready customer support solution.
