# Voice Assistant RAG System

A Streamlit-based Voice Assistant that leverages Retrieval-Augmented Generation (RAG) to answer user queries from custom document knowledge bases, with voice input and output powered by Whisper and ElevenLabs.

---

## Features
- Upload and process documents (PDF, TXT, Markdown) into a vector store
- Voice input: record your question using your microphone
- Transcription: automatic speech-to-text with Whisper
- RAG: retrieves relevant document chunks and answers using an LLM (Ollama or OpenAI)
- Voice output: responses are spoken aloud using ElevenLabs
- Selectable voices and adjustable recording duration

---

## Architecture Diagram

![voice-assis](voice-assis.png)

*Diagram: High-level flow of the Voice Assistant RAG pipeline*

---

## Requirements
- Python 3.8+
- [Streamlit](https://streamlit.io/)
- [yt_dlp](https://github.com/yt-dlp/yt-dlp)
- [openai/whisper](https://github.com/openai/whisper)
- [langchain](https://python.langchain.com/)
- [ChromaDB](https://www.trychroma.com/)
- [Ollama](https://ollama.com/) (for local LLM/embeddings)
- [ElevenLabs](https://elevenlabs.io/) API key for voice output

Install dependencies:
```bash
pip install streamlit yt_dlp sounddevice soundfile python-dotenv
pip install -q git+https://github.com/openai/whisper.git
pip install langchain langchain-openai langchain-community langchain-ollama chromadb torch elevenlabs
```

---

## Usage

1. Set your `ELEVEN_LABS_API_KEY` in your environment variables (and `OPENAI_API_KEY` if using OpenAI LLMs).
2. Run the app:
   ```bash
   streamlit run voice_assis_stream.py
   ```
3. Use the sidebar to:
   - Upload documents and build your knowledge base
   - Switch to the Voice Assistant page
   - Select your preferred voice and recording duration
4. Record your question, process the audio, and listen to the answer!

---

## Example Workflow
- Upload PDFs, TXT, or Markdown files
- Record a question (e.g., "What is the main topic of document X?")
- The assistant transcribes, retrieves relevant info, answers, and speaks the response

---

## Notes
- Ensure Ollama is running locally for LLM and embedding options
- Whisper model defaults to `base` (can be changed in code)
- Temporary files and vector stores are managed automatically

---

## License
MIT License
