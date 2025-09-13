## Q&A Chatbot with History using LangChain
This project demonstrates how to build a Retrieval-Augmented Generation (RAG) Q&A chatbot with chat history using LangChain, HuggingFace, ChromaDB, and Groq LLMs. The chatbot can answer questions about a specific article and maintain conversational context across multiple turns.


# Features
Loads and processes web articles for context-aware Q&A.
Uses sentence-transformer embeddings and Chroma vector store for retrieval.
Integrates Groq LLM (Llama-3, Gemma, etc.) for answer generation.
Maintains chat history for context-aware follow-up questions.
Supports session-based conversational memory.


# Setup
 # 1.Clone the repository and navigate to the project directory.

 # 2.Install dependencies
    Run the following command in your terminal:
    ```
    pip install -r requirements.txt
    ```

 # 3.Set up environment variables
    Create a .env file in the project root with your API keys:

     ```
     GROQ_API_KEY="your_groq_api_key"
     HF_TOKEN="your_huggingface_token"
     ```

 # 4.Start Jupyter Notebook
    Open conversationqa.ipynb and run the cells step by step.


## How It Works
 Document Loading: Loads a web article and extracts relevant content using BeautifulSoup.
 Embedding & Vector Store: Splits the article into chunks, generates embeddings, and stores them in ChromaDB.
 Prompt Engineering: Uses system and user prompts to guide the LLM.
 Retrieval-Augmented Generation: Retrieves relevant chunks and generates concise answers.
 Chat History: Maintains conversation context for follow-up questions and session management.


## Main Files
 conversationqa.ipynb — Main notebook with all code and explanations.
 requirements.txt — List of required Python packages.
 .env — (Not included in repo) Add your API keys here.


## References
 LangChain Documentation
 ChromaDB
 Groq LLM
 HuggingFace Transformers