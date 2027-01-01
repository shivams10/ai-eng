# Lesson 14: Filters, HNSW and Multi-Tenant RAG with Qdrant

> **Video:** [Multi-Tenant RAG with Qdrant | Free AI Engineer Course | 8 Weeks](https://www.youtube.com/watch?v=ZCNayichcKE) · 37:22 · **Code:** [week3/day15](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week3/day15)

## In one minute

Lesson 13 searched every vector in Qdrant for the closest match. This lesson adds two ideas. **HNSW** is the algorithm that lets Qdrant find close vectors without comparing your question with every stored vector. **Filters** let you say "only look at points where category is vacation and is_active is true". Put a `company` field on every point, filter by it on every search, and one collection can safely serve many companies. That last pattern is called **multi-tenant RAG**.

## What you will learn

- Why comparing with every vector (linear search) stops working at scale
- What HNSW does, explained with the trip from Bengaluru to a shop in Delhi
- What a payload is, and how to design one you can filter on
- The three filter types: `must`, `should`, `must_not`
- What a payload index is and when you need one
- How to keep each company's data separate in one collection

> **Note on scope:** the video's description also promises CRUD operations, `set_payload`, snapshots and GDPR deletion. The video itself does not reach them, and the repo code does not either. A short version is in the "Extra" section near the end.

## Quick recap of Lesson 13

[[4:02]](https://www.youtube.com/watch?v=ZCNayichcKE&t=242s)

| Word | Meaning |
|---|---|
| Collection | A group of points, like a table in SQL |
| Point | One entry, like a row. It has an ID, a vector and a payload |
| Vector | The list of numbers made from the text (384 numbers with the MiniLM model) |
| Payload | The real data stored beside the vector: the text and any other fields |
| Upsert | The call that uploads points |

The flow: question → vector → Qdrant returns the closest points → their text becomes the context → the LLM answers.

> **Correction:** At [[5:04]](https://www.youtube.com/watch?v=ZCNayichcKE&t=304s) he says upsert adds the point if it is missing and does nothing if it already exists. In fact, if the ID already exists, Qdrant **overwrites** the old point. The word is normally read as *update + insert*. This matters: uploading a corrected policy with the same ID replaces the old one. ([Qdrant docs: Points](https://qdrant.tech/documentation/manage-data/points/))

## HNSW: finding close vectors quickly

### The problem with linear search

[[7:06]](https://www.youtube.com/watch?v=ZCNayichcKE&t=426s)

**Linear search** means: take the question vector, compute its cosine similarity with vector 1, then vector 2, and so on to the end. Then keep the top three.

With 6, 100 or 1,000 vectors this is fine. With 100 million vectors, every question needs 100 million comparisons, and every user waits for them. He says each query would take many minutes. Treat that as a dramatic illustration rather than a measurement, but the direction is right.

> **Extra (not in the video):** measured while writing these notes. Comparing one vector with 100,000 others (384 numbers each) took about 4 milliseconds on a laptop. Scale that by 1,000 and 100 million vectors need roughly 4 seconds of pure maths **per question**, and about 154 GB of memory (100,000,000 × 384 × 4 bytes). That is for one user. Hundreds of users at once make it unusable.

### The Kalyan Jewellers analogy

[[9:08]](https://www.youtube.com/watch?v=ZCNayichcKE&t=548s)

**HNSW** stands for **Hierarchical Navigable Small World**. He explains it with a trip. You are at home in Bengaluru and must reach a small shop, Kalyan Jewellers, in Connaught Place, Delhi.

**Linear search** is walking out of your house and asking every shop in every street, "Are you Kalyan Jewellers?" You finish Bengaluru, then the next city, and the next. You will get there eventually, but it is a terrible method.

**HNSW** is how you would really travel:

```text
Home in Bengaluru
   |   "Where is the airport?"           skips every shop in Bengaluru
   v
Bengaluru airport
   |   "Which flight goes to Delhi?"     skips every city in between
   v
Delhi airport
   |   "Which way is Connaught Place?"   skips the rest of Delhi
   v
Connaught Place
   |   NOW ask shop by shop              only 10-20 shops left
   v
Kalyan Jewellers
```

First get as close as possible in big hops. Only then check one by one. The world is "small" because everything is connected to something that gets you nearer.

### What that means for vectors

[[16:15]](https://www.youtube.com/watch?v=ZCNayichcKE&t=975s)

HNSW links vectors to their neighbours. For a question, it goes to the region most likely to hold close vectors, then to a smaller region inside it, and so on, until only a few candidates are left to compare.

- **Hierarchical**: there are layers. The top layer has few points and long jumps, like flights. The lower layers have more points and short steps, like streets.
- **Navigable**: you can move from point to point along the links.
- **Small world**: a few hops are enough to get from any point to any other.

You do not write any code for this. Qdrant uses HNSW by itself.

> **Extra (not in the video):** two facts that interviewers like.
> - HNSW is **approximate**. It usually finds the closest vectors, but it can miss one. You trade a little accuracy for a lot of speed. ([Qdrant course: What is HNSW](https://qdrant.tech/course/essentials/day-2/what-is-hnsw/))
> - For small collections Qdrant skips HNSW and does a plain full scan, because that is faster. The `full_scan_threshold` setting controls this (default 10,000 KB). So his six-point demo is really a full scan. ([Qdrant docs: Indexing](https://qdrant.tech/documentation/manage-data/indexing/))

## Filters: search only where it makes sense

### Why filters are needed

[[17:16]](https://www.youtube.com/watch?v=ZCNayichcKE&t=1036s)

In the last lesson the knowledge was six plain lines. Real data is usually JSON, where each text comes with extra fields. His example is an HR policy list:

| id | text | category | is_active |
|---|---|---|---|
| 1 | 24 days of leave | vacation | true |
| 2 | 8 hours of working per day | work-life balance | true |
| 3 | 12 days of leave | vacation | **false** (old policy, never deleted) |

Somebody asks, "How many days of leave?" Two things are obvious to a human:

1. This is a vacation question, so searching work-life balance rows is wasted effort.
2. Row 3 is out of date. It must not reach the LLM, however similar its text is.

Vector similarity knows neither of these. Rows 1 and 3 mean almost the same thing, so they get almost the same score. A **filter** is a hard rule on the payload that decides which points may be considered at all.

### Where does the filter value come from?

[[21:21]](https://www.youtube.com/watch?v=ZCNayichcKE&t=1281s)

Often from the screen the user is on. He describes a company FAQ page with separate sections for leave, salary and work-life balance. If someone asks from the salary section, they want salary answers, so your app already knows `category = salary` before reading the question.

### The three filter types

[[25:22]](https://www.youtube.com/watch?v=ZCNayichcKE&t=1522s)

| Type | Logic | A point is allowed when |
|---|---|---|
| `must` | AND | **every** condition in the list is true |
| `should` | OR | **at least one** condition is true |
| `must_not` | NOT | **none** of the conditions is true |

Worked example. I ran these on four points: (1) vacation, active; (2) work-life, active; (3) vacation, inactive; (4) work-life, inactive. The two conditions are `category = vacation` and `is_active = true`.

| Filter | Points allowed |
|---|---|
| `must=[vacation, active]` | 1 |
| `should=[vacation, active]` | 1, 2, 3 |
| `must_not=[vacation, active]` | 4 |
| `must_not=[vacation]` | 2, 4 |

Look at `must_not` with two conditions: it removes not only point 1, which matches both, but also points 2 and 3, because each matches **one** of them. You can also combine types in one filter, for example `must` vacation and `must_not` inactive.

### How a filter looks in code

[[33:28]](https://www.youtube.com/watch?v=ZCNayichcKE&t=2008s)

```python
from qdrant_client.models import FieldCondition, Filter, MatchValue

leave_filter = Filter(
    must=[
        FieldCondition(key="category", match=MatchValue(value="leave")),
        FieldCondition(key="is_active", match=MatchValue(value=True)),
    ]
)
```

Read it from the inside out: the payload field named `category` must match the value `leave`, **and** `is_active` must match `True`. You then pass it to the search as `query_filter=leave_filter`. Change `must` to `should` or `must_not` and the logic changes; everything else stays the same.

For "category is leave or career", use `MatchAny(any=["leave", "career"])` in place of `MatchValue`. He imports `MatchAny` in his code but does not use it.

## Payload index: a ready-made list

[[23:22]](https://www.youtube.com/watch?v=ZCNayichcKE&t=1402s)

Without help, Qdrant must open points and read their category to apply a filter. A **payload index** is a list prepared in advance, like the index page at the back of a book:

```text
category   vacation          -> points 1, 4
           work-life balance -> points 2, 3, 5
is_active  true              -> points 1, 3, 5
           false             -> points 2, 4, 6
```

Create an index for each field you will filter by, and skip the fields you never filter by. In his code:

```python
def add_category_index(client, collection_name):
    from qdrant_client.models import PayloadSchemaType

    client.create_payload_index(
        collection_name=collection_name,
        field_name="category",
        field_schema=PayloadSchemaType.KEYWORD,   # exact-match text
    )
```

Use `PayloadSchemaType.BOOL` for true/false fields and `INTEGER`, `FLOAT` or `DATETIME` for numbers and dates.

> **Correction:** He says that without the index the filter will not work ([[30:24]](https://www.youtube.com/watch?v=ZCNayichcKE&t=1824s)). It depends on where Qdrant runs. On your own Qdrant server the filter still works, only slower. On **Qdrant Cloud**, which this course uses, new collections have *strict mode* on by default, and it rejects filters on fields that have no index. So on Cloud you will see an error. ([Qdrant docs: Administration](https://qdrant.tech/documentation/ops-configuration/administration/), [Indexing](https://qdrant.tech/documentation/manage-data/indexing/))
>
> A practical result: his code only indexes `category`. If you add the `is_active` condition he suggests, also create an index on `is_active`.

> **Extra (not in the video):** create the payload indexes **before** uploading points. Qdrant adds filter-aware links to the HNSW graph while building it, and it can only do so for indexes that already exist. ([Qdrant docs: Indexing](https://qdrant.tech/documentation/manage-data/indexing/))

## His code, step by step

[[28:24]](https://www.youtube.com/watch?v=ZCNayichcKE&t=1704s)

Most of `quadrantfull.py` is the same as Lesson 13. What changed:

1. `knowledge.txt` became `knowledge.json`, with `text`, `category` and `is_active` in each item.
2. After creating the collection, it creates an index on `category`.
3. Only the `text` is turned into a vector. The **whole item** is stored as payload.
4. A new function, `search_with_filter(query, query_filter=None, top_k=3)`, passes the filter to Qdrant. If you give no filter, it behaves like the old search.
5. The Groq model changed, because Groq retired Llama 3.3 70B Versatile. He now uses `openai/gpt-oss-120b`. ([Groq deprecations](https://console.groq.com/docs/deprecations): shut down on 16 August 2026)

> **Watch out when you run his file:** the demo asks "How many vacation days do I get?" but passes the **reimbursement** filter. The filter does its job and returns only the gym and internet lines, which do not answer the question. The correct "24 days" answer printed at the end comes from a second call to the old, unfiltered `search`. It is a good lesson in itself: a wrong filter hides the right answer completely.

## Multi-tenant RAG: one collection, many companies

[[36:30]](https://www.youtube.com/watch?v=ZCNayichcKE&t=2190s)

A **tenant** is one customer of your app: a company, a team or a single user. **Multi-tenant** means many customers share the same system.

His example: the HR knowledge base serves Google, Akamai and Microsoft. Add a `company` field to every point, create an index on it, and filter by it. An Akamai employee then sees only Akamai's policies.

```text
                         one collection
 Akamai user  --company=akamai-->  [akamai] [akamai] [google] [microsoft] ...
                                      ^        ^
                                      only these can be returned
```

He covers this in about a minute, so the rest of this section goes deeper.

### Extra (not in the video): why not one collection per company?

| | One shared collection + filter | One collection per tenant |
|---|---|---|
| Many small tenants | Works well | Each collection costs memory and setup |
| Adding a new customer | Just upload points with the new name | Create and manage a new collection |
| Separation | Depends on your filter being present every time | Stronger, physical separation |
| Qdrant's advice | The normal choice | Only for a limited number of tenants that need strict isolation |

Source: [Qdrant docs: Multitenancy](https://qdrant.tech/documentation/manage-data/multitenancy/).

### Extra (not in the video): the safety rules

The danger is simple: **forget the filter once and you show one company's data to another.** Qdrant will not guess that you forgot.

1. **Take the tenant from the login session, never from the question.** If a user can type or send `company=google`, the filter protects nothing.
2. **Filter in the database, not in the prompt.** "Only answer about Akamai" in a prompt is a request that the LLM may ignore. Data that never reaches the LLM cannot leak.
3. **Use one search function** that always adds the tenant filter and fails if the tenant is missing. Do not call `query_points` from anywhere else.
4. **Test for leaks** automatically, as the full example does.
5. **Add a safety net.** From Qdrant 1.21, the strict mode option `require_tenant_filter` makes the server reject filter-based reads that have no tenant filter.

### Extra (not in the video): telling Qdrant which field is the tenant

Mark the tenant field with `is_tenant=True` (Qdrant 1.11 or later). Qdrant then stores each tenant's points together, which makes reading them faster. With very many tenants, Qdrant also suggests building small per-tenant HNSW graphs (`payload_m=16`) and no global one (`m=0`).

```python
from qdrant_client.models import HnswConfigDiff, KeywordIndexParams

tenant_index = KeywordIndexParams(type="keyword", is_tenant=True)
per_tenant_graph = HnswConfigDiff(payload_m=16, m=0)
```

> **Correction (to the video description):** the description says Notion AI uses one massive Qdrant collection filtered by `workspace_id`. He does not say this in the video, and Notion's own engineering article does not mention Qdrant: it says they moved their whole workload to a different vector database, turbopuffer. The general idea of separating data by workspace is real; the product detail is not supported. ([Notion: Two years of vector search](https://www.notion.com/blog/two-years-of-vector-search-at-notion))

## Full example

This runs on your computer with no API key and no Qdrant account, because `QdrantClient(":memory:")` keeps everything in RAM. The policies are made up.

Install: `uv add qdrant-client sentence-transformers`

```python
from qdrant_client import QdrantClient
from qdrant_client.models import (
    Distance, FieldCondition, Filter, KeywordIndexParams,
    MatchValue, PayloadSchemaType, PointStruct, VectorParams,
)
from sentence_transformers import SentenceTransformer

COLLECTION = "hr_policies"
model = SentenceTransformer("all-MiniLM-L6-v2")      # 384 numbers per text
client = QdrantClient(":memory:")                    # no account, no API key

# ---------- 1. Made-up policies for three companies ----------
documents = [
    {"company": "akamai",    "category": "leave",         "is_active": True,  "text": "Employees receive 24 days of paid leave per year."},
    {"company": "akamai",    "category": "leave",         "is_active": False, "text": "Employees receive 12 days of paid leave per year."},
    {"company": "akamai",    "category": "reimbursement", "is_active": True,  "text": "Employees can claim Rs 2000 per month for home internet."},
    {"company": "google",    "category": "leave",         "is_active": True,  "text": "Employees receive 30 days of paid leave per year."},
    {"company": "google",    "category": "reimbursement", "is_active": True,  "text": "Employees can claim Rs 5000 per month for the gym."},
    {"company": "microsoft", "category": "leave",         "is_active": True,  "text": "Employees receive 20 days of paid leave per year."},
]

# ---------- 2. One collection, with an index on every field we filter by ----------
client.create_collection(
    collection_name=COLLECTION,
    vectors_config=VectorParams(size=384, distance=Distance.COSINE),
)
client.create_payload_index(COLLECTION, "company",
    field_schema=KeywordIndexParams(type="keyword", is_tenant=True))
client.create_payload_index(COLLECTION, "category", field_schema=PayloadSchemaType.KEYWORD)
client.create_payload_index(COLLECTION, "is_active", field_schema=PayloadSchemaType.BOOL)

# ---------- 3. Embed the text, keep everything else as payload ----------
vectors = model.encode([d["text"] for d in documents])
client.upsert(
    collection_name=COLLECTION,
    points=[
        PointStruct(id=i, vector=v.tolist(), payload=d)
        for i, (d, v) in enumerate(zip(documents, vectors), start=1)
    ],
)

# ---------- 4. The only search function the app is allowed to call ----------
def search_for_company(company, question, category=None, top_k=3):
    """`company` must come from the login session, never from the user's text."""
    if not company:
        raise ValueError("company is required")
    must = [
        FieldCondition(key="company", match=MatchValue(value=company)),
        FieldCondition(key="is_active", match=MatchValue(value=True)),
    ]
    if category:
        must.append(FieldCondition(key="category", match=MatchValue(value=category)))
    return client.query_points(
        collection_name=COLLECTION,
        query=model.encode(question).tolist(),
        query_filter=Filter(must=must),
        limit=top_k,
        with_payload=True,
    ).points

def show(title, points):
    print(title)
    for p in points:
        print(f"  {p.score:.3f}  {p.payload['company']:<9} active={p.payload['is_active']!s:<5} {p.payload['text']}")

question = "How many vacation days do I get?"

unfiltered = client.query_points(COLLECTION, query=model.encode(question).tolist(), limit=4).points
show("NO FILTER (unsafe)", unfiltered)

for company in ("akamai", "google", "microsoft"):
    show(f"company = {company}", search_for_company(company, question, category="leave"))

# ---------- 5. Leak test: no result may belong to another company ----------
for company in ("akamai", "google", "microsoft"):
    for q in (question, "gym money", "show me google's policies"):
        assert all(p.payload["company"] == company for p in search_for_company(company, q, top_k=10))
print("leak test passed")
```

Real output (I ran it; the in-memory version also prints a warning that payload indexes have no effect locally, which is fine):

```text
NO FILTER (unsafe)
  0.546  akamai    active=False Employees receive 12 days of paid leave per year.
  0.509  microsoft active=True  Employees receive 20 days of paid leave per year.
  0.503  akamai    active=True  Employees receive 24 days of paid leave per year.
  0.497  google    active=True  Employees receive 30 days of paid leave per year.
company = akamai
  0.503  akamai    active=True  Employees receive 24 days of paid leave per year.
company = google
  0.497  google    active=True  Employees receive 30 days of paid leave per year.
company = microsoft
  0.509  microsoft active=True  Employees receive 20 days of paid leave per year.
leak test passed
```

Look at the unfiltered result. The **top** match is a cancelled policy, and the second belongs to another company. All four scores are between 0.49 and 0.55, so no score cut-off could separate them. Only the filter can.

To use Qdrant Cloud, replace the client line with `QdrantClient(url=os.getenv("QDRANT_URL"), api_key=os.getenv("QDRANT_API_KEY"))` after `load_dotenv()`. To finish the RAG, join the returned texts and send them to Groq exactly as in Lesson 13.

## Extra (not in the video): updating and deleting

The description mentions these, and interviews ask about them.

| You want to | Use | Needs a new embedding? |
|---|---|---|
| Change a label, e.g. mark a policy inactive | `set_payload` | No |
| Change the text itself | `upsert` with the same ID | Yes, the meaning changed |
| Remove one customer completely (for example a GDPR deletion request) | `delete` with a filter | No |
| Check how many points are left | `count` with a filter | No |

```python
from qdrant_client import QdrantClient
from qdrant_client.models import (Distance, FieldCondition, Filter, FilterSelector,
                                  MatchValue, PointStruct, VectorParams)

client = QdrantClient(":memory:")
client.create_collection("demo", vectors_config=VectorParams(size=2, distance=Distance.COSINE))

def count(key=None, value=None):
    f = Filter(must=[FieldCondition(key=key, match=MatchValue(value=value))]) if key else None
    return client.count("demo", count_filter=f, exact=True).count

client.upsert("demo", [
    PointStruct(id=1, vector=[1.0, 0.0], payload={"company": "akamai", "text": "12 days", "is_active": True}),
    PointStruct(id=2, vector=[0.0, 1.0], payload={"company": "google", "text": "30 days", "is_active": True}),
])

# Upsert with an id that already exists: the old point is replaced
client.upsert("demo", [PointStruct(id=1, vector=[1.0, 0.0], payload={"text": "24 days"})])
print("after upsert     :", client.retrieve("demo", [1])[0].payload, "| points:", count())

# set_payload: change only these fields, keep the vector and the other fields
client.set_payload("demo", payload={"company": "akamai", "is_active": False}, points=[1])
print("after set_payload:", client.retrieve("demo", [1])[0].payload)

# Delete everything that belongs to one tenant
client.delete("demo", points_selector=FilterSelector(filter=Filter(
    must=[FieldCondition(key="company", match=MatchValue(value="google"))])))
print("google points    :", count("company", "google"), "| all points:", count())
```

Real output:

```text
after upsert     : {'text': '24 days'} | points: 2
after set_payload: {'text': '24 days', 'company': 'akamai', 'is_active': False}
google points    : 0 | all points: 1
```

The first line shows a trap: the upsert forgot `company`, and the field disappeared. Upsert replaces the **whole** point, so always send the full payload.

## The mini project he sets

[[0:00]](https://www.youtube.com/watch?v=ZCNayichcKE&t=0s)

The video opens with an idea for the next project, a **YouTube Revisor**. Students remember that a question was covered somewhere in 100 videos but not where. So: get the transcript of every video, store it in Qdrant once, and keep the video link and timestamp in the payload. Ask "Where was sliding window explained?" and get back something like "video 12, at 30:07". It is a good example of a payload that is useful for more than filtering.

## Common mistakes

- Reading the tenant name from user input instead of the login session.
- Forgetting the filter in one place, such as an admin page or a test script.
- Filtering on a field with no index on Qdrant Cloud, which gives an error.
- A type mismatch: storing `"true"` (text) but filtering with `True` (boolean) matches nothing.
- Fetching the top 3 first and filtering in Python afterwards. All three may belong to other companies, leaving you with nothing. Filter inside the search.
- Indexing every payload field, even ones you never filter by. Indexes cost memory.

## Interview questions

**From the video**

**1. What is HNSW?**
Hierarchical Navigable Small World is a graph-based algorithm for finding close vectors quickly. Vectors are linked to their neighbours in layers. A search starts with long hops in the top layer, moves to the right region, then takes smaller steps until only a few candidates remain. It avoids comparing the query with every vector.

**2. What is the difference between `must`, `should` and `must_not`?**
`must` is AND: every condition has to be true. `should` is OR: at least one has to be true. `must_not` is NOT: none may be true. They can be combined in one filter.

**3. Why create a payload index?**
It is a prepared list of which points have which value, so Qdrant can apply a filter without reading every payload. Create one for each field you filter by, before uploading data. On Qdrant Cloud, filtering on an unindexed field is rejected by default.

**From the video description and me**

**4. How do you make sure a user sees only their own company's data?**
Store a tenant ID in every point's payload and add a `must` condition on it to every search. The ID comes from the authenticated session, not from the request text. Put this in one shared function, add leak tests, and turn on `require_tenant_filter` as a safety net.

**5. Is HNSW exact?**
No, it is approximate nearest neighbour search. It can miss a true neighbour in exchange for speed. You can raise the search effort (`hnsw_ef`) for better accuracy, or ask for exact search when the data is small.

**6. One collection per tenant, or one shared collection?**
Usually one shared collection with a tenant filter, because thousands of collections waste resources. Use separate collections when there are few tenants and they need strict separation, for example for legal reasons.

**7. How do you handle a request to delete a customer's data?**
Delete by filter on the tenant or user ID, then count with the same filter to confirm zero points remain. Also remove the original files, caches and backups, since the vector database is only one copy.

## Quick revision

| Idea | Remember |
|---|---|
| Linear search | Ask every shop in every city |
| HNSW | Flight first, street last. Fast but approximate |
| Payload | The fields stored beside the vector |
| Filter | A hard rule on payload fields, applied during the search |
| `must` / `should` / `must_not` | AND / OR / NOT |
| Payload index | The index page of a book; create before uploading |
| Upsert | Adds the point or replaces the whole old one |
| Multi-tenant | Many customers, one collection, a tenant filter on every query |
| Golden rule | Tenant comes from the session, never from the user |

## Practice

1. Run the full example. Then remove the `is_active` condition and search as Akamai. Which policy comes first now?
2. Add a fourth company with two policies and extend the leak test to cover it.
3. Write a filter for "leave **or** reimbursement policies that are active, for Google only". (Hint: `MatchAny` inside `must`.)
4. Add a `year` number to each policy and filter for 2026 or later. (Look up `Range` in the Qdrant filtering docs.)

## Sources and further reading

- [Qdrant: Filtering](https://qdrant.tech/documentation/search/filtering/)
- [Qdrant: Multitenancy](https://qdrant.tech/documentation/manage-data/multitenancy/)
- [Qdrant: Indexing](https://qdrant.tech/documentation/manage-data/indexing/)
- [Qdrant: Points](https://qdrant.tech/documentation/manage-data/points/) and [Payload](https://qdrant.tech/documentation/manage-data/payload/)
- [Qdrant: Administration (strict mode)](https://qdrant.tech/documentation/ops-configuration/administration/)
- [Qdrant course: What is HNSW](https://qdrant.tech/course/essentials/day-2/what-is-hnsw/)
- [Groq: Deprecations](https://console.groq.com/docs/deprecations)
- [Notion: Two years of vector search at Notion](https://www.notion.com/blog/two-years-of-vector-search-at-notion)

---

← [Previous: Lesson 13](13-qdrant-vector-database.md) | [Next: Lesson 15](15-chunking-strategies.md) →
