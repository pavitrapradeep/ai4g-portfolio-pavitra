# Learning Goal 1

**Title:**
Design and Development of a Multilingual Retrieval-Augmented Generation (RAG)

---

## 1. What will you achieve?
I aim to design, implement, evaluate and optimise an end-to-end Retrieval-Augmented Generation (RAG) pipeline for our project's chatbot. The system will use information collected from three official Hague sources to answer questions from newcomers accurately, using retrieved information as the basis for its responses.

The pipeline will involve processing and cleaning source documents, implementing text chunking, generating embeddings, retrieving relevant information and integrating a Large Language Model (LLM) to generate context-grounded answers.

The chatbot must:

Retrieve relevant information from the collected official documents.

Provide answers based strictly on the retrieved context rather than relying on unsupported model knowledge.

Include the correct official source URL alongside its answers.

Respond with "I don't know" when the retrieved information is insufficient to answer a question.

I will implement and compare two retrieval approaches:

BM25 Keyword Retrieval: Implement keyword-based document retrieval using the BM25 algorithm and the rank_bm25 library.

Semantic Retrieval: Implement embedding-based retrieval using a text embedding model and vector similarity search through FAISS or Chroma.

I will evaluate both methods using a benchmark dataset of 20 realistic newcomer questions with predefined reference answers and verified source URLs.

After comparing their performance, I will select the stronger retrieval approach and conduct two optimisation rounds, experimenting with parameters such as chunk size, chunk overlap, retrieval top-k and other relevant configurations.

For each implementation, I will measure:

Top-3 Hit Rate: Whether the correct source page appears among the three highest-ranked retrieved chunks.

Correct-Citation Share: The percentage of generated answers that provide the correct supporting source URL.

Answer Correctness: Whether the generated answer is correct, partially correct or incorrect, based on predefined evaluation criteria.

**I will be finished when:**

My portfolio contains a functional RAG pipeline, two implemented retrieval approaches, a 20-question benchmark dataset, a comparative results table covering BM25 and both optimisation rounds of the embedding-based approach, and a documented analysis of at least three failure cases with the improvements made to address them.


---

## 2. Why do you want to achieve it?

I am currently pursuing a B.Tech in Computer Science with a specialisation in Artificial Intelligence and Machine Learning at Woxsen University. My academic background has provided me with experience in Python programming, machine learning algorithms, data processing, model development and AI applications. I have also worked with LLM APIs and developed AI-powered prototypes through academic projects and hackathons.

Since I am responsible for the backend and AI integration aspects of our Big Project, developing a reliable RAG pipeline is an important step towards delivering a chatbot that provides newcomers with accurate information supported by official Hague sources.

Although I have experience integrating existing AI models and APIs, I want to move beyond API integration and understand how complete AI systems are engineered. I particularly want to develop practical knowledge of information retrieval, semantic search, vector databases, LLM orchestration and the evaluation of generated responses.

This learning goal will allow me to apply my existing AI/ML knowledge to a real-world application while developing more advanced skills in applied AI engineering.

I also want to understand how to measure the reliability of an AI system rather than judging its performance only by whether its answers sound convincing. Comparing retrieval methods, analysing incorrect responses and improving the pipeline through experimentation will help me develop a more systematic approach to building AI applications.

Ultimately, I want to become more confident in independently designing, implementing, evaluating and optimising AI-powered systems. A documented and tested RAG implementation will also provide valuable technical evidence for my portfolio and future career in AI engineering.

---

## 3. How will you achieve it?



1.Collect and prepare the data: Identify three relevant official Hague sources, check their robots.txt files and terms of use, collect permitted information, clean the extracted text and record the original URLs and collection dates.

Create the evaluation dataset: Prepare 20 realistic newcomer questions with reference answers and verified source URLs. Ask a group member to review five questions and establish predefined criteria for evaluating answer correctness.

Implement document processing and chunking: Develop a Python script to clean documents, divide them into fixed-size text chunks with configurable overlap and preserve source metadata.

Build BM25 retrieval: Use rank_bm25 to implement keyword-based retrieval, rank document chunks against user questions and retrieve the most relevant results.

Build semantic retrieval: Select an embedding model, convert document chunks and questions into vector representations and implement similarity search using FAISS or Chroma.

Integrate an LLM: Connect the retrieval pipeline to an LLM API and create a prompt that restricts responses to retrieved context, includes supporting source URLs and returns "I don't know" when sufficient evidence is unavailable.

Integrate the pipeline into the chatbot: Connect the implementation to our existing Streamlit prototype where possible.

Run baseline evaluations: Test both BM25 and semantic retrieval using the same 20 questions. Record Top-3 Hit Rate, Correct-Citation Share and Answer Correctness.

Compare retrieval methods: Analyse the results and select the stronger retrieval approach for further optimisation.

Conduct optimisation round 1: Investigate the weaknesses identified in the baseline results and adjust parameters such as chunk size, overlap or retrieval top-k. Record the updated results.

Conduct optimisation round 2: Make further improvements based on the first optimisation round and repeat the evaluation using the same benchmark dataset.

Analyse failure cases: Identify at least three failures, determine whether they originated from document processing, chunking, retrieval, generation or citation handling, and document the solutions.

Document the final implementation: Prepare a comparative results table, technical documentation, before-and-after examples and a reflection on the pipeline's limitations and performance.

How I will learn it: I will use official library documentation, technical articles, open-source RAG implementations and hands-on experimentation. I will document technical problems, debugging approaches and solutions in a dated progress log. AI tools may be used for debugging and understanding unfamiliar concepts, but I will ensure I understand the implementation and personally conduct the evaluation and failure analysis.


---

## 4. Who or what do you need?

Benjamin: Code reviews, technical feedback and suggestions for improving the implementation.

Sandra: Coordination on the official Hague documents to ensure that the RAG pipeline uses the same source collection as the project.

Project supervisor(Rik Boss): Guidance, feedback and validation of the learning process.

**Tools & software:**

Python for the implementation and experimentation.

rank_bm25 for BM25 keyword retrieval.

An embedding model for semantic representation of documents and queries.

FAISS or Chroma for vector indexing and similarity search.

An LLM API for context-grounded answer generation.

Streamlit for chatbot integration.

Git and GitHub for version control and documenting implementation progress.

Spreadsheet software for recording evaluation results.

**Data & resources:**
Publicly accessible information from three official Hague sources.

A benchmark dataset of 20 newcomer questions with reference answers and verified URLs.

Official documentation for Python libraries, embedding models and vector databases.

Open-source RAG implementations and technical tutorials.

Research articles and learning resources covering information retrieval, embeddings and RAG evaluation.

**Possible obstacles, and what I will do about them:**
The team decides against using RAG in the final product: I will still complete the implementation as an individual learning objective and document its performance in comparison with the approach selected by the team.

Web pages contain messy HTML or have collection restrictions: I will review the relevant terms of use and robots.txt files before collecting information. If automated extraction is unreliable, I will use permitted manual collection and cleaning methods.

Answer evaluation becomes subjective: I will establish clear scoring criteria before running the experiments and ask a group member to independently review five questions or answers.

The benchmark dataset is relatively small: I will acknowledge the limitation of using 20 questions and avoid making broad statistical claims about the performance of RAG systems.

API costs or rate limits: I will initially test the implementation with five questions before running the complete benchmark. Where practical, I will use local embedding models and cache embeddings to reduce unnecessary API calls.

Retrieval quality is poor: I will inspect retrieved chunks separately from generated answers to identify whether failures originate in retrieval or generation. I will then experiment with chunking, retrieval parameters and prompt constraints.

---

## 5. Timeline

**Start date:**
Start date: December 3, 2026 (upon approval)



**Target completion date:**January 11, 2027 (one week before the January 18 deadline).

Milestone

What is done by then
| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Three official sources collected, 20 benchmark questions prepared and evaluation criteria finalised | 11 December 2026 |
| 2 | Document-processing, text chunking and BM25 keyword retrieval implemented and tested | 18 December 2026 |
| 3 | Embedding-based retrieval and LLM integration completed. Baseline evaluation results recorded for both retrieval methods | 28 December 2026 |
| 4 | Two optimisation rounds completed. Final comparison table, failure analysis and portfolio documentation finished | 11 January 2027 |

### Gantt chart

_Replace the example below with your own. See [GANTT_CHART_GUIDE.md](GANTT_CHART_GUIDE.md).
GitHub renders this automatically - you do not need any extra software._

```mermaid
gantt
    title RAG Pipeline Development Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Data Preparation
    Collect official Hague sources       :a1, 2026-12-03, 2026-12-08
    Prepare 20 questions and scoring     :a2, 2026-12-06, 2026-12-11

    section Retrieval Development
    Document cleaning and chunking      :b1, 2026-12-12, 2026-12-15
    BM25 retrieval implementation       :b2, 2026-12-15, 2026-12-18
    Embedding and vector retrieval      :b3, 2026-12-19, 2026-12-24
    LLM integration and generation      :b4, 2026-12-24, 2026-12-28

    section Evaluation and Optimisation
    Baseline evaluation                 :c1, 2026-12-28, 2026-12-30
    Optimisation round 1                :c2, 2026-12-30, 2027-01-03
    Optimisation round 2                :c3, 2027-01-04, 2027-01-07

    section Final Documentation
    Failure analysis and comparison     :d1, 2027-01-07, 2027-01-09
    Final documentation and reflection  :d2, 2027-01-09, 2027-01-11
```

---

## 6. Progress log

_Update this as you go through Term 2. Short entries are fine - but date them._

| Date | What I did | Where I am now |
|---|---|---|
|  |  |  |
