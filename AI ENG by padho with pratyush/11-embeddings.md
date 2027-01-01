# Lesson 11: Embeddings without the maths

> **Video:** [Ep 13. Embeddings Without MATH | Free AI Engineer Course | 8 Weeks](https://www.youtube.com/watch?v=fqf4pdGCev0) · 26:21 · **Code:** [week3/day12](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week3/day12)

## In one minute

A computer can compare numbers, but it does not understand that "traffic jam" and "how much traffic" are about the same thing. An **embedding** turns a piece of text into a list of numbers that describes its meaning, so texts with similar meaning get similar numbers. You then compare two lists with **cosine similarity**, a score that is close to 1 when the meanings are close. In the code you use a small free model, `all-MiniLM-L6-v2`, which turns any sentence into 384 numbers. This replaces the weak keyword matching of lesson 10 with search by meaning.

## What you will learn

- Why keyword search fails even on simple human language
- What a vector, a feature and an embedding are, using cake and Kurkure
- What cosine similarity measures, and how to read its score
- How to create embeddings in Python for free
- How this makes the "R" in RAG smart
- What embeddings still get wrong

## The problem: humans match meaning, computers match letters

[[0:00]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=0s) In lesson 10, retrieval broke when a word was spelled wrong or replaced by a synonym, because it was looking for the exact word.

[[1:38]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=98s) His example:

- Someone tells you: "There is a **jam** on Borne Road."
- Later someone asks you: "How much **traffic** is there on Borne Road?"

Ignore the road name and the two sentences share no important word. You still answer instantly: "A lot, don't go there." You know a jam on a road means traffic.

Another example of his: in villages in Bihar, people say they are going to the *maidan* (field) when they mean going to the toilet. The words are different, but everyone there knows the meaning. Humans learn this by hearing language all their life.

[[4:00]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=240s) A computer given a 1,000-page PDF finds the word "cat" immediately. Ask it for words *similar to* cat, and plain search cannot tell you that "animal" is related.

But computers are very good at one thing: **numbers**. So the idea is to turn meaning into numbers.

## Building an embedding by hand: cake, apple, Kurkure

[[5:06]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=306s) This is the heart of the lesson. Take some foods and give each one two scores from 0 to 10:

1. How **sweet** is it?
2. How **crunchy** is it?

| Food | Sweet | Crunchy | As a list |
|---|---|---|---|
| Apple | 8 | 7 | `[8, 7]` |
| Cake | 10 | 2 | `[10, 2]` |
| Kurkure (a crunchy snack) | 1 | 9 | `[1, 9]` |
| Milkshake | 10 | 0 | `[10, 0]` |
| Walnut | 0 | 10 | `[0, 10]` |

Three terms come out of this table:

- **Feature:** one thing you measure, like sweetness.
- **Vector:** a list of numbers. `[8, 7]` is a vector with 2 numbers.
- **Embedding:** a vector that represents the *meaning* of something, built from features. It works for text, and also for images or music.

The number of values in the vector is its **dimension**. Here it is 2.

### Comparing them

[[8:07]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=487s) To see how different two foods are, subtract feature by feature, ignore the minus sign, and add up:

| Pair | Sweet difference | Crunchy difference | Total (out of 20) |
|---|---|---|---|
| Cake and Kurkure | 9 | 7 | **16** |
| Apple and cake | 2 | 5 | **7** |
| Milkshake and walnut | 10 | 10 | **20** |
| Milkshake and cake | 0 | 2 | **2** |

Without knowing what food is, the computer can now say that cake is closer to apple than to Kurkure, and that milkshake and walnut are as far apart as possible. You gave it meaning in a form it can calculate with.

```text
crunchy
  10 | W                     W = walnut  [0,10]
   9 |  K                    K = Kurkure [1,9]
   7 |                A      A = apple   [8,7]
     |
   2 |                    C  C = cake    [10,2]
   0 |____________________M  M = milkshake [10,0]
     0                   10   sweet
```

Close on the map means close in meaning. The video's description calls this "GPS coordinates for meaning".

## From 2 features to hundreds

[[12:11]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=731s) Two features are enough for snacks and useless for anything else. How sweet is Pratyush? How crunchy is he? It makes no sense. To describe people you need height, weight and age. To describe laptops you need RAM. The more features, the more kinds of things you can describe and the finer the difference you can see.

So real embeddings have hundreds of numbers.

> **Correction:** He says the usual size is **784**, then notices on screen that his model prints **384**. 384 is right for `all-MiniLM-L6-v2` ([model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)). The other very common size is **768**, not 784, for example in [all-mpnet-base-v2](https://huggingface.co/sentence-transformers/all-mpnet-base-v2).

> **Extra (not in the video):** In a real model, nobody chooses the features. There is no slot called "sweetness" that you can point to. The model is trained on a huge number of text pairs (over 1 billion for this one) to put texts that belong together close to each other, and it works out its own 384 directions. Any single number, like `-0.08`, means nothing to a human. Only the whole list, compared with another list, is useful. So "sweet and crunchy" is a picture to help you think, not a description of what is inside.

## Cosine similarity

[[11:59]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=719s) Real systems do not subtract. They use **cosine similarity**. He is clear that his subtraction is only for teaching.

[[20:56]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=1256s) Think of each vector as an arrow starting at zero. Cosine similarity looks at the **angle** between two arrows:

```text
   same direction          at 90 degrees         opposite direction

     /  /                      |                    <-----*----->
    /  /                       |______
   score near 1              score 0                 score -1
   very similar              not related             opposite direction
```

How he reads the score [[13:12]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=792s):

| Score | His meaning |
|---|---|
| 1 | Very similar |
| 0.5 | Somewhat similar, like cake and apple |
| Negative, such as -0.5 | Not similar at all |

Note the naming. At first he says "cosine *difference*", and later he corrects himself: it is a **similarity**. Higher means more alike. (**Cosine distance** also exists. It is 1 minus the similarity, so there lower means more alike.)

### The maths, if you want it

> **Extra (not in the video):** He skips the formula on purpose. It is short, so here it is with apple `[8, 7]` and cake `[10, 2]`:
>
> 1. Multiply matching numbers and add: 8×10 + 7×2 = 94. This is the **dot product**.
> 2. Length of each arrow: √(8² + 7²) = 10.63 and √(10² + 2²) = 10.20. This is the **norm**.
> 3. Divide: 94 ÷ (10.63 × 10.20) = **0.867**.
>
> In code: `np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))`.
>
> Dividing by the lengths removes size and keeps only direction. That is the whole purpose of the part he could not remember in the video.

The same five foods with real cosine similarity:

| Pair | His difference (low = similar) | Cosine similarity (high = similar) |
|---|---|---|
| Milkshake and cake | 2 | 0.981 |
| Apple and cake | 7 | 0.867 |
| Cake and Kurkure | 16 | 0.303 |
| Milkshake and walnut | 20 | 0.000 |

Both methods give the same order, so his shortcut teaches the right idea.

## Creating embeddings in Python

[[15:16]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=916s) You do not use Groq here. Embeddings come from a different kind of model. His library is **Sentence Transformers**, which runs on your own computer, so there is no API key and no cost.

```bash
uv add sentence-transformers numpy
```

- **NumPy** is Python's library for working with arrays of numbers.
- `all-MiniLM-L6-v2` is the embedding model. It is downloaded from Hugging Face (a public website for AI models) the first time and reused after that.

[[18:19]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=1099s) One sentence in, 384 numbers out:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
embedding = model.encode("Machine learning is fun.")

print(embedding.shape)
print(embedding[:5])   # only the first 5 of 384
```

Real output:

```text
(384,)
[-0.0046161  -0.08052151  0.07581388  0.00348902 -0.04938736]
```

The first run may show a warning about "unauthenticated requests to the HF Hub". It only means you have no Hugging Face token set. You can ignore it.

Every text gives exactly 384 numbers, whether it is one word or a paragraph. That is why any two texts can be compared.

> **Extra (not in the video):** There is a limit on the input. This model [cuts off text longer than 256 word pieces](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) by default, with no error. Embed a 10-page document in one go and everything after roughly the first 200 words is ignored. This is one reason documents are split into chunks (lesson 15).

## Testing the scores

[[22:09]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=1329s) He compares three pairs. I ran the same ones:

| Text 1 | Text 2 | Score |
|---|---|---|
| There are 24 paid leaves | There are 24 vacation days | 0.437 |
| I love pizza | There are 24 vacation days | 0.085 |
| There are 24 paid leaves | cat is a wild animal | 0.022 |

He expected the last one to be negative, and it was not. That surprise is worth keeping. With this model, unrelated sentences usually score **around 0**, not -1. So do not wait for a minus sign to decide that two texts are unrelated.

More pairs I tried, also with real scores:

| Text 1 | Text 2 | Score | What it shows |
|---|---|---|---|
| There is a traffic jam on Borne Road | How much traffic is there on Borne Road right now? | 0.669 | His road example works |
| cat | feline | 0.698 | No shared letters needed |
| cat | car | 0.463 | Single short words are noisy |
| The food was good | The food was **not** good | 0.821 | Opposite meaning, high score |

The last row matters. Embeddings mostly capture **what the text is about**. Both sentences are about food quality, so they look close, even though they say opposite things.

> **Extra (not in the video):** The description lists fixed thresholds (0.8, 0.6, 0.4), but the video does not teach them, and fixed numbers do not carry over between models. The makers of the BGE models say [what matters is the relative order of the scores, not the absolute value](https://huggingface.co/BAAI/bge-small-en-v1.5), because their scores mostly fall between 0.6 and 1. In the table above, 0.437 is a *good* match for MiniLM. Always look at scores on your own data first.

## How this fixes RAG

[[24:28]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=1468s) Put the pieces together:

```text
Once:            each line of the knowledge base  --> vector
Every question:  the question                     --> vector

Compare the question vector with every line's vector.
Take the 2 lines with the highest scores.
Give those lines (as text) to the LLM.
```

Retrieval changed from **keyword-based** to **vector-based**. In a real product this is called **semantic search**: searching by meaning.

> **Correction:** He ends by saying vectors will catch your question even with spelling mistakes, bad grammar or different words. Different words: yes, that is their strength. Spelling mistakes: *sometimes*. I tested it on the office knowledge base below:
>
> - "How much **vacation** do I get?" finds the 24 days leave line first, with 0.433.
> - "How much **vacashun** do I get?" finds the *gym reimbursement* line first (0.284). The leave line drops to 0.171.
>
> The misspelled word is broken into small pieces that carry little of the right meaning. Vectors are more tolerant than `if "age" in question`, but they are not a spell checker.

## Choosing an embedding model

[[17:16]](https://www.youtube.com/watch?v=fqf4pdGCev0&t=1036s) He uses the smallest model and says bigger ones, with longer vectors, perform better.

> **Correction:** Longer vectors do *not* automatically mean better results. Training matters at least as much. OpenAI says its `text-embedding-3-large`, cut down to only **256** numbers, still beats its older ada-002 model at the full **1,536** on a standard benchmark ([OpenAI embeddings guide](https://developers.openai.com/api/docs/guides/embeddings)). Longer vectors also cost more memory and search time.

> **Extra (not in the video):** The description promises a comparison of models. Here is a short one, from their official pages:

| Model | Dimension | Max input | Runs where | Use it when |
|---|---|---|---|---|
| `all-MiniLM-L6-v2` | 384 | 256 word pieces | Your computer, free | Learning, small English projects |
| `all-mpnet-base-v2` | 768 | 384 word pieces | Your computer, free | Better English quality; MiniLM is about [5 times faster](https://sbert.net/docs/sentence_transformer/pretrained_models.html) |
| `bge-small-en-v1.5` | 384 | 512 tokens | Your computer, free | English search |
| `paraphrase-multilingual-MiniLM-L12-v2` | 384 | 128 tokens | Your computer, free | Many languages, including Hindi |
| `text-embedding-3-small` | 1536 | see OpenAI's guide | OpenAI API, paid | You prefer not to run a model yourself |

Language matters for this course's audience. "Aaj road par jaam laga hua hai" against "How much traffic is there?" scores only 0.185 with MiniLM, because it is an English model. For Hindi text, test a multilingual model on your own sentences.

**The rule you must not break:** use the same model for the documents and for the question. Two models have different "maps", so their numbers cannot be compared, even when both have 384 dimensions. If you change the model, embed everything again.

## Full example

A mini semantic search engine, next to keyword search. No API key needed.

```python
import numpy as np
from sentence_transformers import SentenceTransformer

documents = [
    "Employees receive 24 days of paid leave per year.",
    "Employees work from the office on Tuesday, Wednesday and Thursday. "
    "Monday and Friday are optional work-from-home days.",
    "Employees receive Rs 3000 per month for gym reimbursement.",
    "Employees can claim Rs 2000 per month for home internet.",
    "Employees have a 90 day notice period.",
]

model = SentenceTransformer("all-MiniLM-L6-v2")

# Done once: one vector per document, shape (5, 384)
document_vectors = model.encode(documents)


def cosine_similarity(a, b):
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))


def keyword_search(query_word):
    """Old way: does the exact word appear?"""
    return [d for d in documents if query_word.lower() in d.lower()]


def semantic_search(query, top_k=2):
    """New way: which documents are closest in meaning?"""
    query_vector = model.encode(query)
    scored = [
        (float(cosine_similarity(query_vector, vector)), text)
        for vector, text in zip(document_vectors, documents)
    ]
    scored.sort(reverse=True)      # highest score first
    return scored[:top_k]


print("Keyword 'vacation':", keyword_search("vacation"))
print("Keyword 'wifi':    ", keyword_search("wifi"))

for query in [
    "How much vacation do I get?",
    "Will the company pay for my wifi?",
    "Who won the cricket world cup?",
]:
    print("\n" + query)
    for score, text in semantic_search(query):
        print(f"  {score:.3f}  {text}")
```

Real output:

```text
Keyword 'vacation': []
Keyword 'wifi':     []

How much vacation do I get?
  0.433  Employees receive 24 days of paid leave per year.
  0.268  Employees receive Rs 3000 per month for gym reimbursement.

Will the company pay for my wifi?
  0.403  Employees can claim Rs 2000 per month for home internet.
  0.277  Employees receive Rs 3000 per month for gym reimbursement.

Who won the cricket world cup?
  0.127  Employees can claim Rs 2000 per month for home internet.
  0.064  Employees receive Rs 3000 per month for gym reimbursement.
```

How to read it: "vacation" and "wifi" appear nowhere in the documents, yet the right line comes first both times. The cricket question has no answer here, but search **still returns two lines**, with low scores. Search always returns the closest thing it has, even when the closest thing is useless. Lesson 12 deals with that.

## Common mistakes

- **Sending the vector to the LLM.** The LLM needs the original text. Vectors are only for searching.
- **Using one model for documents and another for questions.** You get numbers, but they are meaningless.
- **Comparing scores from different models.** A 0.5 in one model can be a strong match and in another a weak one.
- **Calling a high score "true".** Similar means "about the same topic", not "correct" and not "agrees".
- **Loading the model inside the search function.** It is slow. Load it once at the top.
- **Printing the whole vector.** You get 384 numbers that tell you nothing. Print `.shape` and a few values.

## Interview questions

The first six come from the video's description.

**1. What is an embedding?**
A list of numbers that represents the meaning of a piece of data, such as a sentence. An embedding model is trained so that things with similar meaning get vectors that are close to each other. That lets a computer compare meaning using arithmetic.

**2. How does semantic search work?**
Embed every document once and store the vectors. When a query comes, embed it with the same model, score it against the stored vectors, and return the documents with the highest scores. It works when the words are different but the meaning is close.

**3. What is cosine similarity?**
A score for how closely two vectors point in the same direction, based on the angle between them. 1 means the same direction, 0 means unrelated, and -1 means opposite. It ignores the length of the vectors. In practice, unrelated sentences score near 0, not -1.

**4. How do you pick an embedding model?**
Check the language of your data, the maximum input length, speed and cost, vector size (it decides memory), and whether data may leave your servers. Then test two or three models on real questions from your own data. Start small, and change only if the results show a problem.

**5. Why does semantic search beat keyword search?**
It finds "24 days of paid leave" for the question "How much vacation do I get?", where no important word matches. Keyword search is still better for exact strings such as error codes or product IDs. Many real systems combine both.

**6. What is the difference between embeddings and one-hot encoding?**
One-hot encoding gives every word its own position: a long list with a single 1 and the rest 0. Every pair of different words is then equally far apart, so "cat" is no closer to "feline" than to "pizza". Embeddings are short, dense lists of decimals where distance carries meaning.

**7. "The food was good" and "The food was not good" got 0.82. Why, and is it a problem?**
Both sentences are about the same topic and share almost all their words, so their vectors are close. Embeddings measure topic closeness much better than agreement. For retrieval this is usually fine, because the LLM reads the real text afterwards. For sentiment or fact checking you need something else.

## Quick revision

| Idea | Remember |
|---|---|
| Vector | A list of numbers |
| Embedding | A vector that carries meaning |
| Feature | One measured quality, like sweetness (in real models: learned, without names) |
| Dimension | How many numbers; 384 for MiniLM |
| Cosine similarity | Angle between two vectors; higher = more alike |
| Unrelated text | Around 0, not -1 |
| Library | `sentence-transformers`, runs locally, free |
| Golden rule | Same model for documents and questions |
| Weak spots | Negation, heavy spelling mistakes, exact codes, other languages |

## Practice

1. On paper, add a third feature, "salty", to the food table. Score apple, cake, Kurkure and pickle, and find the closest pair using his subtraction method.
2. Write five pairs of sentences. Guess each score before running `cosine_similarity`. Where were you most wrong?
3. Replace the documents in the full example with ten lines from your own notes. Ask five questions without using any word from the notes.
4. Run the full example again with `all-mpnet-base-v2`. Compare the order of the results, the scores and the time taken.

## Sources and further reading

- [all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
- [all-mpnet-base-v2 model card](https://huggingface.co/sentence-transformers/all-mpnet-base-v2)
- [paraphrase-multilingual-MiniLM-L12-v2 model card](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2)
- [bge-small-en-v1.5 model card](https://huggingface.co/BAAI/bge-small-en-v1.5)
- [Sentence Transformers: usage](https://sbert.net/docs/sentence_transformer/usage/usage.html) and [pretrained models](https://sbert.net/docs/sentence_transformer/pretrained_models.html)
- [OpenAI: embeddings guide](https://developers.openai.com/api/docs/guides/embeddings)

---

← [Previous: What is RAG](10-what-is-rag.md) | [Next: Your first RAG system →](12-first-rag-system.md)
