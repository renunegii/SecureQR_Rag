
# SecureRAG-QR

### Local-First Document Intelligence and Secure QR-Based Information Transfer

SecureRAG-QR is a full-stack application that combines Retrieval-Augmented Generation (RAG), local AI models, vector search, data compression, and cryptographic encryption to enable intelligent document querying and secure information transfer through QR codes.

Users can upload PDF documents, retrieve relevant information using semantic search, and generate QR codes containing the retrieved information or AI-generated answers. Large payloads are automatically fragmented across multiple QR codes and can be reconstructed using a custom receiver.

The application supports both standard and password-protected encrypted transfers without requiring paid AI APIs.

---

## Key Features

- **PDF Processing:** Upload PDF documents and extract their text content.
- **Text Preprocessing:** Clean, split, and chunk extracted text for efficient retrieval.
- **Semantic Search:** Generate local embeddings using Sentence Transformers.
- **Vector Database:** Store and retrieve document chunks using ChromaDB.
- **Fast Retrieval Mode:** Retrieve relevant document chunks without invoking an LLM.
- **AI Summary Mode:** Generate structured answers using a locally hosted Qwen model through Ollama.
- **Standard QR Transfer:** Compress and encode information into QR codes without encryption.
- **Encrypted QR Transfer:** Secure payloads using password-based AES-256-GCM encryption.
- **Automatic QR Fragmentation:** Split large payloads into multiple QR codes.
- **Custom QR Receiver:** Upload, validate, and reconstruct fragmented QR transfers.
- **Password-Based Recovery:** Decrypt protected transfers using the original password.
- **Local-First Architecture:** Process documents, embeddings, and AI queries locally without paid AI APIs.

---

## System Architecture

SecureRAG-QR consists of two primary workflows: document processing and QR-based information transfer.

### 1. Document Processing

```text
PDF Upload
    |
Text Extraction
    |
Text Cleaning & Chunking
    |
Local Embedding Generation
    |
ChromaDB Vector Storage
    |
User Query
    |
Query Embedding
    |
Semantic Retrieval
    |
Relevant Document Chunks
```

### 2. Processing Modes

#### Fast Retrieval

Designed for low-latency retrieval and demonstrations. It directly returns the most relevant document chunks without calling the local LLM.

```text
User Query
    |
Query Embedding
    |
ChromaDB Retrieval
    |
Relevant Chunks
    |
Structured Payload
```

#### AI Summary

Uses retrieved document chunks as context for the locally hosted Qwen model to generate a concise, structured response.

```text
User Query
    |
Query Embedding
    |
ChromaDB Retrieval
    |
Relevant Chunks
    |
Qwen3:4B via Ollama
    |
Answer + Supporting Facts + Source Chunks
    |
Structured Payload
```

**Note:** AI Summary mode may require additional processing time and system memory. Fast Retrieval does not require Ollama.

---

## QR Transfer Mechanism

After generating the response, the application compresses the payload and prepares it for QR encoding.

### Standard QR

- Compresses the structured payload using Zstandard.
- Encodes the compressed data into one or more QR codes.
- Does not apply encryption.

Anyone with a compatible receiver can recover the transferred information.

### Encrypted QR

Encrypted transfers use password-based key derivation and authenticated encryption.

Encryption pipeline:

```text
Original Payload
      |
Zstandard Compression
      |
Password-Based Key Derivation
      |
Argon2id
      |
256-bit Encryption Key
      |
AES-256-GCM Encryption
      |
QR Encoding
```

The receiver must provide the correct password to decrypt and recover the original information.

AES-256-GCM provides confidentiality and integrity protection.

### QR Fragmentation and Reconstruction

Since QR codes have limited data capacity, large payloads are automatically divided into smaller fragments.

Each fragment contains metadata required for reconstruction:

```json
{
  "version": "SRQ1",
  "transfer_id": "unique_transfer_id",
  "fragment_index": 1,
  "fragment_total": 3,
  "payload": "encoded_fragment_data"
}
```

The receiver collects the fragments, identifies duplicates, validates the transfer, and reconstructs the original payload in the correct order.

---

## QR Receiver

The custom receiver allows users to recover information from generated QR codes without requiring the original PDF or document-processing infrastructure.

### Supported Capabilities

- QR image upload.
- Multi-fragment QR transfers.
- Fragment progress tracking.
- Duplicate fragment handling.
- Automatic fragment reconstruction.
- Standard QR recovery.
- Encrypted QR recovery with password validation.
- Fast Retrieval payload compatibility.
- AI Summary payload compatibility.
- Support for older AI-generated payload formats.

The receiver does not require ChromaDB, document embeddings, Ollama, or the original PDF to recover an already-generated transfer.

---

## Tech Stack

### Backend

| Technology | Purpose |
|---|---|
| Python 3.12 | Core backend development |
| FastAPI | REST API development |
| Uvicorn | ASGI server |
| PyMuPDF | PDF text extraction |
| Sentence Transformers | Semantic embedding generation |
| ChromaDB | Vector database and similarity search |
| Ollama | Local LLM inference |
| Qwen3:4B | AI-powered answer generation |
| Zstandard | Data compression |
| Argon2id | Password-based key derivation |
| AES-256-GCM | Authenticated encryption |
| QRCode / Pillow | QR generation and image processing |

### Frontend

| Technology | Purpose |
|---|---|
| React | User interface |
| TypeScript | Type-safe frontend development |
| Vite | Development server and build tool |
| Axios | Backend API communication |

### AI Models

| Component | Model |
|---|---|
| Embedding Model | BAAI/bge-small-en-v1.5 |
| Embedding Dimension | 384 |
| Local LLM | Qwen3:4B |
| LLM Runtime | Ollama |

---

## Project Structure

```text
SecureRAG-QR/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── documents.py
│   │   │   ├── query.py
│   │   │   ├── receiver.py
│   │   │   └── transfer.py
│   │   │
│   │   ├── compression/
│   │   ├── crypto/
│   │   ├── ingestion/
│   │   ├── llm/
│   │   ├── qr/
│   │   ├── rag/
│   │   │
│   │   ├── main.py
│   │   └── transfer_store.py
│   │
│   ├── storage/
│   │   ├── chroma/
│   │   ├── documents/
│   │   └── qr/
│   │
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── DocumentUpload.tsx
│   │   │   ├── QueryDocument.tsx
│   │   │   └── QRReceiver.tsx
│   │   │
│   │   ├── services/
│   │   │   └── api.ts
│   │   │
│   │   └── App.tsx
│   │
│   └── package.json
│
└── README.md
```

---

## Installation and Setup

### Prerequisites

Ensure the following are installed:

- Python 3.12
- Node.js and npm
- Git
- Ollama (required only for AI Summary mode)

### 1. Clone the Repository

```bash
git clone https://github.com/harshitjoshi1706/SecureRAG-QR.git

cd SecureRAG-QR
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

**Linux / macOS**

```bash
python3.12 -m venv venv
source venv/bin/activate
```

**Windows**

```bash
py -3.12 -m venv venv
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd SecureRAG-QR/frontend

npm install
```

### 4. Ollama Setup

Ollama is required only for AI Summary mode.

Install Ollama from:

https://ollama.com/

Download the required model:

```bash
ollama pull qwen3:4b
```

---

## Running the Application

The application uses separate processes for the backend, frontend, and local LLM runtime.

### Terminal 1: Start Ollama

Required only for AI Summary mode.

```bash
ollama serve
```

### Terminal 2: Start Backend

```bash
cd SecureRAG-QR/backend

# Activate virtual environment
source venv/bin/activate

# Start FastAPI server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

For Windows, activate the environment using:

```bash
venv\Scripts\activate
```

### Terminal 3: Start Frontend

```bash
cd SecureRAG-QR/frontend

npm run dev -- --host 0.0.0.0
```

### Application URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://127.0.0.1:8000 |
| API Documentation | http://127.0.0.1:8000/docs |

---

## Usage Guide

### Sender Workflow

1. Open the application and navigate to the Sender page.
2. Upload a PDF document.
3. Wait for text extraction, preprocessing, embedding generation, and indexing.
4. Enter a question related to the uploaded document.
5. Select a processing mode:
   - Fast Retrieval
   - AI Summary
6. Select a transfer mode:
   - Standard QR
   - Encrypted QR
7. Enter a password if encrypted transfer is selected.
8. Generate the response and corresponding QR code(s).

### Receiver Workflow

1. Open the Receiver page.
2. Upload the generated QR image(s).
3. Upload all fragments belonging to the transfer.
4. Monitor the fragment collection progress.
5. Enter the original password if the transfer is encrypted.
6. Select Recover Information.
7. View the reconstructed information.

---

## Example Payloads

### Fast Retrieval Payload

```json
{
  "mode": "fast",
  "query": "Which chunking strategy was most robust?",
  "retrieved_information": [
    {
      "chunk_number": 12,
      "text": "Relevant information retrieved from the document..."
    }
  ],
  "source_chunks": [12]
}
```

### AI Summary Payload

```json
{
  "mode": "ai",
  "answer": "A concise answer generated from the retrieved context.",
  "facts": [
    "Supporting fact one.",
    "Supporting fact two."
  ],
  "source_chunks": [12, 18]
}
```

---

## Protocol

SecureRAG-QR uses a custom QR transfer protocol:

| Property | Description |
|---|---|
| Protocol Identifier | SRQ1 |
| Transfer Types | Standard and Encrypted |
| Compression | Zstandard |
| Key Derivation | Argon2id |
| Encryption | AES-256-GCM |
| Transfer Format | Fragmented QR payloads |
| Recovery | Custom QR Receiver |

The protocol includes transfer identifiers and fragment metadata to support reliable reconstruction of multi-part transfers.

---

## Applications and Use Cases

- Secure document knowledge transfer.
- Offline information sharing.
- Local-first document question answering.
- Document retrieval in restricted-connectivity environments.
- QR-based transfer of AI-generated information.
- Demonstration of RAG, vector databases, cryptography, and data compression.

---

## Current Limitations

- Qwen3:4B inference may be slow on systems with limited RAM.
- Fast Retrieval is preferable for low-latency applications.
- Transfer state may depend on the running backend process if in-memory storage is used.
- Standard QR transfers are not encrypted.
- The receiver currently supports the custom SRQ1 protocol.
- Scanned PDFs are not supported through OCR.
- The project is an academic prototype and has not undergone a comprehensive security audit.

---

## Future Enhancements

- Persistent transfer storage using SQLite.
- AI response caching.
- Optimised and smaller local LLM models.
- Browser-side offline QR receiver.
- Live camera-based QR scanning.
- Transfer expiration and automatic cleanup.
- Improved QR payload capacity optimisation.
- OCR support for scanned documents.
- Persistent document metadata.
- User authentication and access management.
- Automated testing and Docker deployment.

---

## Academic Concepts Demonstrated

SecureRAG-QR integrates multiple concepts from computer science and software engineering:

- Information Retrieval and Semantic Search.
- Retrieval-Augmented Generation (RAG).
- Large Language Models and Local AI Inference.
- Vector Databases and Embedding Models.
- Data Compression and Payload Optimisation.
- Password-Based Key Derivation.
- Authenticated Symmetric Encryption.
- QR Encoding and Decoding.
- Data Fragmentation and Reconstruction.
- Full-Stack Application Development.

---

## Security Disclaimer

SecureRAG-QR is developed as an academic and experimental prototype.

Although encrypted transfers use Argon2id and AES-256-GCM, the complete application has not undergone a professional security audit. Standard QR mode does not provide confidentiality.

Avoid using the application to transfer highly sensitive information until the complete implementation, key management, password handling, and transfer protocol have been independently reviewed.

---

## License

Add your preferred open-source license here, such as MIT, if you intend to distribute the project under that license.
