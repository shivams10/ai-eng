# Lesson 12: Build your first RAG system

> **Video:** [Ep 14 | Build Your First RAG SYSTEM! | Free AI Engineer Course | 8 Weeks](https://www.youtube.com/watch?v=cCAu3dFtoQ8) · 19:59 · **Code:** [week3/day13](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week3/day13)

## In one minute

This lesson joins the last two. Lesson 10 had a working RAG with weak keyword retrieval, and lesson 11 gave you embeddings. Now retrieval works like this: turn every line of the knowledge base into a vector, turn the question into a vector, score the question against every line with cosine similarity, and pass the best line to the LLM as context. The question "How much vacation do I get?" now finds "24 days of paid leave", even though the word "vacation" appears nowhere. At the end he measures the memory used, to show why this simple version cannot grow to millions of lines, which leads to vector databases.

## What you will learn

- How the full RAG pipeline fits together in one short file
- Which model does what (there are two different models)
- How to write a `retrieve` function that scores and sorts
- Why search always returns something, and how a threshold helps
- Why a Python list stops working at large scale: memory and search time

## What changes from lesson 10

[[0:00]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=0s) Only the R. The A and the G stay the same.

| | Lesson 10 | Lesson 12 |
|---|---|---|
| Knowledge base | Dictionary with keywords | List of plain sentences |
| Retrieval | `if "age" in question` | Cosine similarity between vectors |
| Augmentation | f-string in the system prompt | Same |
| Generation | Groq LLM | Same |

```mermaid
flowchart TD
  D["documents (text lines)"] -->|"embedding model"| DV["document vectors"]
  Q["question"] -->|"same embedding model"| QV["question vector"]
  DV --> S["cosine similarity with every line, then sort"]
  QV --> S
  S -->|"best line, as text"| P["system prompt with context"]
  Q --> P
  P -->|"LLM on Groq"| A["answer"]
```

## Setup: two models, two jobs

[[1:17]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=77s) Create a `day13` folder and a virtual environment, then install:

```bash
uv add groq python-dotenv sentence-transformers numpy
```

[[2:31]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=151s) He warns about one thing early: **do not call both models `model`**. You now have two, and mixing them up is an easy bug (he hits this exact mistake later in the video).

| Variable | Model | Job | Input → output |
|---|---|---|---|
| `model` | `all-MiniLM-L6-v2` | Embedding | text → 384 numbers |
| `groqmodel` | an LLM on Groq | Generation | text → text |

## Step 1: the knowledge base

[[3:21]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=201s) A small office policy, as a list of strings:

- Employees receive 24 days of paid leave per year.
- Employees work from the office on Tuesday, Wednesday and Thursday. Monday and Friday are optional work-from-home days.
- Employees receive Rs 3000 per month for gym reimbursement.
- Employees can claim Rs 2000 per month for home internet.
- Employees have a 90 day notice period.

There are no keywords to maintain any more. To add knowledge, you add a sentence.

## Step 2: embed the documents

[[3:52]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=232s) `document_embeddings = model.encode(documents)` takes the whole list and returns one vector per item. The order is kept: vector 0 belongs to document 0, vector 1 to document 1, and so on. The code depends on this order, because a vector cannot be turned back into its sentence. The position is the only link between them.

> **Correction:** He says there are six lines. The list in his code has **five** items. The office-days text is written on two lines, but there is no comma between the two strings, and Python joins such strings into one. The memory number he prints later confirms it (see below). A forgotten comma is a common silent bug in lists of strings, so check `len(documents)`.

## Step 3: embed the question

[[4:40]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=280s) His question is "How much **vacation** do I get?". You read the policy and know the answer is 24 days, because paid leave is vacation. The keyword version from lesson 10 would fail, since "vacation" is not in the text.

[[5:38]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=338s) `qembedding = model.encode(query)` uses the **same** embedding model. Now both sides are vectors and can be compared.

## Step 4: retrieve

[[6:35]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=395s) The function does four things:

1. Loop over the document vectors.
2. Score each one against the question with `cosine_similarity`.
3. Save the score **together with the text** as a pair, like `(0.43, "Employees receive 24 days...")`.
4. Sort with `reverse=True` (highest first) and return the first pair.

Why save the text along with the score? Because the LLM needs the text. A score of 0.43 alone does not tell you which line won.

Here are the real scores for his question:

| Score | Document |
|---|---|
| **0.433** | Employees receive 24 days of paid leave per year. |
| 0.268 | Employees receive Rs 3000 per month for gym reimbursement. |
| 0.252 | Employees have a 90 day notice period. |
| 0.178 | Employees can claim Rs 2000 per month for home internet. |
| 0.176 | Employees work from the office on Tuesday, Wednesday and Thursday... |

[[12:07]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=727s) His screen shows the same 0.43. The number looks low, but it is clearly above the second place, and the order is what matters.

### The bugs he hits, and what they teach

[[10:44]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=644s)

- **`for i, document in document_embeddings`** fails. Each item is an array of 384 numbers and Python tries to unpack it into 2 names. Use `enumerate(document_embeddings)`, which gives you the position and the item.
- **Saving the vector instead of the text.** The first version printed numbers instead of a sentence. `documents[i]` is the text and `document_embeddings[i]` is its vector.

> **Extra (not in the video):** Using `zip(document_embeddings, documents)` avoids both bugs, because it gives you each vector with its own text and there is no index to get wrong.

## Step 5: ask the LLM

[[12:53]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=773s) `ask_llm` is copied from lesson 10 with one change: the context is now passed in as a parameter instead of being looked up inside. So the flow is:

```text
query  --> qembedding --> retrieve --> score, context
query + context --> ask_llm --> "You receive 24 days of paid leave."
```

Pass the **text** of the query to the LLM, not its vector. The vector was only for searching.

[[13:57]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=837s) His summary: this *is* RAG. Retrieval takes the best data from the knowledge base, here with embeddings. The LLM reads it and answers. Adding a vector database later does not change the idea.

## When nothing matches: use a threshold

[[19:34]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=1174s) Ask something useless and `retrieve` still returns a line, because *some* line always has the highest score. His suggestion is a **threshold**: a minimum score. Below it, treat the answer as "not in our knowledge base" and pass `None`.

> **Correction:** He suggests rejecting when the score is **negative**. That is too low to be useful. With this model, unrelated text usually scores slightly *above* zero. I ran "Who won the cricket world cup?" and the best line, about home internet, scored **+0.127**. A "negative only" rule would send it to the LLM. Use a positive number found by testing.

How to find that number: write some questions that *have* an answer and some that do *not*, and look at the best score of each.

| Question | In the knowledge base? | Best score | Best line |
|---|---|---|---|
| How much vacation do I get? | Yes | 0.433 | leave (right) |
| Will the company pay for my wifi? | Yes | 0.403 | home internet (right) |
| How long before leaving must I tell my manager? | Yes | 0.341 | leave (**wrong**, notice period is second with 0.307) |
| Do I get maternity leave? | No | 0.373 | leave |
| Can I bring my dog to the office? | No | 0.287 | office days |
| Who won the cricket world cup? | No | 0.127 | home internet |
| What is the capital of France? | No | 0.044 | leave |

This small table teaches three things:

1. A threshold of **0.3** removes the dog, cricket and France questions.
2. It does **not** remove maternity leave. That question is close to the topic but the answer is missing. No threshold can separate it, because it scores higher than a real question. So you need a second guard: tell the LLM to say "I don't know" if the context does not contain the answer.
3. The manager question needs the **second** line. So return the best 2 or 3 lines and not just one. This is called **top-k** retrieval, where k is how many you take. Lesson 13 uses k = 3.

## Why this does not scale

### Problem 1: memory

[[15:11]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=911s) He prints the size of `document_embeddings` with `sys.getsizeof` and gets **7808 bytes**, about 7.8 KB.

Where does this come from?

- Each number is a `float32`, which takes 4 bytes.
- One vector: 384 × 4 = 1,536 bytes.
- Five vectors: 5 × 1,536 = 7,680 bytes.
- Plus 128 bytes that Python and NumPy use for the array object: **7,808**.

[[16:41]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=1001s) Then he imagines the knowledge base growing and asks whether it still fits in a laptop with 8 GB of RAM (RAM is the computer's working memory).

> **Correction:** There is a slip in his calculation. 7 KB × 100,000 is 7 × 10⁸ bytes, which is **700 MB**, not 70 MB. So every size after that in the video is ten times too small. The corrected table uses 1,536 bytes per line:
>
> | Lines | In the video | Correct size |
> |---|---|---|
> | 6 lakh (600,000) | 70 MB | 0.92 GB |
> | 60 lakh (6 million) | 700 MB | 9.2 GB |
> | 6 crore (60 million) | 7 GB | 92 GB |
>
> This makes his point stronger. An 8 GB laptop is already full at 6 million lines, not at 60 million.

> **Extra (not in the video):** Use `document_embeddings.nbytes` to measure arrays. `sys.getsizeof` is not reliable for NumPy: if the array is a *view* (it borrows memory from another array), you see only about 128 bytes. That is what I got when I ran the same code.

### Problem 2: search time

[[18:32]](https://www.youtube.com/watch?v=cCAu3dFtoQ8&t=1112s) To find the best line, the code scores **every** line. This is **linear search**: twice the lines, twice the time. For 6 million lines you calculate 6 million scores for each question.

> **Correction:** He multiplies 6 million by the 10 seconds his program took and says each query would run for hours. Those 10 seconds were almost all *start-up*: loading the library and the model. Scoring one pair takes a few millionths of a second. I measured 1 million random vectors of size 384 on a laptop: about **2 seconds** with a Python loop like his, and about **0.05 seconds** as one NumPy operation (`document_vectors @ query_vector`). The growth is still linear, and it is still a problem with many users at once and large data. It is just not hours.

A **vector database** handles both problems. It is a database made for vectors: it stores them outside your program and uses an index (a structure that lets you find near neighbours without checking everything). Qdrant, in the next lesson, is one of them.

## Full example

His program, cleaned up, with top-k and a threshold added. Put `GROQ_API_KEY=...` in `.env`. To try only the retrieval part, leave the key out. The program then skips the LLM.

```python
import os

import numpy as np
from dotenv import load_dotenv
from groq import Groq
from sentence_transformers import SentenceTransformer

load_dotenv()

LLM_MODEL = "openai/gpt-oss-120b"
MIN_SCORE = 0.3     # chosen by testing, see the table above
TOP_K = 2

documents = [
    "Employees receive 24 days of paid leave per year.",
    "Employees work from the office on Tuesday, Wednesday and Thursday. "
    "Monday and Friday are optional work-from-home days.",
    "Employees receive Rs 3000 per month for gym reimbursement.",
    "Employees can claim Rs 2000 per month for home internet.",
    "Employees have a 90 day notice period.",
]

# ---------- Ingestion: done once ----------
embedder = SentenceTransformer("all-MiniLM-L6-v2")
document_vectors = embedder.encode(documents)
print(f"{len(documents)} documents, {document_vectors.nbytes} bytes of vectors")


def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))


# ---------- R: retrieval ----------
def retrieve(question, top_k=TOP_K, min_score=MIN_SCORE):
    question_vector = embedder.encode(question)
    scored = [
        (float(cosine_similarity(question_vector, vector)), text)
        for vector, text in zip(document_vectors, documents)
    ]
    scored.sort(reverse=True)
    return [(score, text) for score, text in scored[:top_k] if score >= min_score]


# ---------- A + G: put the context in the prompt and generate ----------
def ask_llm(client, question, context):
    system_prompt = (
        "Answer in one line, using only the context below. "
        "If the context does not contain the answer, say: I don't know.\n\n"
        f"Context:\n{context}"
    )
    response = client.chat.completions.create(
        model=LLM_MODEL,
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content


def main():
    api_key = os.getenv("GROQ_API_KEY")
    client = Groq(api_key=api_key) if api_key else None

    for question in [
        "How much vacation do I get?",
        "How long before leaving must I tell my manager?",
        "Do I get maternity leave?",
        "Who won the cricket world cup?",
    ]:
        print("\nQ:", question)
        results = retrieve(question)
        if not results:
            print("A: This is not in my knowledge base.")
            continue
        for score, text in results:
            print(f"   {score:.3f}  {text}")
        if client:
            context = "\n".join(text for _, text in results)
            print("A:", ask_llm(client, question, context))


if __name__ == "__main__":
    main()
```

Real output without a Groq key (retrieval only):

```text
5 documents, 7680 bytes of vectors

Q: How much vacation do I get?
   0.433  Employees receive 24 days of paid leave per year.

Q: How long before leaving must I tell my manager?
   0.341  Employees receive 24 days of paid leave per year.
   0.307  Employees have a 90 day notice period.

Q: Do I get maternity leave?
   0.373  Employees receive 24 days of paid leave per year.

Q: Who won the cricket world cup?
A: This is not in my knowledge base.
```

With a key, each question also gets an `A:` line. Sample answers (not run; wording will vary):

```text
A: You receive 24 days of paid leave per year.
A: You have a 90 day notice period.
A: I don't know.
```

Look at the second question. The top line was the wrong one, and the right line came second. With top-1 the LLM would never have seen it.

> **Model note:** He uses `llama-3.3-70b-versatile`. [Groq's deprecations page](https://console.groq.com/docs/deprecations) gives it a shutdown date of 16 August 2026 and suggests `openai/gpt-oss-120b`, which is used here.

## Common mistakes

- **Mixing up the two models.** Give them clear names, like `embedder` and `LLM_MODEL`.
- **A missing comma in the documents list.** Two sentences silently become one. Print `len(documents)`.
- **Embedding the documents again for every question.** Do it once. Only the question is new.
- **Sorting without `reverse=True`.** You then return the *worst* match.
- **Returning only the best line.** The right answer is often second.
- **No threshold and no "say I don't know" rule.** Each covers cases that the other misses, so use both.
- **Judging RAG only by the final answer.** Print the retrieved lines and scores while you build. Most problems are visible there.

## Interview questions

He does not list interview questions in this video. These follow from what it teaches.

**1. Walk me through a basic RAG pipeline.**
First embed all documents and keep the vectors with their text. For each question, embed it with the same model, score it against the document vectors, and take the top few. Put their text in the prompt and ask the LLM to answer only from it. The first part runs once, and the second part runs for every question.

**2. Why are there two models in a RAG system?**
The embedding model turns text into vectors so that we can search by meaning. The LLM reads text and writes the answer. They are independent: you can change the LLM without touching the vectors, but if you change the embedding model you must embed every document again.

**3. What happens if the user asks something outside the knowledge base?**
Similarity search still returns the closest lines, even if they are useless. I use a minimum score, tuned on real questions, to reject clearly unrelated ones. I also instruct the LLM to say "I don't know" when the context lacks the answer, because near-topic questions can pass the threshold.

**4. How much memory do 1 million embeddings of 384 dimensions need?**
1,000,000 × 384 × 4 bytes = about 1.54 GB for `float32` vectors. The text and the search index need more on top of that. Larger vectors grow it in proportion: 1,536 dimensions would need four times as much.

**5. Why not just keep everything in a Python list?**
For a few thousand lines you can. Beyond that, memory grows, search time grows in a straight line with the data, and everything is lost when the program stops. A vector database stores the vectors outside your program and uses an index, so it does not check every vector.

**6. What is top-k and how do you choose k?**
It is the number of best matches you send to the LLM. A small k may miss the right text, while a large k adds unrelated text and costs more tokens. Start with 3 to 5 and adjust it by checking whether the right line appears in the results for a set of test questions.

## Quick revision

| Step | Code | Runs |
|---|---|---|
| 1. Documents | `documents = [...]` | once |
| 2. Embed documents | `embedder.encode(documents)` | once |
| 3. Embed question | `embedder.encode(question)` | every question |
| 4. Score and sort | `cosine_similarity`, `sort(reverse=True)` | every question |
| 5. Filter | top-k and minimum score | every question |
| 6. Generate | prompt with context → LLM | every question |

- RAG = retrieval + context + LLM. A vector database is an improvement, not a requirement.
- Memory for vectors = number of lines × dimension × 4 bytes.
- Linear search checks every line, so time grows with the data.
- Search always returns something. A threshold and an "I don't know" rule are your two guards.

## Practice

1. Run the example and add three policies of your own. Ask for each without using its words.
2. Write five questions that are in the knowledge base and five that are not. Find the threshold that separates them best. Which ones cannot be separated?
3. Replace the loop in `retrieve` with one NumPy line, `scores = document_vectors @ question_vector`. This works here because MiniLM vectors have length 1. Check that with `np.linalg.norm(document_vectors, axis=1)`.
4. Save the vectors with `np.save("vectors.npy", document_vectors)` and load them on the next run instead of encoding again. What could go wrong if someone edits `documents` afterwards?

## Sources and further reading

- [all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [Sentence Transformers: usage](https://sbert.net/docs/sentence_transformer/usage/usage.html)
- [Groq: models](https://console.groq.com/docs/models) and [deprecations](https://console.groq.com/docs/deprecations)
- [Qdrant: capacity planning](https://qdrant.tech/documentation/guides/capacity-planning/) (the same memory formula, plus the index)

---

← [Previous: Embeddings](11-embeddings.md) | [Next: Qdrant vector database →](13-qdrant-vector-database.md)
