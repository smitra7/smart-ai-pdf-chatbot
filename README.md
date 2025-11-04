## Installation

1. **Clone** the repository:

   ```bash
   git clone https://github.com/mayooear/ai-pdf-chatbot-langchain.git
   cd ai-pdf-chatbot-langchain
   ```

2.	Install dependencies (from the monorepo root):

yarn install

	3.	Configure environment variables in both backend and frontend. See .`env.example` files for details.

## Environment Variables

The project relies on environment variables to configure keys and endpoints. Each sub-project (backend and frontend) has its own .env.example. Copy these to .env and fill in your details.

### Frontend Variables

Create a .env file in frontend:

`cp frontend/.env.example frontend/.env`

```
    NEXT_PUBLIC_LANGGRAPH_API_URL=http://localhost:2024
    LANGCHAIN_API_KEY=your-langsmith-api-key-here # Optional: LangSmith API key
    LANGGRAPH_INGESTION_ASSISTANT_ID=ingestion_graph
    LANGGRAPH_RETRIEVAL_ASSISTANT_ID=retrieval_graph

    LANGCHAIN_TRACING_V2=true # Optional: Enable LangSmith tracing

    LANGCHAIN_PROJECT="pdf-chatbot" # Optional: LangSmith project name
```

### Backend Variables

Create a .env file in backend:

`cp backend/.env.example backend/.env`

```
    OPENAI_API_KEY=your-openai-api-key-here
    SUPABASE_URL=your-supabase-url-here
    SUPABASE_SERVICE_ROLE_KEY=your-supabase-service-role-key-here

    LANGCHAIN_TRACING_V2=true # Optional: Enable LangSmith tracing

    LANGCHAIN_PROJECT="pdf-chatbot" # Optional: LangSmith project name
```

**Explanation of Environment Variables:**

-   `NEXT_PUBLIC_LANGGRAPH_API_URL`: The URL where your LangGraph backend server is running.  Defaults to `http://localhost:2024` for local development. 
-   `LANGCHAIN_API_KEY`: Your LangSmith API key.  This is optional, but highly recommended for debugging and tracing your LangChain and LangGraph applications.
-   `LANGGRAPH_INGESTION_ASSISTANT_ID`: The ID of the LangGraph assistant for document ingestion. Default is `ingestion_graph`.
-   `LANGGRAPH_RETRIEVAL_ASSISTANT_ID`: The ID of the LangGraph assistant for question answering. Default is `retrieval_graph`.
-   `LANGCHAIN_TRACING_V2`:  Enable tracing to debug your application on the LangSmith platform.  Set to `true` to enable.
-   `LANGCHAIN_PROJECT`:  The name of your LangSmith project.
-   `OPENAI_API_KEY`: Your OpenAI API key.
-   `SUPABASE_URL`: Your Supabase URL.
-   `SUPABASE_SERVICE_ROLE_KEY`: Your Supabase service role key.



## Local Development

This monorepo uses Turborepo to manage both backend and frontend projects. You can run them separately for development.

### Running the Backend

1.	Navigate to backend:

```bash
cd backend
```

2.	Install dependencies (already done if you ran yarn install at the root).

3.	Start LangGraph in dev mode:

```bash
yarn langgraph:dev
```

This will launch a local LangGraph server on port 2024 by default. It should redirect you to a UI for interacting with the LangGraph server. [Langgraph studio guide](https://langchain-ai.github.io/langgraph/concepts/langgraph_studio/)

### Running the Frontend

1. Navigate to frontend:

```bash
cd frontend
```

2. Start the Next.js development server:

```bash
yarn dev
```

This will start a local Next.js development server (by default on port 3000).

Access the UI in your browser at http://localhost:3000.

## Usage

Once both services are running:

1. Use langgraph studio UI to interact with the LangGraph server and ensure the workflow is working as expected.

2. Navigate to http://localhost:3000 to use the chatbot UI.

3. Upload a small PDF document via the file upload button at the bottom of the page. This will trigger the ingestion graph to extract the text and store the embeddings in Supabase via the frontend `app/api/ingest` route.
	
4. After the ingestion is complete, ask questions in the chat input.

5. The chatbot will trigger the retrieval graph via the `app/api/chat` route to retrieve the most relevant documents from the vector database and use the relevant PDF context (if needed) to answer.


### Uploading/Ingesting PDFs

Click on the paperclip icon in the chat input area.

Select one or more PDF files to upload ensuring a total of max 5, each under 10MB (you can change these threshold values in the `app/api/ingest` route).

The backend processes the PDFs, extracts text, and stores embeddings in Supabase (or your chosen vector store).

### Asking Questions

- Type your question in the chat input field.
- Responses stream in real time. If the system retrieved documents, you’ll see a link to “View Sources” for each chunk of text used in the answer.

### Viewing Chat History

- The system creates a unique thread per user session (frontend). All messages are kept in the state for the session.
- For demonstration purposes, the current example UI does not store the entire conversation beyond the local thread state and is not persistent across sessions. You can extend it to persist threads in a database. However, the "ingested documents" are persistent across sessions as they are stored in a vector database.


## Deploying the Backend

To deploy your LangGraph agent to a cloud service, you can either use LangGraph's cloud as per this [guide](https://langchain-ai.github.io/langgraph/cloud/quick_start/?h=studio#deploy-to-langgraph-cloud) or self-host it as per this [guide](https://langchain-ai.github.io/langgraph/how-tos/deploy-self-hosted/).

## Deploying the Frontend
The frontend can be deployed to any hosting that supports Next.js (Vercel, Netlify, etc.).

Make sure to set relevant environment variables in your deployment environment. In particular, ensure `NEXT_PUBLIC_LANGGRAPH_API_URL` is pointing to your deployed backend URL.

## Customizing the Agent

You can customize the agent on the backend and frontend.

### Backend

- In the configuration file `src/shared/configuration.ts`, you can change the default configs i.e. the vector store, k-value, and filter kwargs, shared between the ingestion and retrieval graphs. On the backend, configs can be used in each node of the graph workflow or from frontend, you can pass a config object into the graph's client.
- You can adjust the prompts in the `src/retrieval_graph/prompts.ts` file.
- If you'd like to change the retrieval model, you can do so in the `src/shared/retrieval.ts` file by adding another retriever function that encapsulates the desired client for the vector store and then updating the `makeRetriever` function to return the new retriever.


### Frontend

- You can modify the file upload restrictions in the `app/api/ingest` route.
- In `constants/graphConfigs.ts`, you can change the default config objects sent to the ingestion and retrieval graphs. These include the model provider, k value (no of source documents to retrieve), and retriever provider (i.e. vector store).
