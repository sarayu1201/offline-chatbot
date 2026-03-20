# Setup Instructions

This document explains how to install dependencies and run the **Offline Customer Support Chatbot** locally.

## 1. Install Ollama

Download and install Ollama from:

https://ollama.com

Verify installation:

```
ollama --version
```

---

## 2. Download the Llama 3.2 Model

Pull the required model:

```
ollama pull llama3.2:3b
```

This downloads the 3B parameter version of the Llama 3.2 model.

---

## 3. Start the Ollama Server

Run the Ollama server:

```
ollama serve
```

Verify the API is running:

```
curl http://localhost:11434
```

Expected output:

```
Ollama is running
```

---

## 4. Install Node.js Dependencies

Navigate to the project directory:

```
cd offline-support-chatbot
```

Install dependencies:

```
npm install
```

---

## 5. Run the Chatbot

Execute the chatbot script:

```
node chatbot.js
```

The script will:

1. Load prompt templates
2. Send queries to the Llama 3.2 model
3. Generate responses
4. Save evaluation results

---

## 6. View Results

Generated responses and evaluation logs are saved in:

```
eval/results.md
```

Open the file to review model responses and add manual evaluation scores.

---

## Notes

* The model runs **locally**, so responses may take several seconds depending on CPU performance.
* No external API calls are made, ensuring **data privacy**.
* Ensure the Ollama server is running before executing the chatbot script.
