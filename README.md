# Retrieval-Augmented Generation (RAG) Project

**Course**: Artificial Intelligence (ARTI)
**Topic**: Knowledge-Intensive NLP Tasks using RAG
**Paper**: [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al., 2020)](https://arxiv.org/abs/2005.11401)

## Project Overview

This project reproduces and explores the RAG architecture, which combines a pre-trained **retriever** (Dense Passage Retriever - DPR) and a pre-trained **generator** (BART/RAG-Token) to solve open-domain Question Answering tasks.

The project evolves from basic data loading to a full-fledged RAG pipeline with re-ranking and advanced evaluation.

## 🚀 Key File

- **`RAG_Project_Notebook.ipynb`**: The complete, consolidated project notebook containing the final implementation, including:
  - Robust Data Loading (Kaggle/Local)
  - Recursive Chunking & Metadata Enrichment
  - FAISS Indexing & Visualization
  - **Advanced Pipeline**: Retrieval + Cross-Encoder Re-Ranking + Generation
  - **Dashboard Evaluation**: Faithfulness/Relevance metrics with heatmap visualizations.

## Structure (Historical)

The project was originally organized by weekly deliverables, which serve as a history of development:

- **Week 1**: Literature Review & Setup
- **Week 2**: Data & Core Components
- **Week 3**: Reproduction Pipeline (End-to-End)
- **Week 4**: Evaluation (EM & F1 Score)
- **Week 5**: Modifications (Impact of retrieved documents $k$)
- **Week 6**: Final Experiments & Conclusion

## Prerequisites

To run this project, you need the following installed:

- **Python 3.8+**
- **Jupyter Notebook** or **JupyterLab**

## Installation

1. **Clone or download** this repository.
2. **Create the virtual Environment**. It is recommended to create a virtual environment to manage dependencies. Open your terminal/command prompt and run:

    ```bash
    python -m venv .venv
    ```

3. **Activate the virtual environment**. Run:

    ```bash
    # On Windows:
    .venv\Scripts\activate
    # On macOS/Linux:
    source .venv/bin/activate
    ```

4. **Upgrade pip**. Run:

    ```bash
    pip install --upgrade pip
    ```

5. **Install dependencies**. Run:

    ```bash
    pip install torch transformers datasets faiss-cpu python-pptx sentence-transformers langchain langchain-community seaborn matplotlib pandas scikit-learn
    ```

    *(Note: If you encounter issues with missing libraries during execution, simply install them using `pip install <library_name>`)*

6. **Run the notebook**. Open `RAG_Project_Notebook.ipynb` in Jupyter Notebook or JupyterLab.

## Usage

1. **Launch Jupyter Notebook**:

    ```bash
    jupyter notebook
    ```

2. **Open the Notebook**: Navigate to `RAG_Project_Notebook.ipynb` in the browser interface and open it.
3. **Run Cells**: Execute the cells sequentially to reproduce the analysis.

## References

- [Kaggle Dataset: Sample RAG Knowledge Item Dataset](https://www.kaggle.com/datasets/jpmiller/sample-rag-knowledge-item-dataset)
- [Original Paper: Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
