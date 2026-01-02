# Multimodal RAG Pipeline

An advanced Retrieval Augmented Generation (RAG) pipeline that intelligently processes PDF documents containing text, tables, and images using vision-enabled LLMs to create searchable, AI-enhanced embeddings.

## Features

- **Multimodal PDF Parsing**: Extracts text, tables, and images from PDF documents using Unstructured
- **Intelligent Chunking**: Uses title-based chunking strategy for semantic coherence
- **Vision-Enhanced Summaries**: Leverages Llama 3.2 Vision models via Groq to create comprehensive summaries of content with images and tables
- **Vector Storage**: Stores embeddings in ChromaDB for efficient similarity search
- **Semantic Search**: Uses HuggingFace embeddings (BAAI/bge-small-en-v1.5) for accurate retrieval

## How It Works

1. **Document Partitioning**: PDFs are parsed using high-resolution extraction with table structure inference
2. **Content Chunking**: Intelligent chunking based on document titles and structure
3. **Multimodal Processing**:
   - Text-only chunks are embedded directly
   - Chunks with tables/images are enhanced using vision LLMs
   - Creates searchable descriptions covering visual content
4. **Vector Storage**: Embeddings stored in ChromaDB with cosine similarity
5. **Retrieval**: Efficient semantic search across all content types

## Prerequisites

- Python 3.8+
- Groq API key (for vision model access)

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd multimodal-rag
```

2. Create a virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

3. Install dependencies:
```bash
pip install -U "unstructured[pdf]"
pip install -U langchain_chroma
pip install -U langchain langchain-community langchain-groq
pip install -U python-dotenv
pip install -U langchain-huggingface
```

4. Set up environment variables:
Create a `.env` file in the `multi_model` directory:
```
GROQ_API_KEY=your_groq_api_key_here
```

## Usage

1. Place your PDF documents in the `multi_model/docs/` directory

2. Open and run the `multi_model/multimodel_pipeline.ipynb` notebook

3. The pipeline will:
   - Extract content from PDFs
   - Create intelligent chunks
   - Generate AI-enhanced summaries
   - Build and persist the vector database
   - Export chunks to JSON

## Project Structure

```
multimodal-rag/
├── multi_model/
│   ├── multimodel_pipeline.ipynb  # Main processing pipeline
│   ├── retrieval_pipeline.ipynb   # Retrieval interface
│   ├── docs/                      # PDF documents directory
│   ├── dbv1/                      # ChromaDB storage
│   ├── chunks.pkl                 # Pickled processed chunks
│   └── chunks_export.json         # Exported chunk data
├── .venv/                         # Virtual environment
├── .gitignore
└── README.md
```

## Key Components

### PDF Partitioning
- Strategy: `hi_res` for accurate extraction
- Table structure inference enabled
- Image extraction with base64 encoding

### Chunking Strategy
- Max characters: 3000
- Target chunk size: 2400 characters
- Minimum chunk size: 500 characters

### AI Enhancement
- Model: Llama 3.2 90B Vision (via Groq)
- Temperature: 0 (deterministic)
- Generates comprehensive searchable descriptions

### Embeddings
- Model: BAAI/bge-small-en-v1.5
- Normalized embeddings
- Cosine similarity matching

## Technologies Used

- **Unstructured**: Advanced PDF parsing
- **LangChain**: RAG orchestration framework
- **ChromaDB**: Vector database
- **Groq**: Fast LLM inference
- **HuggingFace**: Embedding models

## Example Use Cases

- Medical textbook search and retrieval
- Technical documentation Q&A
- Research paper analysis
- Educational content indexing

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License

## Acknowledgments

- Unstructured for multimodal document parsing
- LangChain for RAG framework
- Groq for high-speed vision model inference
