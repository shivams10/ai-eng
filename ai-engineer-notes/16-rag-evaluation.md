# Lesson 16: RAG Evaluation

> **Video:** [RAG Evaluation | The Most Imp AI Interview Question](https://www.youtube.com/watch?v=KhHr4Y6v2TE) · 43:13 · **Code:** [week4/rag_eval](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week4/rag_eval)

## In one minute

Your RAG gives an answer. Is it right? And if it is wrong, **which part is to blame**? That is what RAG evaluation finds out. You write a small set of questions with known correct answers (a **golden dataset**), run them through your real RAG, and score each step. Two metrics check retrieval: **context precision** and **context recall**. Three check the LLM's answer: **faithfulness**, **answer relevancy** and **correctness**. Each low score points to a different fix.

## What you will learn

- Why "right or wrong" is not enough for a RAG
- The three places where a RAG can fail
- What a golden dataset is and how to write one
- The five metrics, each with worked numbers
- The difference between faithfulness and correctness (a favourite interview question)
- What to change when a metric is low
- How an LLM can act as the examiner

## Why evaluation is harder than it looks

[[1:01]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=61s)

On LeetCode you submit a program and test cases tell you if it passed. A RAG needs test cases too, but pass or fail is not enough.

His analogy: a student fails an exam. People assume the student is not clever. But maybe the student is very clever and the **teacher** gave them wrong notes. Or maybe they studied a maths book for a physics exam. "Failed" does not tell you whose fault it was.

| School | RAG |
|---|---|
| The subject or textbook | Knowledge base |
| The notes the teacher hands over | Retrieved context |
| The student writing the exam | LLM |
| The exam paper's answer key | Ground truth |

### The three points of failure

[[4:02]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=242s)

```text
Knowledge base  -->  Retrieval (Qdrant)  -->  LLM  -->  Answer
      (1)                  (2)                (3)
 The source is wrong   Wrong text fetched   Right text, but the LLM
 or out of date                             misreads or ignores it
```

His example: the true answer is 12 days of leave, and the RAG says 15.

1. The knowledge base itself says 15. The best LLM in the world cannot fix that.
2. You asked about leave, and retrieval returned a line about salary.
3. The context correctly said 12, but the LLM wrote 15.

Without evaluation, people often guess and "buy a better LLM" when the real problem is retrieval. If the notes are rubbish, a cleverer student still fails.

## Step 1: Build a golden dataset

[[8:04]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=484s)

A **golden dataset** is a list of test questions with the correct answers. It is your set of LeetCode test cases. Each row has:

- a **question**
- the **ground truth**: the answer that is really correct, according to your knowledge base

A human, or an LLM checked by a human, writes it after reading the source documents.

**How many questions?** Enough to cover the knowledge base. Five may do for a tiny one. For his YouTube project he used around 30. A big knowledge base needs more, just as a hard LeetCode problem has more test cases than an easy one.

> **Extra (not in the video):** include questions whose answer is **not** in your documents. The correct response is "I don't know", and a RAG that invents an answer there is dangerous. Also include questions worded the way real users ask, with different words from the document.

## Step 2: Check retrieval

[[10:05]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=605s)

Do not compare the final answer yet. Go layer by layer, and start with the context that Qdrant returned.

### Metric 1: Context precision

[[11:05]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=665s)

**Question it answers:** of the chunks I got, how many were useful?

```text
                relevant chunks retrieved
precision  =  -----------------------------
                all chunks retrieved
```

His example. Question: "How many paid leaves do you get?" Qdrant returns:

1. 12 days of paid leave. → relevant
2. Three additional days in some cases. → relevant
3. Your monthly salary is ... → not relevant

Precision = 2 / 3 = **0.67**. Low precision means there is junk in the context.

> **Correction:** He says precision means accuracy. They are different measures. *Accuracy* counts all correct decisions, including the junk that was correctly left out. *Precision* looks only at what was returned. Use the exact word in an interview.

### Metric 2: Context recall

[[13:07]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=787s)

**Question it answers:** of everything useful in the knowledge base, how much did I get?

```text
                relevant chunks retrieved
recall  =  ---------------------------------------
            all relevant chunks that exist
```

His example. Question: "How many total leaves do I get?" The knowledge base has two relevant lines: 12 days of leave, and 3 days of sick leave. Qdrant returns only the first.

- Precision = 1 / 1 = **1.0**. Everything returned was useful.
- Recall = 1 / 2 = **0.5**. Half of what was needed is missing.

The LLM will say 12. The right answer is 12 + 3 = 15. Precision looked perfect, and the answer was still wrong. That is why you need both. To remember it: when you "can't recall" something, it is in your memory but did not come out.

### The two together

[[17:12]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=1032s)

| Situation | Precision | Recall |
|---|---|---|
| 2 relevant lines exist, 1 returned, no junk | 1/1 = 1.0 | 1/2 = 0.5 |
| 1 relevant line exists, returned with 1 junk line | 1/2 = 0.5 | 1/1 = 1.0 |
| 2 relevant lines exist, 10 returned including both | 2/10 = 0.2 | 2/2 = 1.0 |

**If either is low, retrieval is the problem.** Do not touch the LLM yet. If both are high and the answer is still wrong, move on to the LLM.

> **Extra (not in the video): the Ragas version of precision looks at order too.** Ragas is a popular RAG evaluation library. Its *context precision* rewards putting relevant chunks at the top: it takes the precision at each position where a relevant chunk sits, and averages those.
>
> | Retrieved order (R = relevant, x = junk) | Simple precision | Ragas context precision |
> |---|---|---|
> | R R x | 0.67 | (1/1 + 2/2) / 2 = 1.00 |
> | R x R | 0.67 | (1/1 + 2/3) / 2 = 0.83 |
> | x R R | 0.67 | (1/2 + 2/3) / 2 = 0.58 |
>
> So a score from his code and a score from Ragas with the same name are not comparable. ([Ragas docs](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/))

## Step 3: Check the LLM's answer

[[19:12]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=1152s)

Each of these compares the answer with something different. This one picture is most of the lesson:

```text
                    +-- with the CONTEXT       --> faithfulness
 compare the ANSWER +-- with the QUESTION      --> relevancy
                    +-- with the GROUND TRUTH  --> correctness
```

### Metric 3: Faithfulness

**Question it answers:** did the LLM say only what the context says?

The context says 12 days of paid leave. The LLM answers 10 days. It is **not faithful**: the number came from nowhere. This is **hallucination**, when a model states something its source does not support.

In school terms: the teacher taught three laws of Newton, and you wrote four.

The point of a RAG is to answer from *your* documents. If general knowledge were enough, you could ask ChatGPT directly.

### Metric 4: Correctness

[[22:14]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=1334s)

**Question it answers:** does the final answer match the ground truth?

Nobody cares here how the answer was made. This is the final marking of the exam paper.

### Faithful or correct? The difference interviewers ask about

[[24:16]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=1456s)

Suppose the truth is 12 days.

| Context said | LLM said | Faithful? | Correct? | What it tells you |
|---|---|---|---|---|
| 12 | 12 | Yes | Yes | Everything works |
| 12 | 10 | No | No | The LLM is hallucinating |
| **10** | 10 | **Yes** | **No** | The LLM did its job. The context or the knowledge base is wrong |
| **10** | 12 | **No** | **Yes** | The LLM ignored the context and was lucky |

Row 3 is the student who wrote "Newton has four laws" because the teacher taught four. Loyal to the teacher, zero marks.

Row 4 looks good but is a warning. The model used its own memory. Today it was right; on a question about your private policy it has nothing correct to remember. He tells you to stop this behaviour even when the answer is right.

### Metric 5: Answer relevancy

[[26:18]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=1578s)

**Question it answers:** did it answer what was asked?

Question: "When do promotions happen?" The LLM replies with a dictionary definition: "Promotion refers to ...". The sentence may be true, but nobody asked what a promotion is. You asked **when**.

Relevancy does not check facts. "Promotions happen in July" is fully relevant and possibly wrong.

## Step 4: What to fix

[[28:18]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=1698s)

Two settings control retrieval: **top-k**, how many chunks you ask for, and the **score threshold**, the minimum similarity a chunk must have.

| Low metric | Meaning | His fixes |
|---|---|---|
| Precision | Too much junk returned | Reduce top-k, or **raise** the threshold |
| Recall | Needed chunks are missing | Increase top-k, or **lower** the threshold |
| Faithfulness | LLM is not using the context | Strengthen the system prompt: no hallucination, answer only from the context |
| Correctness | Final answer is wrong | Check the context and the knowledge base for errors, then improve precision and recall |
| Relevancy | LLM is not answering the question | Improve the system prompt: understand the question, answer to the point |

Precision and recall pull against each other. Asking for 10 chunks when only 2 lines exist gives you those 2 plus 8 lines of junk (precision 0.2). Asking for 1 chunk when 2 are needed loses one (recall 0.5).

> **Correction:** While summarising at [[30:18]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=1818s) he says to lower the threshold for low precision, and lower it for low recall too. The first is a slip of the tongue. A minute earlier he gives the right advice: for low precision, **add or raise** the threshold so that weak matches are dropped.

> **Extra (not in the video):** if changing top-k and the threshold does not help, look at the chunking (Lesson 15), try a better embedding model, add filters (Lesson 14), or add a *reranker*, a second model that re-sorts the retrieved chunks. For faithfulness, "do not hallucinate" alone is a weak instruction. It works better to say exactly what to do: "Use only the context. If the answer is not there, say you don't know."

## His code, step by step

[[32:18]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=1938s)

The file `rag_evalu.py` is about 1,000 lines, mostly because of spacing. He says openly that Claude wrote it and that he did not type a line. His point: writing code is now the easy part; knowing **what** to build and **whether it works** is the skill. It has three parts.

**1. The same RAG as before:** load `knowledge.json`, embed, store in Qdrant, search with top-k 3, ask `openai/gpt-oss-120b`.

**2. A golden dataset** of five questions, each with `question`, `ground_truth` and `expected_information`.

**3. Five scoring functions.** Each one sends a prompt to an LLM and gets JSON back. Using an LLM to mark another LLM's work is called **LLM-as-a-judge**.

| Function | What the judge sees | Result |
|---|---|---|
| `context_precision` | question + one chunk at a time | true/false for each chunk, then relevant ÷ total |
| `context_recall` | question + context + ground truth | 1.0, 0.7, 0.5 or 0.0 |
| `evaluate_faithfulness` | question + context + answer | 1.0, 0.7, 0.5 or 0.0 |
| `evaluate_relevancy` | question + answer | 1.0, 0.7, 0.5 or 0.0 |
| `evaluate_correctness` | answer + ground truth | 1.0, 0.7, 0.5 or 0.0 |

Any score under 0.7 prints a diagnosis such as "Retrieval is returning irrelevant chunks".

> **Correction:** He says `expected_information` is there to check relevancy. In the code, that field is written in the dataset but **no function ever reads it**. Relevancy is judged from the question and the answer only, which is also how the metric is normally defined. Likewise, recall is not counted line by line as in the explanation; the judge estimates it from the ground truth.

### The result he walks through

[[38:21]](https://www.youtube.com/watch?v=KhHr4Y6v2TE&t=2301s)

Question: "How many vacation days do I get?"

| Retrieved chunk | Score | Relevant? |
|---|---|---|
| 24 days of paid leave ... 12 public holidays | 0.49 | Yes |
| Promotion cycles happen twice a year ... | | No |
| Hybrid work model ... | | No |

- **Precision** 1/3 = 0.33. He suggests reducing top-k, or setting the threshold to 0.4 so that only the 0.49 chunk survives.
- **Recall** 1.0. Only one line in the knowledge base answers this, and it was found.
- **Faithfulness** 1.0. The answer also mentioned 12 public holidays. He first calls that a hallucination, then checks the knowledge base and finds it there. Learn from this: **check the context before you accuse the model.**
- **Relevancy** 1.0 and **correctness** 1.0.

So only precision needs work. His advice: do not expect 100% everywhere. Adjust, measure again, and stop when the system is stable and good enough.

> **Extra (not in the video):** look at that 0.33 again. Only **one** relevant chunk exists and top-k is 3, so the best possible precision is 1/3. The alarm at 0.7 will ring for that question for ever, even with perfect retrieval. Before you chase a low score, work out the highest score that is possible.

## Full example

### Part 1: retrieval metrics, no API key needed

Here a human marks which chunks are relevant, so precision and recall are plain counting: free, instant, and the same every time. The policy texts are from his `knowledge.json`. The last question is mine, because it needs two chunks.

Install: `uv add sentence-transformers groq python-dotenv`. Save as `retrieval_eval.py`:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

# ---------- 1. Knowledge base: id -> text ----------
knowledge = {
    1: "Employees in India receive 24 days of paid leave per year. Employees also receive 12 public holidays every year.",
    2: "Planned leave should be applied through Workday before taking leave.",
    3: "Akamai follows a hybrid work model. Employees work from office three days every week on Tuesday, Wednesday and Thursday.",
    4: "Employees can claim Rs 2000 per month for home internet reimbursement using the ExpenseIt portal before the 5th of every month.",
    5: "Employees receive Rs 3000 every month as a wellness benefit for gym memberships or fitness app subscriptions.",
    6: "Promotion cycles happen twice every year during March and September. Employees usually become eligible after spending at least two years at their current level.",
    7: "Employees receive learning and development benefits for certifications, courses and professional development.",
    8: "All employees must complete mandatory security awareness training every quarter.",
}

# ---------- 2. Golden dataset: question -> ids a human marked as relevant ----------
golden = [
    {"question": "How many vacation days do I get?",                      "relevant": {1}},
    {"question": "What is the work from home policy?",                    "relevant": {3}},
    {"question": "How much internet reimbursement do employees receive?", "relevant": {4}},
    {"question": "When do promotions happen?",                            "relevant": {6}},
    {"question": "What is the gym benefit?",                              "relevant": {5}},
    {"question": "How much leave do I get and how do I apply for it?",    "relevant": {1, 2}},
]

ids = list(knowledge)
doc_vectors = model.encode(list(knowledge.values()), normalize_embeddings=True)

def search(question, top_k=3, threshold=0.0):
    """Return [(id, score), ...], best first."""
    scores = doc_vectors @ model.encode(question, normalize_embeddings=True)
    ranked = sorted(zip(ids, scores.tolist()), key=lambda pair: -pair[1])
    return [(i, s) for i, s in ranked[:top_k] if s >= threshold]

# ---------- 3. The two retrieval metrics ----------
def precision(retrieved, relevant):
    return len(set(retrieved) & relevant) / len(retrieved) if retrieved else 0.0

def recall(retrieved, relevant):
    return len(set(retrieved) & relevant) / len(relevant)

def evaluate(top_k, threshold=0.0):
    p, r = [], []
    for row in golden:
        found = [i for i, _ in search(row["question"], top_k, threshold)]
        p.append(precision(found, row["relevant"]))
        r.append(recall(found, row["relevant"]))
    return sum(p) / len(p), sum(r) / len(r)

# ---------- 4. One question in detail, then try different settings ----------
if __name__ == "__main__":
    question = golden[0]["question"]
    print(question)
    for i, score in search(question):
        mark = "relevant" if i in golden[0]["relevant"] else "-"
        print(f"  {score:.3f}  {mark:<9}{knowledge[i][:60]}...")

    print("\ntop_k  threshold  precision  recall")
    for top_k, threshold in [(1, 0.0), (2, 0.0), (3, 0.0), (5, 0.0), (3, 0.3), (3, 0.4), (3, 0.6)]:
        p, r = evaluate(top_k, threshold)
        print(f"{top_k:>5}  {threshold:>9.1f}  {p:>9.2f}  {r:>6.2f}")
```

Real output:

```text
How many vacation days do I get?
  0.491  relevant Employees in India receive 24 days of paid leave per year. E...
  0.337  -        Promotion cycles happen twice every year during March and Se...
  0.288  -        Akamai follows a hybrid work model. Employees work from offi...

top_k  threshold  precision  recall
    1        0.0       0.83    0.75
    2        0.0       0.58    1.00
    3        0.0       0.39    1.00
    5        0.0       0.23    1.00
    3        0.3       0.64    1.00
    3        0.4       0.83    0.75
    3        0.6       0.17    0.17
```

The first question gives the same 0.49 and the same three chunks as in the video. The table shows something more useful:

- More chunks means precision falls and recall rises. You can see the trade-off.
- A threshold of **0.4** is perfect for the vacation question, as he says. But across all six questions it drops recall to 0.75: the best match for "What is the work from home policy?" scores only 0.39, so that question now gets **nothing**, and the last question loses one of its two chunks.
- A threshold of **0.3** raises precision from 0.39 to 0.64 and loses no recall. That is the better choice here.

**Never tune on one question. Tune on the whole golden dataset.**

### Part 2: judging the answers with an LLM

Based on his code, with the three answer metrics in one helper. It needs `GROQ_API_KEY` in your `.env`. Save as `judge_eval.py` next to the first file:

```python
import json
import os

from dotenv import load_dotenv
from groq import Groq

from retrieval_eval import knowledge, search

load_dotenv()                                        # reads GROQ_API_KEY from .env
client = Groq(api_key=os.getenv("GROQ_API_KEY"))
MODEL = "openai/gpt-oss-120b"

golden = [
    {"question": "How many vacation days do I get?",
     "ground_truth": "Employees in India receive 24 days of paid leave per year."},
    {"question": "When do promotions happen?",
     "ground_truth": "Promotions happen twice every year, in March and September."},
]

# ---------- The RAG step being tested ----------
def ask_llm(question, context):
    prompt = f"""Answer the question using only the context.
If the answer is not in the context, say "I don't know based on the provided information."

Context:
{context}

Question: {question}"""
    response = client.chat.completions.create(
        model=MODEL, messages=[{"role": "user", "content": prompt}])
    return response.choices[0].message.content

# ---------- The judge: one helper, three different questions ----------
SCALE = "1.0 = fully, 0.7 = mostly, 0.5 = partly, 0.0 = not at all or contradicted"

def judge(task, **material):
    sections = "\n\n".join(f"<{name}>\n{text}\n</{name}>" for name, text in material.items())
    prompt = f"""You are evaluating a RAG system.
{task}

{sections}

Scale: {SCALE}
Return ONLY JSON: {{"reason": "one short sentence", "score": 0.0}}"""
    response = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": prompt}],
        response_format={"type": "json_object"},     # the reply must be valid JSON
        temperature=0,                               # less variation between runs
    )
    return json.loads(response.choices[0].message.content)

def evaluate_answer(question, context, answer, ground_truth):
    return {
        # answer vs context
        "faithfulness": judge("Are the claims in the answer supported by the context?",
                              context=context, answer=answer),
        # answer vs question
        "relevancy": judge("Does the answer directly address the question, without extra material?",
                           question=question, answer=answer),
        # answer vs ground truth
        "correctness": judge("Is the answer factually the same as the ground truth?",
                             answer=answer, ground_truth=ground_truth),
    }

if __name__ == "__main__":
    for row in golden:
        found = search(row["question"], top_k=3, threshold=0.3)
        context = "\n".join(knowledge[i] for i, _ in found)
        answer = ask_llm(row["question"], context)
        print(f"\nQ: {row['question']}\nA: {answer}")
        for name, result in evaluate_answer(row["question"], context, answer, row["ground_truth"]).items():
            print(f"  {name:<13}{float(result['score']):.1f}  {result['reason']}")
```

Sample output (an illustration; I checked the program flow with a fake model but did not call Groq, so your wording and scores will differ):

```text
Q: How many vacation days do I get?
A: You get 24 days of paid leave per year.
  faithfulness 1.0  The context states 24 days of paid leave.
  relevancy    1.0  It directly states the number of leave days.
  correctness  1.0  24 days matches the ground truth.
```

**Watch the number of calls.** His full script makes 8 LLM calls per question (1 answer, 3 for precision, and 1 each for the other four metrics), so 40 calls for five questions. Groq limits requests per minute and per day, so check your own numbers on the [Groq limits page](https://console.groq.com/settings/limits) before running a big dataset.

## Extra (not in the video): how Ragas defines these metrics

His judge gives one overall score. Ragas breaks the text into small claims and counts them, which is easier to check.

| Metric | Ragas definition |
|---|---|
| Faithfulness | claims in the answer supported by the context ÷ all claims in the answer |
| Context recall | claims in the ground truth supported by the context ÷ all claims in the ground truth |
| Answer relevancy | an LLM guesses the question from the answer (3 times by default); score = average similarity between those guesses and the real question |
| Context precision | precision averaged over the positions of the relevant chunks |
| Answer correctness | weighted mix of factual overlap and similarity in meaning with the ground truth |

Worked example from the Ragas docs. The context says Einstein was born on 14 March 1879 in Germany. The answer says "Germany, on 20 March 1879". That is two claims: Germany is supported, the date is not. Faithfulness = 1/2 = **0.5**.

### Can you trust the judge?

The judge is also an LLM, so it makes mistakes.

- His code uses the **same model** to answer and to judge. Research found that LLM judges tend to prefer their own writing. Use a different model as judge if you can. ([Panickssery et al., 2024](https://arxiv.org/abs/2404.13076))
- Mark 10 to 20 answers yourself and compare. If you and the judge disagree often, fix the judge's prompt.
- Ask for a **reason** with each score, as his code does, so that you can check it.
- `temperature=0` reduces variation between runs but does not guarantee identical scores.

## Common mistakes

- Checking only the final answer, then changing the LLM when retrieval is the problem.
- Mixing up faithfulness (against the context) and correctness (against the truth).
- Reporting precision without recall, or the other way round.
- Writing test questions in exactly the same words as the document. Retrieval looks great until real users arrive.
- Tuning until one question looks good, without re-running the others.
- Changing several settings at once, so you do not know which one helped.

## Interview questions

**From the video**

**1. How do you evaluate a RAG system?**
Start with a golden dataset of questions and ground-truth answers. Run each through the real RAG. Check retrieval with context precision and recall, then the answer with faithfulness, relevancy and correctness. Finish by saying what you would change for each low score; he stresses including the action.

**2. What is the difference between precision and recall?**
Precision is the share of returned chunks that are relevant. Recall is the share of all relevant chunks that were returned. Low precision means noise; low recall means missing information.

**3. What is the difference between faithfulness and correctness?**
Faithfulness compares the answer with the retrieved context; correctness compares it with the truth. An answer can be faithful and incorrect when the context is wrong, or correct and unfaithful when the model used its own memory.

**4. Precision and recall are both high, but the answer is wrong. What now?**
Retrieval found the right text, so check the LLM: faithfulness first, then relevancy. If the answer is faithful and still wrong, the knowledge base itself has an error.

**5. The answer is faithful but incorrect. Where is the problem?**
In the context: either retrieval fetched the wrong text or the source document is wrong or outdated. The LLM is working properly.

**Mine**

**6. What is LLM-as-a-judge, and what are its risks?**
It means using an LLM with a scoring guide to mark outputs, because human marking is slow. Risks are wrong scores, scores that change between runs, and a preference for its own style. Use clear scales, a different judge model, and a human-checked sample.

**7. Which of these metrics can you use without ground truth?**
Faithfulness needs only the context and the answer, and relevancy only the question and the answer. So both can run on real user traffic. Correctness and recall need a known right answer.

**8. Precision is 0.33 with top-k 3. Is that bad?**
Not always. If only one relevant chunk exists, 1/3 is the maximum. Compare it with the best possible score before changing anything.

## Quick revision

| Metric | Compares | Low score means | First fix |
|---|---|---|---|
| Context precision | chunks ↔ question | Junk in the context | Lower top-k, raise threshold |
| Context recall | chunks ↔ everything needed | Something is missing | Raise top-k, lower threshold |
| Faithfulness | answer ↔ context | Hallucination | Stricter system prompt |
| Relevancy | answer ↔ question | Off-topic answer | Clearer system prompt |
| Correctness | answer ↔ ground truth | Wrong result | Check the context and the source |

- Three points of failure: knowledge, retrieval, LLM.
- Golden dataset = LeetCode test cases for your RAG.
- Go layer by layer: retrieval first, then the LLM.
- 100% everywhere is not the goal; a stable, acceptable level is.

## Practice

1. Ten chunks are returned, 4 are relevant, and the knowledge base has 5 relevant chunks. Calculate precision and recall. (Answer: 0.4 and 0.8.)
2. The context says "notice period 90 days", the truth is 60, and the LLM says 90. Is it faithful? Correct? What do you fix?
3. Run Part 1, then try thresholds 0.25, 0.35 and 0.45. Which one would you choose, and why?
4. Write a golden dataset of 10 questions for your own RAG, including two that it should answer with "I don't know".

## Sources and further reading

- Ragas docs: [Context precision](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/), [Context recall](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/), [Faithfulness](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/), [Answer relevancy](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/answer_relevance/), [Answer correctness](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/answer_correctness/)
- [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076)
- [Groq: Structured outputs and JSON mode](https://console.groq.com/docs/structured-outputs)
- [Groq: Rate limits](https://console.groq.com/docs/rate-limits)

---

← [Previous: Lesson 15](15-chunking-strategies.md) | [Next: Lesson 17](17-why-llms-fail-at-maths.md) →
