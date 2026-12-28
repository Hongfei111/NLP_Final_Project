# Structure-Aware Retrieval-Augmented Question Answering for Complex Documents

Natural Language Processing Course Project · Midterm Report · Track B — Demonstration

**Team members** · Xinhao Fu (付炘浩), Jiaquan Fu (付家权), Huiyu Zhu (朱荟宇)

## 1. Progress Summary

Our project focuses on answering questions about complex PDF documents. Given a PDF and a natural language question, the system retrieves relevant evidence and generates a short answer. It also returns the supporting passages and page numbers so that users can verify the answer.

We use retrieval-augmented generation (RAG). The system splits a document into chunks, retrieves those most relevant to the question, and passes them to a large language model to generate an answer. Chunk boundaries can follow a fixed length or reflect section headings, paragraph breaks, and table structure. Our midterm experiments focus on one question. **How does using document structure to guide chunking affect evidence retrieval, answer quality, and the number of tokens sent to the model?**

We implemented the full pipeline, from PDF parsing and chunking through vector retrieval, answer generation, and automated evaluation. Docling reads the PDF’s text layer and identifies headings, paragraphs, and table structure. The system organizes these elements into blocks, recording their reading order, section membership, and physical page numbers in the PDF. We then apply three strategies to produce searchable chunks.

| Experiment | Chunking strategy | Method |
| --- | --- | --- |
| E1 | Fixed-length chunking | Concatenate content in reading order and apply a sliding window with an overlap of 32 content tokens between consecutive windows. |
| E2 | Docling hybrid chunking | Use Docling’s built-in `HybridChunker` and retain the context it adds to each chunk, including headings. |
| E3 | Custom structure-aware chunking | Merge adjacent paragraphs within the same section. Split long tables into groups of data rows, retaining column headers and captions in each chunk whenever possible. |

All three experiments use the same retrieval and question-answering pipeline. BGE encodes each chunk and each question as a separate vector. The system retrieves the five most similar chunks from the specified PDF and selects evidence in rank order within the token budget. DeepSeek receives the selected text and page numbers and generates a short answer in English.

## 2. Preliminary Results

### 2.1 Experimental Setup

We selected questions from MMLongBench-Doc that have reference answers and rely on evidence from text or tables. We split the data by document so that the development and evaluation sets share no PDFs. The development set contains 8 questions across 3 PDFs. The evaluation set contains **100 questions across 30 PDFs**, including 48 text-only questions and 52 that involve tables.

We used `BAAI/bge-small-en-v1.5` for retrieval and `deepseek-chat` for answer generation. Each chunk was limited to 320 BGE tokens. The total evidence budget per question was 2048 BGE tokens, including evidence identifiers and page numbers.

### 2.2 Evaluation Results

| Experiment | Page Recall@5 | Page Hit@5 | QA Score | Strict Accuracy | Mean Input Tokens |
| --- | ---: | ---: | ---: | ---: | ---: |
| E1 | 63.18% | 73.47% | **25.58%** | **24.00%** | 1611.52 |
| E2 | 64.91% | 79.59% | 19.44% | 18.00% | 995.97 |
| E3 | **68.65%** | **83.67%** | 22.62% | 19.00% | **879.95** |

For the top five retrieved chunks, **Page Recall@5** measures the average fraction of reference pages covered, and **Page Hit@5** measures the proportion of questions with at least one reference page retrieved. **QA Score** is the average answer score with partial credit, and **Strict Accuracy** is the proportion of questions receiving full credit. **Mean Input Tokens** is the average number of tokens sent to DeepSeek per question.

**E3 achieved the highest page recall, while E1 achieved the highest QA Score.** Compared with E1, E3 improved page recall by 5.47 percentage points and reduced mean input tokens by approximately 45.4%, but its QA Score was 2.96 percentage points lower. Compared with E2, which also uses document structure, E3 improved page recall by 3.74 percentage points and QA Score by 3.18 percentage points.

## 3. Challenges

**A page hit does not guarantee complete evidence.** Across 45 questions requiring evidence from multiple pages, E3 retrieved at least one reference page for 84.44% of questions but covered all reference pages for only 28.89%. Its QA Score on these questions was 6.67%. We need to check whether the chunks sent to the model contain the key facts needed to answer each question.

**A fixed retrieval count yields different amounts of context.** The model received a similar number of chunks per question in all three experiments. E3 generally produced shorter chunks, which may omit nearby information needed to interpret the retrieved text.

| Experiment | Indexed Chunks | Mean Chunk Length (BGE Tokens) | Mean Length as a Share of the 320-Token Limit | Mean Chunks Used per Question |
| --- | ---: | ---: | ---: | ---: |
| E1 | 3247 | 318.79 | 99.6% | 4.54 |
| E2 | 6724 | 150.59 | 47.1% | 4.86 |
| E3 | 7028 | 138.89 | 43.4% | 4.96 |

## 4. Plan Adjustment

| Aspect | Adjustment to the proposal and rationale |
| --- | --- |
| Evaluation scope | We focused on questions answerable from text and tables. We disabled OCR, enabled table structure recognition, and excluded questions requiring image interpretation or visual reasoning to focus the comparison on chunking strategies. |
| Experiment sequence | We completed E1–E3 without post-retrieval context expansion. These results provide baselines for measuring the effect of context expansion in the next phase. |
| Additional experiment | E3 produced shorter chunks, and some answers required evidence scattered across chunks. We therefore added an experiment to test whether compressed context can make effective use of each chunk’s remaining token budget before indexing. |

## 5. Next Steps

We will evaluate two approaches to adding context separately, using E3 as the common baseline.

| Planned experiment | When and how context is added | Research question |
| --- | --- | --- |
| E4 — Hierarchical context expansion | After retrieval, use section membership and reading order to select related passages from the same section as each retrieved chunk. Remove duplicates and fit the passages within the evidence budget. | Can additional source passages improve answer completeness while keeping the original retrieval ranking fixed? |
| E5 — Context enrichment through compression | Before indexing, preserve the original chunk and compress key information from adjacent content to fit its remaining token budget. Then encode the enriched chunk. | How does the added context affect retrieval rankings and final answer quality? |

We will use the development set to determine how much context to include and how to compress it. We will then fix these settings and compare both approaches with E3 on the same evaluation set. Finally, we will build an interactive demonstration that displays answers, supporting passages, and source pages, and complete the final report.

## 6. Individual Contributions

| Team member | Work completed |
| --- | --- |
| Xinhao Fu (付炘浩) · Document parsing and chunking | Integrated Docling and created a common representation for paragraphs, headings, and tables that preserves page numbers, section paths, and references to source elements. Implemented E1–E3, checked chunk lengths and source pages, and compiled chunking statistics and comparative examples. |
| Jiaquan Fu (付家权) · Data and retrieval | Selected MMLongBench-Doc samples and finalized the development and evaluation splits. Implemented BGE encoding, top-five retrieval within each document, and page-level metrics. Manually spot-checked three PDFs. |
| Huiyu Zhu (朱荟宇) · Question answering and evaluation | Integrated DeepSeek, assembled prompts within the evidence budget, and implemented short-answer generation. Adapted the answer scoring rules, integrated the batch experiment pipeline, and summarized answer quality, latency, and token usage. |
