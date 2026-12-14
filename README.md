# Retrieval-Augmented Generation (RAG)

The main idea of this project is to let a language model answer questions using information from documents, rather than relying only on what the model learned during training.

The system handles the full process, from uploading and processing documents to retrieving relevant text and generating an answer. It also returns the retrieved sources so that users can see what information the answer is based on.

## How it works

1. Create a project and upload PDF or TXT files.
2. Split the documents into smaller chunks and store them in MongoDB.
3. Generate embeddings for the chunks and store them in Qdrant.
4. When a user asks a question, retrieve the most relevant chunks using vector similarity.
5. Pass the retrieved context and the question to the language model and return the answer with its sources.

```text
Documents -> Chunking -> Embeddings -> Qdrant
                                         |
Question -> Query embedding -> Retrieval |
                                  |
                         Context + question
                                  |
                           Language model
                                  |
                          Answer + sources
```

## Implementation

- **FastAPI:** API for project management, document processing, retrieval and question answering.
- **MongoDB:** stores project information and document chunks.
- **Qdrant:** stores embeddings and supports semantic search.
- **LangChain and PyMuPDF:** document loading and text splitting.
- **Streamlit:** interface for document processing and asking questions.
- **Docker Compose:** runs the API, interface and databases together.

The language model and embedding providers are separated from the rest of the system, so they can be changed through configuration without rewriting the retrieval pipeline.

## Running the project

Clone the repository:

```bash
git clone https://github.com/ahmedlapip/RAG-Project.git
cd RAG-Project
cp .env.example .env
```

Set the model providers and any required API keys in `.env`. Do not commit this file.

Run the services using Docker:

```bash
docker compose -f docker/docker-compose.yaml up --build
```

- Streamlit interface: http://localhost:8501
- API documentation: http://localhost:8000/docs
- Qdrant: http://localhost:6333

For local development, the API Dockerfile uses Python 3.11. Install the dependencies from `requirements.txt`, configure MongoDB and Qdrant, and run:

```bash
python -m uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

## Main API endpoints

| Operation | Endpoint |
| --- | --- |
| Project management | `/api/v1/project` |
| Upload a file | `/api/v1/data/upload/{proj_id}` |
| Process a file | `/api/v1/data/process/{project_id}` |
| Vectorize document chunks | `/api/v1/nlp/vectorize/{project_id}` |
| Semantic search | `/api/v1/nlp/search/{project_id}` |
| Question answering | `/api/v1/nlp/answer/{project_id}` |

## Further reading

The [technical documentation](docs/Documentation.md) explains the system architecture, data flow and provider interfaces in more detail.

This is an implementation of a RAG pipeline, not a benchmark of retrieval quality. An important next step is to evaluate how the chunk size, embedding model and number of retrieved chunks affect the answers.
