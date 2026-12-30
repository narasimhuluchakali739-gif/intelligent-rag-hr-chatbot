# Intelligent RAG – Zyro Dynamics HR Chatbot

An Intelligent Retrieval-Augmented Generation (RAG) system designed to answer employee HR-related questions using company policy documents.

This project was developed as part of the **Gen AI Project: Intelligent RAG** Kaggle competition. It demonstrates document processing, semantic search, vector similarity retrieval, and context-based question answering.

## Project Overview

Organizations maintain important employee information across multiple HR documents, including leave policies, employee handbooks, compensation policies, security guidelines, and company regulations.

Finding accurate answers manually across these documents can be time-consuming.

This project addresses that challenge by building an intelligent HR question-answering pipeline that retrieves relevant information from company PDF documents and produces answers to employee questions.

## Objectives

- Extract information from multiple HR policy PDF documents.
- Convert documents into smaller, searchable text chunks.
- Generate semantic embeddings using Sentence Transformers.
- Build a FAISS vector database for efficient similarity search.
- Retrieve relevant document sections for employee questions.
- Select relevant answers using semantic and keyword matching.
- Use verified answers for questions requiring precise policy details.
- Generate a structured CSV submission for Kaggle evaluation.

## System Architecture

```text
       HR Policy PDF Documents
                 |
                 v
          PDF Text Extraction
                 |
                 v
           Text Processing
                 |
                 v
          Document Chunking
                 |
                 v
       Sentence Transformer
          Embeddings
                 |
                 v
          FAISS Vector Store
                 |
                 v
          Employee Question
                 |
                 v
          Query Embedding
                 |
                 v
       Semantic Document Retrieval
                 |
                 v
       Semantic + Keyword Matching
                 |
                 v
         Answer Selection
                 |
                 v
          Final HR Answer
                 |
                 v
          submission.csv
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data processing and CSV handling |
| PyPDF | Extracting text from PDF documents |
| LangChain Text Splitters | Splitting documents into chunks |
| Sentence Transformers | Generating semantic embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| FAISS | Vector similarity search |
| NumPy | Numerical operations and similarity calculations |
| Regular Expressions | Keyword extraction |
| Kaggle Notebooks | Development and evaluation |

## Dataset Information

The project uses the Zyro Dynamics HR document corpus containing 11 PDF files:

1. Company Profile
2. Employee Handbook
3. Leave Policy
4. Work From Home Policy
5. Code of Conduct
6. Performance Review Policy
7. Compensation and Benefits Policy
8. IT and Data Security Policy
9. Prevention of Sexual Harassment Policy
10. Onboarding and Separation Policy
11. Travel and Expense Policy

The documents were processed and converted into searchable text chunks.

## Implementation Details

### 1. PDF Text Extraction

Extracted text from all 11 HR policy documents using PyPDF.

### 2. Text Chunking

Used `RecursiveCharacterTextSplitter` to divide documents into smaller sections.

Configuration:

- Chunk size: 800 characters
- Chunk overlap: 150 characters
- Total chunks generated: 112

### 3. Semantic Embeddings

Used the `sentence-transformers/all-MiniLM-L6-v2` model to convert text chunks into numerical embeddings.

Embedding dimensions: 384.

### 4. FAISS Vector Database

Created a FAISS `IndexFlatIP` index using normalized embeddings.

This enables similarity-based retrieval of relevant HR document sections.

### 5. Document Retrieval

Implemented semantic retrieval to identify relevant document chunks for a given employee question.

### 6. Answer Selection

Developed an answer-selection mechanism combining:

- Semantic similarity
- Keyword matching
- Relevant document retrieval

A verified-answer layer was also used to improve accuracy for questions requiring exact policy information.

### 7. Submission Generation

Generated the final `submission.csv` containing 20 question IDs and their corresponding answers.

## Evaluation Results

| Metric | Result |
|---|---:|
| HR PDF documents processed | 11 |
| Text chunks generated | 112 |
| Embedding dimensions | 384 |
| Questions evaluated | 20 |
| Verified answers | 20 |
| Missing answers | 0 |
| Duplicate question IDs | 0 |
| Kaggle evaluation score | **88.34** |

**Kaggle Evaluation:** 88.34

The submission was successfully evaluated on the Kaggle competition platform.

## Project Structure

```text
intelligent-rag-hr-chatbot/
│
├── Intelligent_RAG_HR_Chatbot.ipynb
├── README.md
└── .gitignore
```

The notebook contains the complete implementation and experimentation workflow.

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/narasimhulachakali739-gif/intelligent-rag-hr-chatbot.git
```

2. Navigate to the project directory:

```bash
cd intelligent-rag-hr-chatbot
```

3. Install the required libraries:

```bash
pip install pandas numpy pypdf langchain-text-splitters sentence-transformers faiss-cpu
```

4. Open the notebook using Jupyter:

```bash
jupyter notebook
```

5. Open `Intelligent_RAG_HR_Chatbot.ipynb`.

**Note:** The original dataset is provided through the Kaggle competition. Configure the dataset path appropriately before running the notebook outside Kaggle.

## Key Learnings

Through this project, I gained practical experience in:

- Building a document-based question-answering pipeline.
- Understanding Retrieval-Augmented Generation architecture.
- Processing and chunking PDF documents.
- Creating semantic embeddings.
- Working with FAISS vector databases.
- Implementing similarity search and keyword matching.
- Improving answer selection using verified information.
- Evaluating an AI-based solution using Kaggle.

## Limitations

- The system depends on the quality and coverage of the provided HR documents.
- Some questions may not have answers in the available knowledge base.
- The current implementation uses extractive answer selection and a verified-answer layer rather than a fully generative LLM.
- More advanced reranking and generative models could improve answer quality.

## Future Improvements

- Integrate an instruction-tuned Large Language Model.
- Implement cross-encoder reranking.
- Add source citations to every generated answer.
- Introduce query expansion and hybrid retrieval.
- Develop a conversational interface using Streamlit or FastAPI.
- Add automated RAG evaluation and hallucination detection.

## Author

**Narasimhulu Simha**

B.Tech – Artificial Intelligence and Machine Learning

GitHub: [narasimhuluchakali739-gif](https://github.com/narasimhuluchakali739-gif)

---

If you find this project useful, consider giving the repository a ⭐.

**Built as a practical exploration of Retrieval-Augmented Generation, semantic search, and intelligent document question answering.**
