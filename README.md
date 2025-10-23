# 🚀 Advanced RAG System with AI Analytics

<div align="center">

**A Next-Generation RAG System with Multi-Model AI, Real-Time Analytics, and Interactive Visualizations**

</div>

---

## 🌟 Overview

**Advanced RAG System with AI Analytics** is a **production-ready, enterprise-grade Retrieval-Augmented Generation (RAG)** platform that integrates multiple AI models, intelligent agents, and real-time analytics to transform how you interact with your documents.

### 🎯 What Makes This Special
- 🔥 **Multi-Model Ensemble:** Combines *FLAN-T5*, *BART*, and *MiniLM* for superior performance  
- 🎨 **Stunning UI:** Modern gradient design with smooth animations  
- ⚖️ **Compare Mode:** Industry-first side-by-side AI comparison  
- 📊 **Visual Analytics:** Word clouds, charts, and real-time insights  
- 🧠 **Intelligent Agents:** Multi-step reasoning and tool selection  
- 💯 **Open Source:** 100% free, no API costs  

---

## ✨ Key Features

### 🎪 Core Capabilities

| Feature | Description |
|----------|--------------|
| 📄 **Multi-Format Document Support** | Supports PDF, TXT, and DOC/DOCX with automatic format detection and smart text extraction. |
| 🤖 **Intelligent Query Modes** | Simple RAG, Agentic AI, and Compare Mode with context-aware responses and citations. |
| 📊 **Visual Analytics** | Word clouds, Plotly-based charts, real-time document metrics, and export options. |
| 🧠 **Advanced AI Features** | Multi-model architecture, semantic chunking, ChromaDB vector search, conversation memory, and one-click summarization. |

---

## 🎯 Unique Selling Points

| Feature | Description | Status |
|----------|--------------|--------|
| ⚖️ Compare Mode | Industry-first side-by-side AI comparison | ✅ Unique |
| 🤖 Multi-Model Ensemble | Three specialized AI models working together | ✅ Advanced |
| 📊 Visual Analytics | Word clouds + interactive charts | ✅ Premium |
| 🧠 Intelligent Agents | Automatic reasoning & tool selection | ✅ Smart |
| 💻 Modern UI | Gradient design with animations | ✅ Beautiful |
| 💯 100% Free | No API costs or subscriptions | ✅ Open Source |

---

## 🧠 Component Breakdown

| Layer | Description |
|-------|--------------|
| **Frontend (Gradio)** | Interactive user interface for uploading documents, chatting with the AI, visualizing results, and switching between modes (Simple, Agentic, Compare). |
| **AI Model Layer** | Core intelligence powered by FLAN-T5 for Q&A, BART for summarization, and MiniLM for embedding generation and semantic retrieval. |
| **Data Layer (ChromaDB + Memory)** | Handles vector storage, document embeddings, conversation history, and metadata caching for fast contextual recall. |
| **Analytics Layer** | Generates visual insights such as word clouds, Plotly charts, and real-time session metrics. |
| **Agentic Workflow (LangChain)** | Enables multi-step reasoning, automatic tool selection, and hybrid model coordination for complex tasks. |

---

## 💻 Technology Stack

| Component | Technology / Library |
|------------|----------------------|
| **Language Models** | FLAN-T5-Large, BART-Large-CNN, MiniLM-L6-v2 |
| **Frameworks** | LangChain, Gradio |
| **Vector Store** | ChromaDB |
| **Data Processing** | PyPDF2, python-docx, RecursiveCharacterTextSplitter |
| **Visualization** | Plotly, Matplotlib, WordCloud |
| **Utilities** | pandas, nest_asyncio |

---

## ⚙️ How It Works (Step-by-Step)

1. **User Uploads** a document (`PDF`, `DOCX`, or `TXT`).  
2. **Text Extraction** and **Semantic Chunking** are performed.  
3. **MiniLM** generates embeddings → stored in **ChromaDB**.  
4. **RAG Pipeline** retrieves relevant chunks → sent to **FLAN-T5** or **BART**.  
5. **Compare Mode** runs both models in parallel for contrastive evaluation.  
6. **Agentic AI** performs multi-step reasoning using **LangChain tools**.  
7. **Visualization Layer** renders real-time analytics (charts, word clouds, insights).  

---

## 🏗 Architecture

The **Advanced RAG System with AI Analytics** follows a modular architecture designed for scalability, explainability, and seamless user experience.  
It combines **front-end interactivity**, **multi-model intelligence**, and **vector-based retrieval** to deliver fast, accurate, and context-aware document analysis.

---

### 🔄 Data Flow (High-Level)

```mermaid
graph LR
  UPL[User Upload] --> DP[Document Processing]
  DP --> TC[Text Chunking]
  TC --> EMB[Generate Embeddings]
  EMB --> STORE[Store in ChromaDB]
  STORE --> RAG[Create RAG Chain]
  RAG --> READY[Ready for Queries]
  READY --> QI[Query Interface]
  QI --> QT{Query Type}
  QT -->|Simple| RAG_DIRECT[Direct RAG]
  QT -->|Agent| TOOL_SELECT[Tool Selection / Agentic]
  QT -->|Compare| COMPARE[Compare Mode]
  RAG_DIRECT --> RESP[Generate Response]
  TOOL_SELECT --> RESP
  COMPARE --> RESP
  RESP --> DISPLAY[Display to User]


