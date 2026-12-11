# Learning Goal 2

**Title:**
Evaluating Fairness, Bias and Ethical Risks in AI-Powered Applications

---

## 1. What will you achieve?

I aim to develop a deeper understanding of responsible Artificial Intelligence (AI) development by exploring the ethical, societal and environmental consequences of AI technologies. While my academic background has primarily focused on the technical and theoretical aspects of AI and Machine Learning, I want to develop the ability to critically evaluate how these technologies affect individuals, communities and the environment.

I will focus on five dimensions of responsible AI:

- **Fairness and Bias:** how AI models can produce biased or discriminatory outcomes and how these issues can be identified and reduced.
- **Privacy and Data Protection:** how AI systems collect, process and use personal information, including the risks of data misuse.
- **Transparency:** why people should know when they are dealing with AI and understand how it works.
- **Accountability:** who is responsible when an AI system causes harm.
- **Environmental Sustainability:** the energy and resource cost of AI, and why efficient systems matter.

To apply this knowledge, I will evaluate **two real-world AI applications**:

1. the COMPAS recidivism risk tool (a well-documented case of unfair error rates), and
2. the Dutch childcare benefits algorithm scandal (a government system that discriminated against people with a foreign background).

I will build a structured Responsible AI evaluation framework (a checklist of practical questions) based on the EU's Ethics Guidelines for Trustworthy AI, use it on both cases, and then apply it to our Big Project chatbot to identify ethical risks and recommend improvements before deployment.

**I will be finished when:**

I have read the short reading list in section 3, evaluated two real-world AI applications, completed a responsible AI assessment of our Big Project chatbot and produced a documented evaluation framework containing identified risks and practical recommendations.

---

## 2. Why do you want to achieve it?

I am currently pursuing a B.Tech in Computer Science with a specialisation in Artificial Intelligence and Machine Learning at my home university, Woxsen University. My previous academic experience has focused on the technical and theoretical side of AI: understanding machine learning algorithms, developing models and exploring applications. We were rarely taught to think about the ethical implications and potentially harmful uses of AI, so this area has received comparatively little practical attention in my learning so far.

Through the AI for Good minor at THUAS, I want to explore a different dimension of artificial intelligence that goes beyond building models. I want to understand the responsibilities that come with building AI technologies and how they affect society, building on what we learnt in Term 1, and I want to explore it in depth in our Big Project.

As AI becomes part of everyday life, it can create significant benefits but also risks such as discrimination, misinformation, privacy violations, manipulation and environmental costs. I believe that understanding these consequences is just as important as understanding how the technology works.

This goal is especially relevant to my Big Project, where I am developing an AI-powered chatbot for newcomers in The Hague. Our objective is to make information more accessible, but I also need to consider how the system handles personal information, whether it gives fair and reliable answers to users from different backgrounds, and how we prevent it from generating misleading information.

I want to challenge myself to think beyond the perspective of a developer and consider the wider consequences of the technologies I create. Ultimately, I want to become an AI/ML engineer who builds functional and innovative systems and also knows how to develop and use them responsibly.

---

## 3. How will you achieve it?

To keep this focused, I have chosen a short, fixed reading list instead of researching everything. Each step names exactly what I will read. In total this is about 10 hours of reading, spread over the timeline.

### Step 1: Foundations (3 to 8 December, about 2 hours)

- **Ethics Guidelines for Trustworthy AI** (European Commission High-Level Expert Group on AI, 2019). I will read only the executive summary and the list of the seven key requirements (human agency, technical robustness, privacy and data governance, transparency, diversity and non-discrimination, societal and environmental wellbeing, accountability). This is the backbone of my evaluation framework.
- **OECD AI Principles.** The short official page with the five principles (about 30 minutes).

### Step 2: Fairness and bias (8 to 14 December, about 2.5 hours)

- **"Machine Bias"** by ProPublica (2016), the investigation into the COMPAS tool. This is my first case study.
- **Amnesty International, *Xenophobic Machines* (2021).** The executive summary only, on the Dutch childcare benefits algorithm. This is my second case study and is directly relevant to people living in the Netherlands.

### Step 3: Privacy, transparency and accountability (14 to 18 December, about 2 hours)

- **GDPR**, only Article 5 (principles, including data minimisation) and Article 22 (automated decision-making).
- **EU AI Act (Regulation 2024/1689)**, only Article 50, the transparency duties, including telling users they are talking to an AI.

Accountability is covered by the corresponding requirement in the Trustworthy AI guidelines from Step 1, so I need no extra reading for it.

### Step 4: Sustainable AI (16 to 18 December, about 1 hour)

- **"Energy and Policy Considerations for Deep Learning in NLP"** (Strubell et al., 2019). I will read the abstract, introduction and conclusion, and take one or two numbers I can quote. I will not measure our chatbot's footprint exactly; I will only explain the main sources of impact and give simple recommendations.

### Step 5: Build the evaluation framework (19 to 22 December)

I will turn the seven requirements from the Trustworthy AI guidelines into a one-page checklist of yes/no/partial questions covering my five dimensions: fairness, privacy, transparency, accountability and sustainability.

### Step 6: Apply the framework (22 to 28 December)

- **Case study 1:** COMPAS, using the ProPublica article.
- **Case study 2:** the Dutch childcare benefits algorithm, using the Amnesty summary.
- **Our Big Project chatbot:** I will go through the checklist with the real system, looking at how user questions and chat logs are stored (GDPR), whether users are told they are talking to an AI (AI Act Article 50), whether answers are accurate and fair for users from different backgrounds, and what the energy cost of the language model is. I will discuss the findings with my teammates.

### Step 7: Document and reflect (29 December to 11 January)

I will write a comparison of the two cases and our chatbot, a list of risks with practical recommendations, and a short personal reflection on how this changed the way I think about building AI.

### How I will make sure I really learn it

I will keep a dated progress log (section 6) with a three-line summary of each source I read: the main point, one thing that surprised me and how it connects to our chatbot. I will ask Rik Boss to review my framework once it is drafted, and my teammates to challenge my findings about our chatbot. If I fall behind, I will shorten the reading before I cut the framework or the chatbot assessment.

---

## 4. Who or what do you need?

**People:**

- **Project teammates:** discuss potential ethical risks in our Big Project chatbot and agree on practical improvements.
- **Project supervisor (Rik Boss):** feedback on my evaluation framework and on the relevance of the ethical criteria.

**Reading list (everything I need is free and online):**

| Area | Source |
|---|---|
| Framework backbone | Ethics Guidelines for Trustworthy AI (EC High-Level Expert Group, 2019), executive summary and seven requirements |
| Principles | OECD AI Principles (short page) |
| Law | GDPR (Articles 5 and 22); EU AI Act (Article 50) |
| Fairness and case studies | ProPublica "Machine Bias"; Amnesty International, *Xenophobic Machines* (2021), executive summary |
| Sustainability | Strubell et al. (2019) |

**Tools & software:**

- Spreadsheet software for the checklist and for recording and comparing evaluation results.
- GitHub for documenting my framework and portfolio evidence.
- Google Scholar to find the papers above.
- Python and Google Colab (optional), only if I decide to run a small bias demonstration.

**Data & resources:**

- The documents in the reading list above.
- Documentation and test scenarios from our Big Project chatbot.

**Possible obstacles, and what I will do about them:**

| Obstacle | What I will do |
|---|---|
| Environmental impact is difficult to measure | I will rely on published figures, quote them carefully and state that estimates differ by hardware and deployment. |
| Limited time alongside my technical learning goal | I will stick to the short reading list and protect the framework and chatbot assessment. |
| Legal texts are long and hard to read | I will read only the named articles and use official summaries to confirm that I understood them. |
| Different opinions about ethical AI practices | I will support my conclusions with the guidelines and documented evidence, and acknowledge competing perspectives. |

---

## 5. Timeline

**Start date:** December 3, 2026 (upon approval)

**Target completion date:** January 11, 2027 (one week before the January 18 deadline)

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Foundations read (Trustworthy AI guidelines, OECD) and fairness readings finished. The two case studies are chosen | 11 December 2026 |
| 2 | Privacy, transparency, accountability and sustainability readings finished. Draft framework checklist ready | 18 December 2026 |
| 3 | Framework applied to the two case studies and to our Big Project chatbot. Risks and improvements documented | 28 December 2026 |
| 4 | Final framework, comparative analysis, recommendations and personal reflection finished for the portfolio | 11 January 2027 |

### Gantt chart

```mermaid
gantt
    title Responsible AI Learning Goal Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Reading
    Foundations (EU guidelines, OECD) :a1, 2026-12-03, 2026-12-08
    Fairness and bias readings                :a2, 2026-12-08, 2026-12-14
    Privacy, transparency, accountability     :b1, 2026-12-14, 2026-12-18
    Sustainable AI readings                   :b2, 2026-12-16, 2026-12-18

    section Framework and Evaluation
    Build evaluation framework                :c1, 2026-12-19, 2026-12-22
    Evaluate two case studies                 :c2, 2026-12-22, 2026-12-26
    Assess Big Project chatbot                :c3, 2026-12-26, 2026-12-28

    section Final Documentation
    Prepare recommendations                   :d1, 2026-12-29, 2027-01-05
    Comparative analysis and reflection       :d2, 2027-01-05, 2027-01-09
    Final portfolio documentation             :d3, 2027-01-09, 2027-01-11
```

---

## 6. Progress log

_Update this as you go through Term 2. Short entries are fine, but date them._

| Date | What I did | Where I am now |
|---|---|---|
|  |  |  |
