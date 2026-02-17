Sanskrit Document Retrieval-Augmented Generation (RAG) System

Objective

This project implements a Retrieval-Augmented Generation (RAG) system
for answering questions based on Sanskrit documents. The entire system
runs on CPU-only inference, as required in the assignment.

------------------------------------------------------------------------

System Architecture

The system consists of the following components:

1.  Document Loader
    -   Loads Sanskrit text file (UTF-8 encoded).
2.  Text Chunking
    -   Splits document into smaller chunks (500 characters each).
3.  Embedding Model
    -   Uses ‘paraphrase-multilingual-MiniLM-L12-v2’ to generate
        embeddings.
4.  Vector Database
    -   FAISS (CPU version) used for similarity search.
5.  Retriever
    -   Retrieves top-k (k=3) relevant chunks based on L2 distance.
6.  Generator
    -   Uses ‘google/flan-t5-base’ model for answer generation on CPU.

------------------------------------------------------------------------

Technologies Used

-   Python
-   FAISS (CPU)
-   Sentence Transformers
-   HuggingFace Transformers
-   Google Colab (CPU Runtime)

------------------------------------------------------------------------

How to Run

1.  Install dependencies:

    pip install faiss-cpu pip install sentence-transformers pip install
    transformers

2.  Upload the Sanskrit document (sanskrit.txt).

3.  Run the notebook.

4.  Ask questions using: ask_question(“Your Sanskrit question here”)

------------------------------------------------------------------------

Performance

-   Average response time: 4–7 seconds per query (CPU runtime).
-   Top-k retrieval: 3
-   Chunk size: 500 characters

------------------------------------------------------------------------

Folder Structure

RAG_Sanskrit_YourName/ │ ├── code/ │ ├── rag_colab.ipynb │ ├── data/ │
├── sanskrit.txt │ ├── report/ │ ├── RAG_Sanskrit_RAG_Report.pdf │ ├──
README.txt

------------------------------------------------------------------------

Notes

-   The system strictly runs on CPU (no GPU used).
-   Designed using modular RAG architecture.
-   Easily extendable to larger Sanskrit datasets.
