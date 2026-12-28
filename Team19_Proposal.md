# Structure-Aware Retrieval-Augmented Question Answering for Complex Documents

Natural Language Processing Course Project · Project Proposal · Track B — Demonstration

**Team members** · Xinhao Fu (付炘浩), Jiaquan Fu (付家权), Huiyu Zhu (朱荟宇)

## 1. Background & Motivation

Retrieval-Augmented Generation (RAG) provides an effective framework for knowledge-intensive question answering by combining external knowledge retrieval with language generation (Lewis et al., 2020). However, conventional RAG systems typically split documents into relatively independent text chunks for retrieval. Strategies such as fixed-length chunking do not fully exploit the structural information embedded in complex documents.

Complex PDF documents, including academic papers and technical reports, contain rich organizational relationships among section headings, paragraph hierarchies, tables, and their captions or explanatory text. Ignoring these relationships may split semantic units at inappropriate boundaries, separate tables from their surrounding context, and make it difficult to connect information across paragraphs, thereby reducing retrieval quality and overall question-answering performance. Existing document-parsing tools such as Docling (Livathinos et al., 2025) can already extract and represent some document structure; nevertheless, how to make effective use of this information during retrieval and generation remains an open area for further exploration.

Accordingly, this project proposes a retrieval-augmented question-answering system for complex PDFs centered on two core techniques: **Structure-Aware Chunking** and **Hierarchical Context Expansion**. Comparative experiments will be conducted to evaluate the impact of document structure on system performance.

## 2. Problem Definition & Research Questions

This project focuses on digitally generated PDF documents containing structural elements such as multilevel headings, paragraphs, and tables. It investigates how document hierarchies can be utilized in RAG systems, with particular emphasis on the following three research questions:

- **RQ1:** Compared with conventional fixed-length chunking and existing structure-based chunking methods, can a custom structure-aware chunking strategy improve the retrieval of relevant evidence?
- **RQ2:** Can hierarchical context expansion applied to retrieved results further improve question-answering accuracy for complex documents?
- **RQ3:** How effective is the combination of structure-aware chunking and hierarchical context expansion, and what trade-off exists between performance gains and additional computational overhead?

## 3. Methodology & Technical Approach

The proposed RAG system will consist of four modules: document parsing, structure-aware chunking, retrieval and context construction, and answer generation.

First, PDF documents will be parsed using Docling (Livathinos et al., 2025) to extract headings, paragraphs, tables, and their hierarchical relationships. On this basis, a **Structure-Aware Chunking** strategy will be developed that jointly considers section boundaries, semantic units, and token-length constraints. The strategy will preserve content integrity as much as possible while controlling chunk size and retaining heading paths and structural metadata.

Second, a vector index will be built using a text embedding model to retrieve relevant chunks. A **Hierarchical Context Expansion** mechanism will then be introduced. Based on the structural relationships between each retrieved chunk and other document content, this mechanism will selectively add contextual information such as parent-section content, adjacent paragraphs, and table descriptions. The resulting evidence will be organized within a limited token budget for answer generation.

Finally, the retrieved context will be provided to a large language model to generate an answer together with the corresponding document-source information. An interactive demo will be developed to showcase the document question-answering workflow.

## 4. Experimental Design

The project plans to use MMLongBench-Doc (Ma et al., 2024) as the experimental dataset. It contains 135 long PDF documents and 1,091 question-answer pairs, covering scenarios involving textual content, tables, and cross-page information. It is therefore suitable for evaluating evidence retrieval and question-answering performance on complex documents.

The experiments will focus on the two core techniques. First, fixed-length chunking, Docling Hybrid Chunker, and the custom structure-aware chunking strategy will be compared. Second, hierarchical context expansion will be applied under different chunking strategies to assess both its independent contribution and its combined effect with structure-aware chunking. The experimental settings are as follows:

| Experiment | Chunking Strategy | Context Expansion |
| ---------- | ----------------- | ----------------- |
| E1 Basic Baseline | Fixed-Length | None |
| E2 Docling Baseline | Docling Hybrid | No Additional Expansion |
| E3 Custom Chunking | Structure-Aware | None |
| E4 Docling with Hierarchical Expansion | Docling Hybrid | Hierarchical |
| E5 Proposed Combined Approach | Structure-Aware | Hierarchical |

The retrieval model, generation model, and context budget will be kept as consistent as possible across experiments. Evaluation will cover three dimensions—**evidence localization, question-answering quality, and system efficiency**—using metrics such as evidence-page recall, answer accuracy, response latency, and token cost. Ablation studies, analyses grouped by question type, and representative error cases will also be used to examine the practical value and applicable conditions of structural information.

## 5. Expected Outcomes

The project is expected to deliver the following outcomes:

1. **System Implementation:** A functional system supporting PDF parsing, document indexing, natural-language question answering, and evidence-source display.
2. **Technical Implementation:** Completed modules for structure-aware chunking and hierarchical context expansion, together with a unified framework for comparison against existing methods.
3. **Experimental Analysis:** Experimental results comparing different methods in terms of evidence retrieval, question-answering accuracy, and system efficiency, accompanied by an analysis of the effectiveness and limitations of structural information.
4. **Project Deliverables:** Complete source code, setup and usage instructions, an interactive demo, and a final report conforming to the ACL template requirements.

## 6. Team Members & Responsibilities / Project Timeline

**Division of Responsibilities:**

- **Xinhao Fu (付炘浩):** Responsible for PDF parsing, document-structure representation, and the design and implementation of the structure-aware chunking module.
- **Jiaquan Fu (付家权):** Responsible for vector retrieval, the design and implementation of the hierarchical context expansion module, and the associated ablation studies.
- **Huiyu Zhu (朱荟宇):** Responsible for large-language-model-based question answering, automated evaluation, system integration, and demo development.

All team members will jointly participate in the literature review, analysis of experimental results, report writing, and in-class presentation.

**Project Timeline:**

- **Phase 1 (Project Initiation):** Complete the literature review, technical design, and dataset preparation.
- **Phase 2 (Before the Midterm Review):** Implement document parsing, the basic RAG pipeline, and the main chunking modules, and obtain preliminary experimental results.
- **Phase 3 (System Refinement):** Implement hierarchical context expansion and conduct comparative experiments, ablation studies, and error analysis.
- **Phase 4 (Final Submission):** Refine the system demo, consolidate the experimental results, and complete the final report and in-class presentation.

## References

[1] Lewis, P., et al. (2020). [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401). *Advances in Neural Information Processing Systems (NeurIPS)*.

[2] Livathinos, N., et al. (2025). [Docling: An Efficient Open-Source Toolkit for AI-driven Document Conversion](https://arxiv.org/abs/2501.17887). *AAAI 2025 Workshop on Open-Source AI for Mainstream Use*.

[3] Ma, Y., et al. (2024). [MMLongBench-Doc: Benchmarking Long-context Document Understanding with Visualizations](https://arxiv.org/abs/2407.01523). *Advances in Neural Information Processing Systems (NeurIPS)*.
