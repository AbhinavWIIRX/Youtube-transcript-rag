
# YouTube Transcript RAG Assistant

An offline-first Retrieval-Augmented Generation (RAG) system built with **LangChain**, **FAISS Vector Store**, and the local open-source **Qwen2.5-1.5B-Instruct** LLM via Hugging Face pipelines. This tool lets you query and search through any YouTube video transcript using semantic search.

## 🚀 Features
- **Automated Ingestion**: Fetch transcripts directly using the YouTube Video ID.
- **Smart Text Chunking**: Recursive character splitting optimized for context window boundaries.
- **Semantic Search**: FAISS index powered by `sentence-transformers` embeddings.
- **Local Execution**: Uses Qwen 2.5 (1.5B Parameters) on CPU to answer questions based *only* on the video content.

## 🛠️ Tech Stack
- **Orchestration**: [LangChain](https://github.com/langchain-ai/langchain)
- **Vector DB**: [FAISS](https://github.com/facebookresearch/faiss)
- **Embeddings**: `sentence-transformers/all-MiniLM-L6-v2` via Hugging Face
- **LLM**: `Qwen/Qwen2.5-1.5B-Instruct`
- **Transcription**: `youtube-transcript-api`

## 📋 Installation

Install the required dependencies:
```bash
pip install youtube-transcript-api langchain-community langchain-huggingface faiss-cpu tiktoken python-dotenv
⚙️ Quick Start
Fetch Transcript & Index: Provide your target YouTube Video ID to fetch and segment the transcripts into dense vectors.

Initialize LLM: Loads the Qwen2.5-1.5B-Instruct model locally on your device (CPU/GPU):

from langchain_huggingface import HuggingFacePipeline

llm = HuggingFacePipeline.from_model_id(
    model_id="Qwen/Qwen2.5-1.5B-Instruct",
    task="text-generation",
    device=-1,
    pipeline_kwargs={"max_new_tokens": 256, "temperature": 0.1, "return_full_text": False}
)
Query the System:

# Ask a question based on the video context
response = main_chain.invoke('is the topic of nuclear fusion discussed in this video?')
print(response)
