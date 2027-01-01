# Lesson 13: Qdrant, a vector database for RAG

> **Video:** [15 | Quadrant Vector Database | Free AI Engineer Course | 8 Weeks](https://www.youtube.com/watch?v=7bxSYeNSWmQ) · 31:00 · **Code:** [week3/day14](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week3/day14)

(The video title says "Quadrant". The product is spelled **Qdrant**.)

## In one minute

In lesson 12 the vectors lived inside the Python program, which causes three problems: search gets slow as data grows, everything is lost when the program stops, and the vectors fill your RAM. A **vector database** solves these by storing the vectors outside your program and searching them efficiently. **Qdrant** is one such database, with a free cloud plan. In Qdrant, data lives in **collections**, and each item is a **point** with an ID, a vector and a **payload** (the original text). You upload points once with `upsert`, search with `query_points`, and pass the returned text to the LLM. RAG itself does not change.

## What you will learn

- The three reasons for a vector database, as an interview answer
- How Qdrant compares with Weaviate, Chroma, FAISS, Pinecone and pgvector
- Collection, point, vector and payload, explained through SQL
- Why the original text must be stored next to the vector
- The full code: connect, create, upload, search, answer
- Mistakes that silently break or wipe your data

## Why a vector database?

[[0:37]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=37s) He says this is the first question in any RAG interview. "Why embeddings?" was answered earlier: to make retrieval smart. "Why a vector database, and not the same Python code?" has three main answers.

### 1. Time

[[1:57]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=117s) The lesson 12 code calculates cosine similarity with every line, one by one. That is **linear search**. With 7 lines you notice nothing. He gives rough guesses for larger sizes: about 1 second for 10,000 lines and 30 seconds for 1 million. ChatGPT taking 30 seconds to *start* answering would drive users away.

> **Extra (not in the video):** His numbers are guesses ("maybe"), not measurements. On a laptop I measured about 2 seconds for 1 million vectors with a Python loop and about 0.05 seconds with a single NumPy operation. The real trouble starts with tens of millions of vectors, many users at once, or filters. Linear growth is still the right argument. Just don't quote "30 seconds" in an interview.

### 2. Persistence

[[3:12]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=192s) **Persistence** means data survives after the program stops. His example: you spend an hour creating 1 million embeddings, the electricity goes, and everything in memory is lost. Next time you spend that hour again. In Qdrant you store them once and they stay there, whatever happens to your laptop.

> **Extra (not in the video):** You could also save vectors to a file with `np.save`. That solves persistence alone. A database adds search, updating and deleting single items, filters, and access from several programs.

### 3. Memory

[[4:14]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=254s) The vectors take up RAM on your machine, and a laptop has about 8 GB.

> **Correction:** He says 1 million lines need about 7 GB. For the model in this course it is 1,000,000 × 384 × 4 bytes = **1.5 GB**. About 7 GB is what you would need for roughly 4.5 million lines. ([Qdrant's formula](https://qdrant.tech/documentation/guides/capacity-planning/): points × dimensions × bytes per number.)

[[4:46]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=286s) He also mentions **concurrent access**, meaning many users or programs using the data at the same time, and treats it as less important here.

## Which vector database?

[[5:00]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=300s) Qdrant is one option among many, just as there are many LLM companies. He names Weaviate, Chroma, FAISS, Pinecone and pgvector, and picks Qdrant for two practical reasons: it has a **free option** and it is **easy to learn and write**. He finds Weaviate slower to learn. He also says that nobody paid him to choose it.

| Name | What it is | Good when |
|---|---|---|
| **Qdrant** | Vector database: cloud, or run it yourself | You want a full database that is simple to start with |
| **Weaviate** | [Open-source vector database](https://docs.weaviate.io/weaviate) | Same kind of job, different style of API |
| **Chroma** | [Open source](https://github.com/chroma-core/chroma), can run inside your Python program | Quick prototypes |
| **Pinecone** | Managed cloud service | You don't want to run any server |
| **pgvector** | [Extension for PostgreSQL](https://github.com/pgvector/pgvector) | Your data is already in Postgres |
| **FAISS** | [Library for similarity search](https://github.com/facebookresearch/faiss), from Facebook Research | You build the storage and everything else yourself |

(The "good when" column is mine, not his.)

> **Correction:** He says Pinecone has no free access. It does have one: the [Pinecone pricing page](https://www.pinecone.io/pricing/) (checked January 2027) lists a free Starter plan with up to 2 GB of storage and up to 5 indexes. Qdrant is still a good choice for learning.

> **Correction:** He lists FAISS as a vector database. FAISS describes itself as a **library**. It searches vectors very fast, but it is not a server that stores your text, manages updates or handles users. The difference is a common interview question.

## Qdrant explained through SQL

[[6:48]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=408s) If you know SQL databases, you already know most of this. In SQL, a table has rows, and each row has columns such as id, name and address.

| SQL | Qdrant | In this lesson |
|---|---|---|
| Database server | Cluster | Your free cluster |
| Table | **Collection** | `knowledge` |
| Row | **Point** | One line of the policy |
| Primary key | Point ID | 1, 2, 3... |
| Other columns | **Vector** + **payload** | 384 numbers + the text |
| `CREATE TABLE` | `create_collection` | |
| `INSERT` / `UPDATE` | `upsert` | |
| `SELECT ... WHERE` | `query_points` | "closest to this vector" |

He explains this in detail on purpose. An interviewer may ask "So what *is* Qdrant?" just to see whether you understood it or only copied the code.

### A point has three parts

[[8:45]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=525s)

```text
Point
 ├── id:       1001
 ├── vector:   [0.12, -0.03, 0.44, ...]           384 numbers, used for searching
 └── payload:  {"text": "Pratyush is a good teacher"}   the original data
```

> **Extra (not in the video):** An ID can only be a positive whole number (or 0) or a UUID, which is a long random-looking identifier ([docs](https://qdrant.tech/documentation/concepts/points/)). `id="emp-1"` gives the error `Point id emp-1 is not a valid UUID`.

### Why store the payload?

[[9:13]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=553s) Suppose Qdrant finds that vectors V1 and V5 are closest to the question and returns only those. What do you send to the LLM? An LLM reads text. A list of 384 numbers tells it nothing about vacation days, and you cannot convert a vector back into its sentence. So the text travels with the vector, and the search returns both.

The vector is for **finding**, the payload is for **reading**.

> **Extra (not in the video):** The payload can hold more than text: `{"text": ..., "source": "leave-policy.pdf", "page": 4}`. This is how RAG apps show citations, and how you filter by user or department (lesson 14).

## The whole flow

[[11:01]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=661s)

```mermaid
flowchart TD
  subgraph once["Upload: once"]
    F["knowledge.txt"] --> E1["embedding model"] --> P["points: id + vector + payload"] --> QD[("Qdrant collection")]
  end
  subgraph each["Every question"]
    Q["question"] --> E2["same embedding model"] --> S["query_points, limit = 3"]
    QD --> S
    S --> C["payload text = context"] --> L["LLM"] --> A["answer"]
  end
```

Your own `retrieve` function disappears. Qdrant does the scoring and sorting, and you do not write cosine similarity at all.

[[15:30]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=930s) How does it avoid checking every point? He names an algorithm, **HNSW**, and leaves the details for the next lesson.

> **Extra (not in the video):** HNSW stands for Hierarchical Navigable Small World. Think of travelling to a house in another city: first the highway to the right city, then the main road to the right area, then the small street. HNSW builds a graph with layers, a few long-distance links on top and many short links below, and moves from layer to layer towards the closest points. It visits only a small part of the data. The price is that it is **approximate**: it can sometimes miss a true best match. For a tiny collection like ours, Qdrant does a plain full scan, because below a [size threshold (default 10,000 KB)](https://qdrant.tech/documentation/concepts/indexing/) that is preferred.

## Setup

[[16:51]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1011s) You need two values from Qdrant Cloud: the cluster URL and an API key. If you created a cluster on day 1 and never used it, it is probably gone, so create a new one.

1. Sign in at [cloud.qdrant.io](https://cloud.qdrant.io) and create a free cluster.
2. Copy its **endpoint** (the URL).
3. Create an API key and copy it straight away. It is [shown only once](https://qdrant.tech/documentation/cloud/authentication/).
4. Put both in `.env`, together with your Groq key:

```text
QDRANT_URL=https://your-cluster-id.region.provider.cloud.qdrant.io:6333
QDRANT_API_KEY=your-qdrant-key
GROQ_API_KEY=your-groq-key
```

```bash
uv add qdrant-client sentence-transformers groq python-dotenv
```

> **Extra (not in the video): free plan facts**, from the [Qdrant Cloud docs](https://qdrant.tech/documentation/cloud/create-cluster/), checked January 2027:
> - Qdrant now asks you to **add a credit card** before it creates a free cluster, and says you will not be charged. If you don't want to add one, use the no-account option below. It is enough for this lesson.
> - 1 GB RAM, 0.5 vCPU, 4 GB disk, 1 node.
> - An unused cluster is **suspended after 1 week** and **deleted after 4 weeks** if you do not reactivate it. Keep your source documents, so that you can always upload again.
> - New API keys expire after [90 days by default](https://qdrant.tech/documentation/cloud/authentication/). If your code suddenly gets "unauthorized" months later, check this first.

**No account?** The same library can run without a server, which is excellent for practice:

| Code | Where the data lives |
|---|---|
| `QdrantClient(":memory:")` | RAM, lost when the program ends |
| `QdrantClient(path="qdrant_data")` | A folder on your disk |
| `QdrantClient(url="http://localhost:6333")` | Your own server, for example in Docker |
| `QdrantClient(url=..., api_key=...)` | Qdrant Cloud |

The first two are called local mode, which Qdrant recommends for [development, prototyping and testing](https://github.com/qdrant/qdrant-client), not for production.

## The code, step by step

### Imports

[[18:19]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1099s)

| Import | Used for |
|---|---|
| `QdrantClient` | The connection |
| `VectorParams` | Describing the vectors: size and distance |
| `Distance` | Choosing the similarity method |
| `PointStruct` | Building one point |

### Connect

[[18:40]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1120s) It works like the Groq client: `QdrantClient(url=..., api_key=...)`. You now have two clients in one program, one for Qdrant and one for the LLM, so name them clearly.

### Create the collection

[[19:18]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1158s) Two settings matter:

- **`size=384`** must equal the output size of your embedding model. All vectors in this collection must have this length. A wrong length gives an error such as `Vector dimension error: expected dim: 3, got 2`.
- **`distance=Distance.COSINE`** is how similarity is measured. He reminds you of the angle idea: a small angle gives a high score, and 90 degrees gives cos 90° = 0.

After this step the collection exists but is empty, like a table right after `CREATE TABLE`.

> **Extra (not in the video):** Qdrant supports [Cosine, Dot, Euclid and Manhattan](https://qdrant.tech/documentation/concepts/collections/). With Cosine, it scales every vector to length 1 when you upload it and then uses the dot product, because that is faster. So if you upload `[3, 4, 0]` and read it back, you get `[0.6, 0.8, 0]`. This is normal. Also, he calls cosine an "algorithm". More exactly, cosine is the **measure** (how close are two vectors?) and HNSW is the **search algorithm** (how to find the closest ones quickly?).

[[19:38]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1178s) His script first **deletes** the collection if it already exists, so that you can run the file again and again.

> **Extra (not in the video):** That is handy in a demo but dangerous in a real app, because every run wipes your data and creates all the embeddings again. It also throws away the persistence you came for. The full example below puts uploading and asking in two separate files.

### Load and embed the text

[[21:45]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1305s) The lines now live in `knowledge.txt`. The code reads the file, removes the spaces around each line and skips empty lines. The result is the same `documents` list as in lesson 12. This time there really are six items, because each line of the file is its own document.

### Build the points

[[23:17]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1397s) For each vector, create `PointStruct(id=i + 1, vector=embedding.tolist(), payload={"text": documents[i]})`. `.tolist()` turns the NumPy array into a normal Python list.

### Upload with upsert

[[24:46]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1486s) `client.upsert(collection_name=..., points=points)` sends them all.

> **Correction:** He explains upsert as "upload + insert", and says that if a point with that ID already exists, nothing happens. Both are wrong, and the second one matters. **Upsert = update + insert.** If the ID is new, the point is inserted. If the ID **exists, the old point is overwritten** ([docs](https://qdrant.tech/documentation/concepts/points/)). I checked this: after uploading ID 1 with the text "old" and then ID 1 with the text "new", the collection has one point, and its text is "new".
>
> This is useful, because running the same upload twice does not create duplicates, and it is how you edit a document. It is also a trap: if two files both start numbering at 1, the second file silently replaces the first. ("Do nothing if it exists" is available as a separate option, `update_mode=insert_only`, from Qdrant 1.17.)

### Search

[[25:44]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1544s) `search(query, top_k=3)` embeds the question and calls `query_points`:

| Parameter | Meaning |
|---|---|
| `collection_name` | Where to search |
| `query` | The question's **vector**, not its text |
| `limit` | How many results: this is top-k |
| `with_payload=True` | Also return the text |

It returns an object, and `.points` is the list of results. Each result has `.score` and `.payload`.

> **Extra (not in the video):** Older tutorials use `client.search(...)`. It was deprecated in favour of `query_points`, and it no longer exists in the version I tested, qdrant-client 1.21.0. If you see `'QdrantClient' object has no attribute 'search'`, switch to `query_points`.

### Answer

[[27:25]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1645s) Join the three texts with new lines to make the context, and send the context and the question to the LLM. His prompt also tells the LLM what to say if the answer is missing: "I don't know based on the provided information."

## Reading the results

[[28:51]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1731s) For "How many vacation days do I get?" he gets these three lines. I ran the same file and got the same scores:

| Score | Text | Useful? |
|---|---|---|
| 0.480 | Employees receive 24 days of paid leave per year | Yes |
| 0.418 | Monday and Friday are optional work-from-home days. | No |
| 0.374 | Employees have a 90 day notice period. | No |

Two of the three do not help. They are there only because we asked for three. The LLM reads all three, ignores the extra ones and answers "You receive 24 days of paid leave per year". Returning a few extra lines is normal. Missing the right line is the real failure.

[[29:53]](https://www.youtube.com/watch?v=7bxSYeNSWmQ&t=1793s) He closes by checking the three problems again. Turn off your computer and the data is still in Qdrant (persistence). Your laptop does not hold the vectors (memory). Qdrant searches with a better algorithm than one by one (time).

## Full example

Two files: upload once, ask many times. If `QDRANT_URL` is not set, they use a local folder, so you can run this without an account.

**`knowledge.txt`**

```text
Employees receive 24 days of paid leave per year
Employees work from the office on Tuesday, Wednesday and Thursday.
Monday and Friday are optional work-from-home days.
Employees receive Rs 3000 per month for gym reimbursement.
Employees can claim Rs 2000 per month for home internet.
Employees have a 90 day notice period.
```

**`ingest.py`** (run it once, and again whenever `knowledge.txt` changes)

```python
import os

from dotenv import load_dotenv
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, PointStruct, VectorParams
from sentence_transformers import SentenceTransformer

load_dotenv()

COLLECTION = "knowledge"


def connect():
    """Qdrant Cloud if QDRANT_URL is set, otherwise a local folder."""
    url = os.getenv("QDRANT_URL")
    if url:
        return QdrantClient(url=url, api_key=os.getenv("QDRANT_API_KEY"))
    return QdrantClient(path="qdrant_data")


def main():
    with open("knowledge.txt", encoding="utf-8") as f:
        documents = [line.strip() for line in f if line.strip()]

    embedder = SentenceTransformer("all-MiniLM-L6-v2")
    vectors = embedder.encode(documents)

    client = connect()

    # Start clean, so lines removed from the file also disappear from Qdrant
    if client.collection_exists(COLLECTION):
        client.delete_collection(COLLECTION)
    client.create_collection(
        collection_name=COLLECTION,
        vectors_config=VectorParams(
            size=vectors.shape[1],        # 384 for this model
            distance=Distance.COSINE,
        ),
    )

    points = [
        PointStruct(id=i, vector=vector.tolist(), payload={"text": text})
        for i, (vector, text) in enumerate(zip(vectors, documents), start=1)
    ]
    client.upsert(collection_name=COLLECTION, points=points)

    print("Points stored:", client.count(COLLECTION).count)
    client.close()


if __name__ == "__main__":
    main()
```

**`ask.py`** (run it as often as you like; it never uploads anything)

```python
import os

from dotenv import load_dotenv
from groq import Groq
from sentence_transformers import SentenceTransformer

from ingest import COLLECTION, connect

load_dotenv()

LLM_MODEL = "openai/gpt-oss-120b"

embedder = SentenceTransformer("all-MiniLM-L6-v2")
qdrant = connect()


def search(question, top_k=3, min_score=0.3):
    """Let Qdrant do the scoring, the sorting and the threshold."""
    return qdrant.query_points(
        collection_name=COLLECTION,
        query=embedder.encode(question).tolist(),
        limit=top_k,
        score_threshold=min_score,
        with_payload=True,
    ).points


def ask_llm(question, context):
    prompt = f"""Answer the question using only the information below.
If the answer is not there, say: "I don't know based on the provided information."

Context:
{context}

Question: {question}"""
    client = Groq(api_key=os.getenv("GROQ_API_KEY"))
    response = client.chat.completions.create(
        model=LLM_MODEL,
        messages=[{"role": "user", "content": prompt}],
    )
    return response.choices[0].message.content


for question in [
    "How many vacation days do I get?",
    "Will the company pay for my wifi?",
    "Who won the cricket world cup?",
]:
    print("\nQ:", question)
    results = search(question)
    for r in results:
        print(f"   {r.score:.3f}  {r.payload['text']}")
    if not results:
        print("A: This is not in my knowledge base.")
    elif os.getenv("GROQ_API_KEY"):
        print("A:", ask_llm(question, "\n".join(r.payload["text"] for r in results)))

qdrant.close()
```

Real output of both files in local mode, without a Groq key:

```text
$ python ingest.py
Points stored: 6

$ python ask.py
Q: How many vacation days do I get?
   0.480  Employees receive 24 days of paid leave per year
   0.418  Monday and Friday are optional work-from-home days.
   0.374  Employees have a 90 day notice period.

Q: Will the company pay for my wifi?
   0.403  Employees can claim Rs 2000 per month for home internet.

Q: Who won the cricket world cup?
A: This is not in my knowledge base.
```

With a Groq key, the first two questions also get an answer line. Sample (not run; wording will vary): `A: You receive 24 days of paid leave per year.`

Run `ask.py` a second time. It still works, and nothing was uploaded again. That is persistence.

> **Model note:** He uses `llama-3.3-70b-versatile`. [Groq's deprecations page](https://console.groq.com/docs/deprecations) gives it a shutdown date of 16 August 2026 and suggests `openai/gpt-oss-120b`, which is used here.

## Common mistakes

- **Old or expired cluster or key.** The most likely reason for a connection error in this lesson. Check the URL, the key and the cluster status in the dashboard.
- **Wrong vector size.** The collection size must match the embedding model. If you change the model, create a new collection and upload everything again.
- **Same size, different model.** More dangerous, because there is no error. Another 384-number model fits into the collection, but the results are nonsense.
- **Reusing IDs.** Two files that both start at ID 1 overwrite each other.
- **Forgetting the payload.** You get good matches with no text to give to the LLM.
- **Deleting the collection on every run.** Fine for a demo, not for an app.
- **Putting keys in the code or on GitHub.** Keep them in `.env`, and add `.env` to `.gitignore`.

## Interview questions

Question 1 is stressed in the video. Questions 2 to 5 are in the video's description, and the rest are mine.

**1. Why do we need a vector database and not just Python lists?**
Three reasons. Time: a list needs a score for every item, while a vector database uses an index. Persistence: data in a program is lost when it stops. Memory: large sets do not fit in the RAM of one program. It also gives you filters, updates and access for many users.

**2. Compare Qdrant, Pinecone, Chroma, pgvector and FAISS.**
Qdrant is a full vector database that you can run yourself or use as a cloud service. Pinecone is a managed cloud service. Chroma is light and good for prototypes. pgvector adds vectors to PostgreSQL, which is a good choice if you already use Postgres. FAISS is a search library and not a database, so storage and updates are your job.

**3. What is the difference between cosine similarity and dot product?**
The dot product depends on both the direction and the length of the vectors. Cosine divides by the lengths, so only direction matters. If all vectors have length 1, the two give the same result. Qdrant uses this: it normalises vectors on upload and then calculates a dot product.

**4. How would you handle 10 million documents?**
Estimate the memory first. With 384 dimensions, the vectors need 10,000,000 × 384 × 4 = 15.4 GB, and the HNSW index about 1.5 GB more. Then use an index, upload in batches, reduce memory by storing smaller numbers (1 byte instead of 4 gives 3.8 GB), and add more machines if needed. Filters, such as per user or per department, also cut the work for each search.

**5. Why self-host a vector database, and why use a managed one?**
Self-hosting gives you control, and the data stays on your servers, which some companies require. But you handle backups, upgrades and failures yourself. Managed means less work and a faster start, for a monthly cost. Small teams usually start with managed.

**6. What is a payload, and why is it needed?**
It is the extra data stored with a vector: the original text, source file, page and so on. Search works on vectors, but the LLM needs text, and a vector cannot be turned back into text. Payloads are also used for filtering and for showing citations.

**7. What does upsert do when the ID already exists?**
It overwrites the existing point. This makes uploads safe to repeat, and it is how you update a document. It also means IDs must be unique across all your sources.

**8. Is HNSW search exact?**
No, it is approximate. It follows links in a graph and visits only part of the data, so it is fast but can miss a true nearest neighbour now and then. You can tune its settings for more accuracy at the cost of speed and memory.

## Quick revision

| Term | Meaning |
|---|---|
| Vector database | Stores vectors and finds the closest ones quickly |
| Three reasons | Time, persistence, memory |
| Cluster | Your Qdrant server in the cloud |
| Collection | Like a table, with one vector size and one distance |
| Point | Like a row: id + vector + payload |
| Payload | The original text and other details |
| Upsert | Insert if new, **overwrite** if the ID exists |
| `query_points` | Search by vector; `limit` = top-k |
| Cosine | The measure of closeness |
| HNSW | The fast, approximate search algorithm |
| Free plan | 1 GB RAM; suspended after 1 week unused, deleted after 4 |

## Practice

1. Run `ingest.py` once and `ask.py` twice. Then change "24 days" to "30 days" in `knowledge.txt` and run only `ask.py`. What does it say, and why? Fix it.
2. Use `QdrantClient(":memory:")` in a short script. Upsert the same ID twice with different text and check `client.count(...)`, to see the overwrite for yourself.
3. Add `"source"` and `"line"` to each payload and print them under every result, as a simple citation.
4. Create a free cluster, set `QDRANT_URL`, run the same two files, and find your points in the Qdrant dashboard.

## Sources and further reading

- Qdrant docs: [collections](https://qdrant.tech/documentation/concepts/collections/), [points](https://qdrant.tech/documentation/concepts/points/), [indexing](https://qdrant.tech/documentation/concepts/indexing/), [capacity planning](https://qdrant.tech/documentation/guides/capacity-planning/), [quickstart with Docker](https://qdrant.tech/documentation/quickstart/)
- Qdrant Cloud docs: [create a cluster](https://qdrant.tech/documentation/cloud/create-cluster/), [authentication](https://qdrant.tech/documentation/cloud/authentication/)
- [qdrant-client on GitHub](https://github.com/qdrant/qdrant-client) and its [releases](https://github.com/qdrant/qdrant-client/releases)
- [Pinecone pricing](https://www.pinecone.io/pricing/), [FAISS](https://github.com/facebookresearch/faiss), [pgvector](https://github.com/pgvector/pgvector), [Chroma](https://github.com/chroma-core/chroma), [Weaviate](https://docs.weaviate.io/weaviate)
- [Groq: deprecations](https://console.groq.com/docs/deprecations)

---

← [Previous: Your first RAG system](12-first-rag-system.md) | [Next: Multi-tenant RAG →](14-multi-tenant-rag.md)
