# Learning Goal 1

**Title:**
Design and Development of a Retrieval-Augmented Generation (RAG)

---

## 1. What will you achieve?

I aim to design, implement, evaluate and optimise an end-to-end Retrieval-Augmented Generation (RAG) pipeline for our project's chatbot, built with the LlamaIndex framework. The system will use information collected from three official Hague sources to answer questions from newcomers accurately, using retrieved information as the basis for its responses.

The pipeline will involve processing and cleaning source documents, implementing text chunking, generating embeddings, retrieving relevant information and integrating a Large Language Model (LLM) to generate context-grounded answers.

To build a solid theoretical foundation first, I will also complete two structured courses:

- **Simplilearn: Basics of Natural Language Processing** (free SkillUp course), completed with its certificate.
- **IBM SkillsBuild: one AI/NLP-related course from the University Catalog**, completed with its badge or certificate.

The chatbot must:

- Retrieve relevant information from the collected official documents.
- Provide answers based strictly on the retrieved context rather than relying on unsupported model knowledge.
- Include the correct official source URL alongside its answers.
- Respond with "I don't know" when the retrieved information is insufficient to answer a question.

I will implement and compare two retrieval approaches:

- **BM25 Keyword Retrieval:** keyword-based document retrieval using the BM25 algorithm and the `rank_bm25` library.
- **Semantic Retrieval:** embedding-based retrieval using a text embedding model and vector similarity search through ChromaDB (managed with LlamaIndex).

I will evaluate both methods using a benchmark dataset of 15 realistic newcomer questions with predefined reference answers and verified source URLs.

After comparing their performance, I will select the stronger retrieval approach and conduct two optimisation rounds, experimenting with parameters such as chunk size, chunk overlap, retrieval top-k and other relevant configurations.

For each implementation, I will measure:

- **Top-3 Hit Rate:** whether the correct source page appears among the three highest-ranked retrieved chunks.
- **Correct-Citation Share:** the percentage of generated answers that provide the correct supporting source URL.
- **Answer Correctness:** whether the generated answer is correct, partially correct or incorrect, based on predefined evaluation criteria.

**I will be finished when:**

My portfolio contains:

- the Simplilearn NLP course certificate and the IBM SkillsBuild badge or certificate,
- a short written summary of what I learned from each course and where I applied it in the project,
- a functional RAG pipeline,
- two implemented retrieval approaches,
- a 15-question benchmark dataset,
- a comparative results table covering BM25 and both optimisation rounds of the embedding-based approach, and
- a documented analysis of at least three failure cases with the improvements made to address them.

---

## 2. Why do you want to achieve it?

I am currently pursuing a B.Tech in Computer Science with a specialisation in Artificial Intelligence and Machine Learning at Woxsen University. My academic background has provided me with experience in Python programming, machine learning algorithms, data processing, model development and AI applications. I have also worked with LLM APIs and developed AI-powered prototypes through academic projects and hackathons.

Since I am responsible for the backend and AI integration aspects of our Big Project, developing a reliable RAG pipeline is an important step towards delivering a chatbot that provides newcomers with accurate information supported by official Hague sources.

Although I have experience integrating existing AI models and APIs, I want to move beyond API integration and understand how complete AI systems are engineered. I particularly want to develop practical knowledge of information retrieval, semantic search, vector databases, LLM orchestration and the evaluation of generated responses.

Working with text is at the heart of this project, so I want to understand the fundamentals of Natural Language Processing (how text is cleaned, tokenised and represented) instead of treating those steps as a black box. The Simplilearn NLP course and the IBM SkillsBuild course give me this foundation in a structured way, and they are also recognised, verifiable certificates for my portfolio.

I also want to understand how to measure the reliability of an AI system rather than judging its performance only by whether its answers sound convincing. Comparing retrieval methods, analysing incorrect responses and improving the pipeline through experimentation will help me develop a more systematic approach to building AI applications.

Ultimately, I want to become more confident in independently designing, implementing, evaluating and optimising AI-powered systems. A documented and tested RAG implementation, backed by completed courses, will provide valuable evidence for my portfolio and future career in AI engineering.

---

## 3. How will you achieve it?

I will learn this in three layers: structured courses for the theory, hands-on building for the skills, and regular feedback and reflection to make sure I actually understand what I build.

**Layer 1: Structured courses (theory)**

1. **Simplilearn, Basics of Natural Language Processing (3 to 8 December).** I will complete the full course, take notes on text preprocessing, tokenisation and text representation, and finish the final assessment to earn the certificate. Right after finishing, I will apply the concepts to my own project by writing the document-cleaning step for the Hague sources.
2. **IBM SkillsBuild, University Catalog (9 to 16 December).** I will choose one AI/NLP-related course from the catalog that supports embeddings, language models or AI applications, and complete it with its badge or certificate. I will note down at least three ideas from it that I can use when building the embedding-based retrieval and the LLM prompt.
3. **LlamaIndex (alongside the courses).** I will work through the official LlamaIndex documentation and starter tutorials in short sessions, and note down in my own words what each part is for, so I understand the framework I am using rather than copying examples.
4. **Course summary.** After each course, I will write a short summary (about half a page) in my own words: what I learned, what was new to me and where I used it in the project. These go in my portfolio as evidence for CIE-1.

**Layer 2: Learning by building (skills)**

- I will build the pipeline in small steps, one new skill per week (data collection, chunking, BM25, embeddings, LLM integration), matching the four milestones in the timeline.
- I will only move to the next step when I can explain the previous one without looking at my notes.
- When something breaks, I will try to debug it myself first using official documentation (LlamaIndex, `rank_bm25`, ChromaDB, the embedding model's docs, the LLM API docs) before asking for help.
- I will use AI tools only to explain unfamiliar concepts and help with debugging. I will make sure I understand every line of code I keep, and I will personally run the evaluation and the failure analysis.

**Layer 3: Feedback and reflection (making sure I really learn)**

- **Benjamin** reviews my code and gives technical feedback at the end of each milestone.
- **Sandra** and I check that my pipeline uses the same official sources as the rest of the project.
- **Rik Boss** gives feedback on my learning process and validates my progress.
- **A group member** independently reviews five of my benchmark questions and answers, which gives me an outside check on my judgement.
- I will keep a **dated progress log** (section 6) with what I did, what went wrong, what I learned and what is next, and I will update it at least twice a week.
- At the end of each milestone I will write a short reflection: what I understood well, what I am still unsure about and what I will do differently.

**Staying on track:** I will check my progress against the four milestones every week. If I fall behind, for example because of exams or the holidays, I will reduce the scope early and discuss it with my supervisor rather than waiting for the deadline.

---

## 4. Who or what do you need?

**People:**

- **Benjamin:** code reviews, technical feedback and suggestions for improving the implementation.
- **Sandra:** coordination on the official Hague documents to ensure that the RAG pipeline uses the same source collection as the project.
- **Project supervisor (Rik Boss):** guidance, feedback and validation of the learning process.
- **One group member:** independent review of five benchmark questions and answers.

**Courses and learning resources:**

- Simplilearn, Basics of Natural Language Processing (free SkillUp course): https://www.simplilearn.com/learn-basics-of-natural-language-processing-free-course-skillup?term=Natural
- IBM SkillsBuild, University Catalog (one AI/NLP-related course): https://skillsbuild.org/learning-catalog/university-catalog
- Official LlamaIndex documentation and tutorials, plus documentation for the other Python libraries, embedding models and vector databases.
- Open-source RAG implementations and technical tutorials.
- Research articles and learning resources covering information retrieval, embeddings and RAG evaluation.

**Tools & software:**

- Python for the implementation and experimentation.
- LlamaIndex as the main framework for the pipeline.
- `rank_bm25` for BM25 keyword retrieval.
- An embedding model for semantic representation of documents and queries.
- ChromaDB for vector indexing and similarity search.
- An LLM API for context-grounded answer generation.
- Streamlit for chatbot integration.
- Git and GitHub for version control and documenting implementation progress.
- Spreadsheet software for recording evaluation results.

**Data:**

- Publicly accessible information from three official Hague sources.
- A benchmark dataset of 15 newcomer questions with reference answers and verified URLs.

**Possible obstacles, and what I will do about them:**

| Obstacle | What I will do |
|---|---|
| The courses take longer than planned | I will study a fixed number of hours on set days each week and start the courses first, since they feed into the build. If needed, I will begin data collection in parallel. |
| The team decides against using RAG in the final product | I will still complete the implementation as an individual learning objective and document its performance in comparison with the approach selected by the team. |
| Web pages contain messy HTML or have collection restrictions | I will review the terms of use and `robots.txt` files before collecting information. If automated extraction is unreliable, I will use permitted manual collection and cleaning. |
| Answer evaluation becomes subjective | I will set clear scoring criteria before running experiments and ask a group member to independently review five questions or answers. |
| The benchmark dataset is relatively small | I will acknowledge the limitation of using 15 questions and avoid making broad statistical claims about RAG systems. |
| API costs or rate limits | I will first test with five questions before running the full benchmark. Where practical, I will use local embedding models and cache embeddings. |
| Retrieval quality is poor | I will inspect retrieved chunks separately from generated answers to see whether failures come from retrieval or generation, then experiment with chunking, retrieval parameters and prompt constraints. |

---

## 5. Timeline

**Start date:** December 3, 2026 (upon approval)

**Target completion date:** January 11, 2027 (one week before the January 18 deadline)

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Simplilearn NLP course completed and certificate saved. Three official sources collected, 15 benchmark questions prepared and evaluation criteria finalised | 11 December 2026 |
| 2 | IBM SkillsBuild course completed and badge or certificate saved. Document processing, text chunking and BM25 keyword retrieval implemented and tested | 18 December 2026 |
| 3 | Embedding-based retrieval and LLM integration completed. Baseline evaluation results recorded for both retrieval methods | 28 December 2026 |
| 4 | Two optimisation rounds completed. Final comparison table, failure analysis, course summaries and portfolio documentation finished | 11 January 2027 |

### Gantt chart

```mermaid
%%{init: {'theme': 'dark', 'gantt': {'fontSize': 11, 'barHeight': 26, 'barGap': 6, 'leftPadding': 100, 'sectionFontSize': 12}}}%%
gantt
    title RAG Pipeline Development Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d
    inclusiveEndDates
    todayMarker off

    section Courses
    NLP course         :e1, 2026-12-03, 2026-12-08
    IBM SkillsBuild    :e2, 2026-12-09, 2026-12-16

    section Data Prep
    Sources            :a1, 2026-12-03, 2026-12-08
    Questions          :a2, 2026-12-06, 2026-12-11

    section Retrieval
    Chunking           :b1, 2026-12-12, 2026-12-15
    BM25               :b2, 2026-12-15, 2026-12-18
    Embeddings         :b3, 2026-12-19, 2026-12-24
    LLM                :b4, 2026-12-24, 2026-12-28

    section Evaluation
    Baseline           :c1, 2026-12-28, 2026-12-30
    Optimise 1         :c2, 2026-12-30, 2027-01-03
    Optimise 2         :c3, 2027-01-04, 2027-01-07

    section Final Docs
    Analysis           :d1, 2027-01-07, 2027-01-09
    Docs               :d2, 2027-01-09, 2027-01-11
```

---

## 6. Progress log

_Update this as you go through Term 2. Short entries are fine, but date them._

| Date | What I did | Where I am now |
|---|---|---|
|  |  |  |
