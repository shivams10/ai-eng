# Lesson 10: What is RAG (Retrieval-Augmented Generation)

> **Video:** [12. What is RAG | Free AI Engineer Course | 8 Weeks](https://www.youtube.com/watch?v=dU5Nz-sMTdk) · 28:58 · **Code:** [week3/day11rag](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week3/day11rag)

## In one minute

An LLM (Large Language Model, the kind of AI behind ChatGPT) only knows what was in its training data, which is mostly public text. Ask it about your company's internal code or a private person, and it either says it does not know or makes something up. **RAG** fixes this in three steps: **retrieve** the few pieces of your own data that match the question, **add** them to the prompt, and let the LLM **generate** the answer from them. In this lesson you build the smallest possible RAG with a Python dictionary and an `if "age" in question` check. Then you break it on purpose, to see why embeddings and vector databases (lessons 11 to 13) are needed.

## What you will learn

- Why a good LLM still fails on private or internal questions
- What each letter of R-A-G means
- Why "put it in the system prompt" and "upload all the PDFs" stop working at company size
- How to build a keyword-based RAG in about 40 lines
- Exactly where keyword retrieval breaks, and what replaces it
- When RAG is the wrong tool

## The problem: three questions to ChatGPT

[[0:00]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=0s) The video opens with three questions about the same person:

| Question | Is the answer public? | What happens |
|---|---|---|
| How many YouTube subscribers does the channel have? | Yes | Good answer |
| How many Instagram followers? | Yes | Good answer |
| Which brand of underwear does he wear? | No, he never published it | A guess |

Same model, same person, different result. The only thing that changed is whether the information was ever **public**.

Giving a confident answer that is not true is called **hallucination**. It happens because an LLM is trained to continue text in a likely way. It does not look facts up in a table, so "a likely sounding brand" comes out as easily as a true one.

> **Correction:** He says LLMs *never* say they don't know. That is too strong. Later in this same video [[19:00]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=1140s) the model is asked "How old is Pratyush Narayan?" and replies that it has no information about him. The accurate version: an LLM *sometimes* admits it does not know and *sometimes* guesses, and you cannot rely on which one you will get.

> **Extra (not in the video):** A live number such as today's subscriber count is not really "known" by the model either, because training data is a snapshot from the past. When ChatGPT gives a current number, it is normally because it [searched the web](https://openai.com/index/introducing-chatgpt-search/) and read the result. That is the same idea as RAG: fetch first, then answer.

## Why companies needed this

[[1:26]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=86s) His story goes like this. ChatGPT came out in 2022 and could write a binary search or explain a bug, so companies wanted to use it at work. Then people asked it, "Why is *our* service failing?" and got confident nonsense.

His examples are Akamai and Amazon. You can see Amazon's website, but you cannot see how it is built inside. Only Amazon's own documents and employees know that. No public model was trained on it, so no public model can answer.

> **Correction:** The video tells RAG as something invented after ChatGPT was launched. It is a good way to *understand* the need, but not the real order of events. The name comes from a 2020 research paper, [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) by Patrick Lewis and others, more than two years before ChatGPT. That paper already searched Wikipedia with vectors, not with keywords. So when he calls the keyword version the "first iteration of RAG", read it as "the first version *we* build in this course".

## What R, A and G mean

[[3:18]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=198s)

| Letter | Word | In simple words | In today's code |
|---|---|---|---|
| R | Retrieval | Find the useful piece of information | `retrieve_info(question)` |
| A | Augmented | Add it to what the LLM already has ("augment" means "make bigger by adding") | the f-string that puts `context` into the system prompt |
| G | Generation | The LLM writes the answer | `client.chat.completions.create(...)` |

His resume example [[4:26]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=266s) makes it concrete. Ask ChatGPT "Will I get a job?" and it cannot say, because it knows nothing about you. Give it your resume first and it can give a sensible opinion. You did not change the model at all. You gave it something to read.

His one-line definition: **tell it something, let it read, and it answers from that.**

An easy way to remember it is an exam:

- Plain LLM = closed-book exam. It answers from memory and sometimes bluffs.
- RAG = open-book exam, where a helper has already opened the book at the right page.

## Attempt 1: put the knowledge in the system prompt

[[5:03]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=303s) The system prompt (lesson 3) is the instruction you send before the user's question. Two lines such as "The user graduated from college X with CGPA Y" work fine there.

But how would you explain how Google works internally in ten lines? You can't. So this works for small facts and fails for large knowledge.

> **Extra (not in the video):** There is no rule that a system prompt must be short. The real limit is the **context window**: the maximum number of tokens (pieces of text, lesson 4) a model can read in one request. For `openai/gpt-oss-120b` on Groq it is [131,072 tokens](https://console.groq.com/docs/models). You *can* paste 50 pages into a system prompt. You just pay for all 50 pages on every single question.

## Attempt 2: upload PDFs

[[6:03]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=363s) Next idea: write everything in a PDF and let the LLM read it. This is what the resume project in this course did, and it still works well for one resume or one hospital bill.

It breaks when the data grows. A 20-year-old company has architecture documents, design documents, test documents and user manuals, adding up to a huge number of files. If the LLM reads all of them for every question, you burn tokens every time. He jokes that the AI bill would be bigger than the company's profit.

His test for you [[9:35]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=575s): make an Excel file with 500 rows and 200 columns and give it to ChatGPT. That is 500 × 200 = 100,000 cells, and he expects a "too long" type of error.

**Worked numbers (mine, to show the size of the problem).** Assume:

- 100 PDFs × 200 pages × 500 tokens per page = 10,000,000 tokens
- input price of $0.33 per million tokens ([Groq's listed price](https://console.groq.com/docs/models) for `openai/gpt-oss-120b`, checked January 2027)
- RAG sends only about 1,500 tokens: a few paragraphs plus the question

| | Send everything | Send only what matches (RAG) |
|---|---|---|
| Input tokens per question | 10,000,000 | 1,500 |
| Fits in a 131,072-token window? | No, about 76 times too big | Yes |
| Input cost per question | $3.30 | $0.0005 |
| Input cost for 10,000 questions a day | $33,000 | $4.95 |

So cost is only half the problem. The full set does not even fit.

## Attempt 3: retrieve first, then ask

[[10:06]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=606s) The trick is to stop making the LLM do the searching. Ordinary software does that first.

His example is a knowledge base with three chapters (cricket, football, kho-kho) and the question "How to play cricket?":

```text
"How to play cricket?"
        |
        v
  Retrieval software ----- looks in -----> Knowledge base
        |                                  [ cricket   ]  <-- matches
        |                                  [ football  ]
        |                                  [ kho-kho   ]
        v
  Cricket chapter only   (this is the "context")
        |
        v
  LLM reads context + question
        |
        v
      Answer
```

New words here:

- **Knowledge base:** the collection of information you want answers from. It can be a PDF, a JSON file, a database, or just a Python dictionary.
- **Relevant:** useful for *this* question.
- **Context:** the relevant text that you hand to the LLM together with the question.

Notice what the LLM never sees: the football and kho-kho chapters. That saves money and also removes distractions.

[[13:38]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=818s) In today's systems the LLM step stays the same. What changed is *how the knowledge is stored* and *how the matching is done*. That is where vector databases such as Qdrant come in.

> **Correction:** He says keyword retrieval "doesn't happen anymore". Keyword matching *alone* with `if` statements is indeed not used, but good keyword search is still common. Many systems run keyword search and meaning-based search together, which is called **hybrid search**. [Qdrant's documentation](https://qdrant.tech/documentation/concepts/hybrid-queries/) describes the reason: dense vectors give semantic understanding, and BM25 (a classic keyword-ranking method) gives precise word matching. Keywords are strong exactly where meaning is weak: error codes, product IDs, people's names.

## Building it in code

[[15:11]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=911s) First he writes a plain `ask_llm(question)` with no RAG and tries two questions. "Do you know Padho with Pratyush?" gets a correct answer, since the channel is public. "How old is Pratyush Narayan?" does not.

### Step 1: the knowledge base

[[19:27]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=1167s) A dictionary, where the key is a keyword and the value is a full sentence:

```python
knowledge_base = {
    "age": "The age of Pratyush is 25 years.",
    "net worth": "The net worth of Pratyush is Rs 2000.",
}
```

Why store the full sentence and not just `25`? Because this text goes straight to the LLM. "25" alone says nothing. "The age of Pratyush is 25 years" can be understood on its own. The same rule matters later, when you cut big documents into pieces (lesson 15).

### Step 2: retrieval

[[20:18]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=1218s) The function lowercases the question, then checks whether a keyword is inside it. If nothing matches, it returns `None`.

### Step 3: augmentation

[[22:19]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=1339s) The result goes into the system prompt with an f-string:

```text
Answer in one line only. Answer only based on this context. Do not hallucinate.
Context: The age of Pratyush is 25 years.
```

"Answer **only** based on this context" is the most important sentence. Without it, the LLM may mix in its own memory. With it, the context becomes the only source it should use, even for things it could have answered from public knowledge.

> **Extra (not in the video):** "Do not hallucinate" is a request, not a switch. The model can still get it wrong. A clearer instruction is to give it a way out: *"If the answer is not in the context, say: I don't know."* His day 14 code (lesson 13) does exactly this.

### Step 4: generation

[[23:20]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=1400s) "What is Pratyush's age?" now gives "Pratyush is 25 years old", and the net worth question gives Rs 2000. The model did not learn anything. It read one line.

## Where it breaks

[[24:21]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=1461s) Now the useful part. He asks the same things in different words:

| Question | Retrieved? | Why |
|---|---|---|
| What is Pratyush's age? | Yes | contains `age` |
| **How old is** Pratyush? | No | same meaning, but no word `age` |
| What is Pratyush's net worth? | Yes | contains `net worth` |
| **How rich is** Pratyush? | No | same meaning, different words |
| What is Pratyush's **agge**? | No | one spelling mistake |
| What is age? | Yes, wrongly | not about Pratyush at all, but `age` is there |
| What is Sumit's age? | Yes, wrongly | retrieval returned Pratyush's line; the LLM noticed the name did not match |

There are two different kinds of failure here, and interviewers like it when you separate them:

1. **Missed retrieval:** the right line exists but is not found ("how old").
2. **Wrong retrieval:** a line is found but it does not answer the question ("what is age?"). In the Sumit case the LLM saved us. You cannot count on that.

[[26:23]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=1583s) Could you add synonyms? `if "age" in q or "old" in q or "born" in q ...`. Then spelling mistakes of each synonym. Then Hinglish. You would write `if-else` for the rest of your life and still miss cases.

> **Extra (not in the video):** There is one more bug in `if "age" in question`. It checks letters, not words. "Which langu**age** does Pratyush teach in?" contains `age`, so it returns his age. So do "man**age**r", "p**age**" and "percent**age**". You will see this in the output below.

[[27:24]](https://www.youtube.com/watch?v=dU5Nz-sMTdk&t=1644s) His conclusion: **the concept is complete, the retrieval is weak.** Embeddings, chunking and vector databases are improvements to one box, retrieval. They do not change what RAG is.

## Full example

Retrieval is separate here so you can run it with no API key.

**`retrieval.py`**

```python
# Keyword retrieval: the simplest "R" in RAG. No API key needed.

knowledge_base = {
    "age": "The age of Pratyush is 25 years.",
    "net worth": "The net worth of Pratyush is Rs 2000.",
}


def retrieve_info(question):
    """Return the first fact whose keyword appears in the question, else None."""
    question = question.lower()
    for keyword, fact in knowledge_base.items():
        if keyword in question:
            return fact
    return None


if __name__ == "__main__":
    questions = [
        "What is Pratyush's age?",
        "What is Pratyush's net worth?",
        "How old is Pratyush?",
        "How rich is Pratyush?",
        "What is Pratyush's agge?",
        "What is age?",
        "Which language does Pratyush teach in?",
    ]
    for q in questions:
        print(f"{q:40} -> {retrieve_info(q)}")
```

Real output:

```text
What is Pratyush's age?                  -> The age of Pratyush is 25 years.
What is Pratyush's net worth?            -> The net worth of Pratyush is Rs 2000.
How old is Pratyush?                     -> None
How rich is Pratyush?                    -> None
What is Pratyush's agge?                 -> None
What is age?                             -> The age of Pratyush is 25 years.
Which language does Pratyush teach in?   -> The age of Pratyush is 25 years.
```

**`rag_intro.py`** (setup: `uv add groq python-dotenv`, and `GROQ_API_KEY=...` in a `.env` file)

```python
import os

from dotenv import load_dotenv
from groq import Groq

from retrieval import retrieve_info

load_dotenv()
api_key = os.getenv("GROQ_API_KEY")
if not api_key:
    raise ValueError("GROQ_API_KEY is missing from .env")

client = Groq(api_key=api_key)
MODEL = "openai/gpt-oss-120b"


def ask_llm(question):
    # R: retrieval
    context = retrieve_info(question)
    if context is None:
        # Nothing found, so do not spend tokens and do not let the LLM guess.
        return "I don't know based on my knowledge base."

    # A: augmentation
    system_prompt = (
        "Answer in one line only. Answer only from the context below. "
        "If the answer is not in the context, say: I don't know.\n"
        f"Context: {context}"
    )

    # G: generation
    response = client.chat.completions.create(
        model=MODEL,
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": question},
        ],
    )
    return response.choices[0].message.content


for q in ["What is Pratyush's age?", "How old is Pratyush?", "What is Sumit's age?"]:
    print("Q:", q)
    print("A:", ask_llm(q), "\n")
```

Sample output (not run with a real key; the model's wording will vary):

```text
Q: What is Pratyush's age?
A: Pratyush is 25 years old.

Q: How old is Pratyush?
A: I don't know based on my knowledge base.

Q: What is Sumit's age?
A: I don't know.
```

> **Model note:** The video uses `llama-3.3-70b-versatile`. [Groq's deprecations page](https://console.groq.com/docs/deprecations) gives it a shutdown date of 16 August 2026 and suggests `openai/gpt-oss-120b` as a replacement, so the code above uses that.

## The full RAG picture

> **Extra (not in the video):** The video's description mentions "two phases" and a list of parts, but the video itself does not go through them. Here they are, since the next lessons fill in each box.

```mermaid
flowchart LR
  subgraph Ingestion["Phase 1: ingestion (once, and when documents change)"]
    D[Documents] --> L[Loader] --> C[Chunker] --> E1[Embedder] --> V[(Vector database)]
  end
  subgraph Query["Phase 2: query (every question)"]
    Q[Question] --> E2[Embedder] --> S[Search]
    S --> P[Prompt with context] --> M[LLM] --> A[Answer]
  end
  V --> S
```

| Part | Job | Lesson |
|---|---|---|
| Loader | Read text out of PDF, HTML, text files | 13 (plain text file) |
| Chunker | Cut long documents into small pieces | 15 |
| Embedder | Turn text into numbers that carry meaning | 11 |
| Vector database | Store the numbers and search them fast | 13, 14 |
| Prompt builder and LLM | Write the answer from the context | this lesson |

## RAG or fine-tuning?

> **Extra (not in the video):** This question is in the video's description but is not answered in the video.

**Fine-tuning** means training an existing model further on your own examples, so its internal numbers change.

| | RAG | Fine-tuning |
|---|---|---|
| What changes | The prompt | The model itself |
| Best for | Facts: policies, manuals, prices | Behaviour: style, format, a special task |
| When a document changes | Update that document, ready in minutes | Train again, hours to days |
| Can it show the source? | Yes | No |

[AWS guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/retrieval-augmented-generation-options/rag-vs-fine-tuning.html) recommends starting with RAG for question answering over your own documents, and notes that the two can be combined.

**When not to use RAG:**

- The model already knows it (general knowledge, common coding questions).
- The data is small and fits comfortably in the prompt. Just paste it.
- The question is a calculation or a count, such as "total sales in March". Use a database query.
- The task needs a whole document at once, such as "summarise this 80-page report". Retrieval only brings back pieces.
- You want to change tone or format, not add facts.

## Common mistakes

- **Thinking the LLM learned your data.** It did not. Remove the context and the knowledge is gone. You must send it every time.
- **Passing `None` as context and still calling the LLM.** The prompt then says "Context: None", and you are trusting the model to be honest about it.
- **Forgetting to add the system message to the `messages` list.** He warns about this in the video. The model then never sees your context.
- **`response.choices.message`.** `choices` is a list. It is `response.choices[0].message.content`. He hits this error live, so don't feel bad.
- **Blaming the LLM for a retrieval problem.** Print the context first. If the right line is not there, no model can fix it.

## Interview questions

The first five come from the video's description.

**1. Explain RAG to me.**
RAG means Retrieval-Augmented Generation. When a question comes in, software first finds the most relevant pieces of our own data, adds them to the prompt, and the LLM answers from them. It lets a model use private or fresh information without being retrained. It also reduces hallucination, because the model has real text to rely on.

**2. When would you use RAG and when fine-tuning?**
RAG when the model lacks *knowledge*, especially knowledge that changes or needs a source. Fine-tuning when the model lacks a *behaviour*, such as a fixed style or a special task. For question answering over documents, start with RAG. They can be used together.

**3. When would you not use RAG?**
When the data is small enough to paste, when the model already knows the answer, when the question is really a database query, or when the task needs the whole document. RAG adds moving parts, so it should solve a real problem.

**4. Draw the architecture of a RAG system.**
Draw two lines. Ingestion: documents → chunks → embeddings → vector database. Query: question → embedding → search → prompt with context → LLM → answer. Point out that the same embedding model must be used on both lines.

**5. What are the failure modes of RAG?**
Missed retrieval (the right text exists but is not found), wrong retrieval (found text does not answer the question), missing data (it was never in the knowledge base), and generation errors (the right context is there but the LLM ignores or misreads it). To debug, always look at the retrieved context first.

**6. Why not send all the documents to the LLM every time?**
They may not fit in the context window, and you pay for every token on every question. It is also slower, and unrelated text can distract the model. Retrieval sends only the small part that matters.

**7. Why is keyword retrieval not enough?**
It matches letters, not meaning. "How old is he?" and "What is his age?" share almost no words but ask the same thing. Small spelling mistakes also break it. It is still useful next to vector search for exact terms such as error codes.

## Quick revision

| Idea | Remember |
|---|---|
| LLM knowledge | Mostly public text, frozen at training time |
| Hallucination | A confident answer that is not true |
| RAG | Retrieve, add to the prompt, generate |
| Context | The retrieved text given to the LLM |
| Knowledge base | Any store: dictionary, PDF, JSON, vector database |
| System prompt only | Fine for a few facts |
| Upload everything | Fine for one resume, not for a company |
| Keyword retrieval | Breaks on synonyms and spelling, and matches the wrong lines |
| What comes next | Better retrieval: embeddings, then a vector database |

## Practice

1. Run `retrieval.py`, then add a `"city"` fact. Write three questions that should find it but don't.
2. Fix the "language" bug so that `age` matches only as a full word. Hint: `re.search(r"\bage\b", question)`. Check which of the seven questions still fail.
3. Remove the sentence "Answer only from the context below" and ask something public, such as "What is the capital of France? Also, what is Pratyush's age?". Compare the two answers.
4. Write a knowledge base of five facts about yourself and ask a friend to type questions without seeing your keywords. Count how many are found.

## Sources and further reading

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al., 2020)](https://arxiv.org/abs/2005.11401)
- [AWS: Comparing RAG and fine-tuning](https://docs.aws.amazon.com/prescriptive-guidance/latest/retrieval-augmented-generation-options/rag-vs-fine-tuning.html)
- [Qdrant: hybrid queries](https://qdrant.tech/documentation/concepts/hybrid-queries/)
- [Groq: models](https://console.groq.com/docs/models) and [deprecations](https://console.groq.com/docs/deprecations)
- [OpenAI: ChatGPT search](https://openai.com/index/introducing-chatgpt-search/)

---

← [Previous: Streaming](09-streaming.md) | [Next: Embeddings →](11-embeddings.md)
