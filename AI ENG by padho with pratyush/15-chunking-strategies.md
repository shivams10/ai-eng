# Lesson 15: Chunking Strategies for RAG

> **Video:** [Chunking Strategies for RAG | Free AI Engineer Course | 8 Weeks](https://www.youtube.com/watch?v=bm_0jH5ve8U) · 28:53 · **Code:** shown in Google Colab; I did not find it in the course repo, so the code below is rebuilt from what he explains

## In one minute

**Chunking** means cutting a big document into smaller pieces so that each piece gets its own embedding. It decides what your RAG can find: if a sentence is cut in the wrong place, the right answer may never reach the LLM. The video covers four strategies: fixed size, paragraph, recursive and semantic. None is "the best". You choose by looking at your data, and you check the choice with RAG evaluation (Lesson 16).

## What you will learn

- What a chunk is and why documents must be cut
- How each of the four strategies works, and how each one fails
- What goes wrong when chunks are too small or too big
- What overlap is and why it helps
- How to chunk code
- How to do it with LangChain's text splitters

## What is chunking and why do we need it?

[[1:00]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=60s)

Until now the knowledge base was six lines, and each line made sense alone. One line became one vector. Easy.

Real documents are not like that. Imagine being handed a 300-page novel with 100,000 words and told, "Build a RAG on this." What becomes one vector?

- the whole book?
- each page?
- every two pages, or half a page?

Ten people would give ten answers. A **chunk** is simply a piece (like a "chunk of land"), and a **chunking strategy** is the rule you use to cut the pieces.

```text
Big document --> [chunk 1] [chunk 2] [chunk 3] ... --> one vector for each chunk --> Qdrant
```

He compares chunking to data structures in DSA. Nobody can give you a list saying "for these 100 problems use an array". You learn what each one does, then choose for the problem in front of you. So understand it, do not memorise it.

> **Extra (not in the video):** "one vector for the whole book" is not only a bad choice, it does not work with the model used in this course. `all-MiniLM-L6-v2` reads at most **256 tokens** (roughly 200 English words) and silently ignores the rest. I tested this: I embedded a 422-token text, then added "The man who did the crime was John." at the end and embedded it again. The two vectors were **identical**. The last sentence was never read, and there was no error. ([Model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2))

## Strategy 1: Fixed size

[[5:02]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=302s)

**Rule:** cut every N words (or characters), whatever is there.

His analogy is a fairground ride built for people who are 4 feet tall. A 6-foot person arrives, and the operator saws them at 4 feet so that they fit. No sane operator would do that, but fixed-size chunking does exactly this to sentences.

### The "John" example

[[6:02]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=362s)

The most important sentence in a mystery novel is:

> The man who did the crime was John.

The size limit happens to fall before the last word:

```text
Chunk 1: The man who did the crime was
Chunk 2: John.
```

The user asks, "Who did the crime?" Chunk 1 looks like a perfect match, so it goes to the LLM, but the name is not in it. Chunk 2 has the name, but "John." alone has nothing in common with the question, so it is never retrieved. The LLM cannot answer the most important question in the book.

I measured this with MiniLM, and he is right:

| Chunk | Similarity to "Who did the crime?" |
|---|---|
| The man who did the crime was | **0.89** |
| John. | **0.22** |
| The man who did the crime was John. | 0.71 |

The useless chunk even scores higher than the full sentence. A high similarity score does not mean the chunk contains the answer.

### Too small and too big

[[8:05]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=485s)

The second problem is choosing N. Why 50 and not 500?

| | What goes wrong |
|---|---|
| **Too small** (10 words) | A chunk holds no complete thought. It leaves you in suspense, like "The man who did the crime was" |
| **Too big** (5,000 words) | One chunk mixes ten ideas or plot twists, so the one you need is hard to find |

> **Correction:** He adds that a bigger chunk needs a bigger embedding array ([[9:06]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=546s)). The array size does not depend on your chunk. It is fixed by the model: MiniLM always gives 384 numbers, for 5 words or 200. The intuition behind his point is right, though: one fixed-size array cannot describe ten ideas well. The meaning gets **diluted**, and text beyond the model's limit is dropped.

> **Extra (not in the video): dilution, measured.** I put unrelated sentences about the house, the rain and the garden before the John sentence and compared each version with "Who did the crime?":
>
> | Unrelated text added | Similarity |
> |---|---|
> | none | 0.71 |
> | about 37 words | 0.50 |
> | about 74 words | 0.45 |
> | about 148 words | 0.36 |
>
> The answer is present every time, but it becomes harder to find.

## Strategy 2: Paragraph (separator-based)

[[9:06]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=546s)

**Rule:** cut where a paragraph ends. A **separator** is the character or characters you cut at. For paragraphs it is an empty line, written `\n\n` in code (`\n` means "new line").

**Why it is better:** writers keep one idea in one paragraph. Nobody starts a new paragraph between "was" and "John". So the meaning survives.

**How it fails:** paragraphs have no standard length. His example is Shakespeare, who may write one paragraph of 20 lines and the next of 2,000 lines because he writes as he likes. Then you are back to "too small" and "too big".

**Use it when** your paragraphs are all about the same, sensible size.

## Strategy 3: Recursive

[[12:07]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=727s)

**Rule:** keep a **list** of separators in order of preference, and a maximum size. Try the first separator. If a piece is still too big, cut that piece with the next separator, and so on.

```mermaid
flowchart TD
    A[Text] --> B[Cut at paragraph ends]
    B --> C{Piece within the max size?}
    C -- yes --> D[Keep it]
    C -- no --> E[Cut this piece with the next separator]
    E --> C
```

*Recursive* means the same step is repeated on the smaller pieces.

His example, with a maximum of about 500 lines: the 20-line paragraph is fine and stays whole. The 2,000-line paragraph is too big, so it is cut at a full stop. If a piece is still 1,000 lines, it looks for another place to cut, until the pieces are acceptable.

So recursive chunking is an improved version of paragraph chunking: it respects natural breaks **and** controls the size.

> **Extra (not in the video):** after cutting, LangChain's splitter also **joins** small neighbouring pieces again as long as they fit in the maximum size. Otherwise you would get hundreds of tiny chunks. Also, the size is a real upper limit: he says a piece of 510 is fine with a limit of 500, but the library would cut it.

### Chunking code

[[15:08]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=908s)

Documents are not always prose. For Python code:

```python
def check(a, b):
    c = a + b
    if c % 2 == 0:
        return "even"
    else:
        return "odd"
```

- **Fixed size** (say, every two lines) gives a chunk with only `c = a + b` and half an `if`. Nobody can understand that.
- **Paragraph**, for code, means one whole function. Good, until somebody writes a gigantic function.
- **Recursive** tries the start of a function (`def`) first, and looks for a smaller break, such as `if` or `else`, only when the function is too big.

LangChain has ready lists for programming languages:

```python
from langchain_text_splitters import Language, RecursiveCharacterTextSplitter

print(RecursiveCharacterTextSplitter.get_separators_for_language(Language.PYTHON))

python_splitter = RecursiveCharacterTextSplitter.from_language(
    Language.PYTHON, chunk_size=500, chunk_overlap=0
)
```

Real output:

```text
['\nclass ', '\ndef ', '\n\tdef ', '\n\n', '\n', ' ', '']
```

The real list uses classes, functions, empty lines and then lines. It has no `if` or `else`; he used those to explain the idea.

## Overlap

[[18:09]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=1089s)

Even recursive chunking sometimes cuts a sentence badly. **Overlap** means the end of one chunk is repeated at the start of the next one.

```text
Without overlap:   [The man who did the] [crime was John.]
With 3 words:      [The man who did the] [who did the crime was John.]
                                          ^^^^^^^^^^^ repeated
```

The second chunk now makes sense on its own. In my test, "who did the crime was John." scored 0.74 for "Who did the crime?", so it would be found, and it contains the name.

Overlap has a price: repeated text means more chunks to store, and sometimes the same sentence twice in the context. A common starting point is about 10% of the chunk size.

> **Note:** he presents overlap as a feature of recursive chunking. In LangChain every one of these splitters has `chunk_overlap`. It is most useful when cuts can fall inside a sentence.

## Strategy 4: Semantic

[[20:10]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=1210s)

*Semantic* means "about meaning". **Rule:** start a new chunk where the topic changes. There is no fixed size, and a tool does the work, not you.

His example is one paragraph from an Apple report:

> We launched iPhone 18 today. It has a 200 MP camera. Apple's revenue went up by 18%.

All three sentences sit together, so paragraph chunking keeps them as one. But the first two are about the phone and the last is about company finances. Semantic chunking makes two chunks.

> **Extra (not in the video): how does a tool notice the change?** It embeds each sentence and compares each one with the next. Where the similarity drops, it cuts. Here is the whole idea in a few lines:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

def semantic_chunks(sentences, threshold):
    """Start a new chunk when a sentence is not similar enough to the previous one."""
    vectors = model.encode(sentences, normalize_embeddings=True)
    chunks = [[sentences[0]]]
    for i in range(1, len(sentences)):
        similarity = float(vectors[i - 1] @ vectors[i])
        print(f"{similarity:.2f} between sentence {i} and {i + 1}")
        if similarity < threshold:
            chunks.append([])                        # meaning changed: new chunk
        chunks[-1].append(sentences[i])
    return [" ".join(c) for c in chunks]

report = [
    "Apple launched the iPhone 18 today.",
    "The phone has a 200 megapixel camera.",
    "Apple's revenue went up by 18 percent this quarter.",
    "Profit also grew compared with last year.",
]
for chunk in semantic_chunks(report, threshold=0.25):
    print("CHUNK:", chunk)
```

Real output:

```text
0.31 between sentence 1 and 2
0.15 between sentence 2 and 3
0.47 between sentence 3 and 4
CHUNK: Apple launched the iPhone 18 today. The phone has a 200 megapixel camera.
CHUNK: Apple's revenue went up by 18 percent this quarter. Profit also grew compared with last year.
```

I picked 0.25 after seeing the numbers. Choosing a threshold that works on a whole document is the hard part. It also costs more, because every sentence is embedded just to decide the cuts. LangChain offers a ready version, `SemanticChunker`, in the `langchain-experimental` package.

"Smarter" does not always mean "better". One study found that semantic chunking helped only sometimes and that the gains did not consistently justify the extra cost. ([Is Semantic Chunking Worth the Computational Cost?](https://arxiv.org/html/2410.13070v1))

## Which one is the best?

[[21:11]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=1271s)

**There is no best strategy.** He is firm about this, because it is an interview trap. It is like asking for the best data structure. There are more than four methods, and you can invent your own. If your data is ruined by cutting, do not cut it at all.

| Your data | A sensible first try |
|---|---|
| Already short, separate items (FAQs, six-line policies) | No chunking: one item, one vector |
| Every paragraph is similar in size | Paragraph |
| Articles, books, mixed text | Recursive |
| Source code | Recursive with the language's separators |
| Long text that changes topic without clear breaks | Semantic |
| Uniform text with no structure, or a quick test | Fixed size |

The first try is only a start. Measure it, change it, measure again. That is trial and error with numbers, and the numbers come from RAG evaluation in the next lesson.

## The LangChain code he shows

[[23:11]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=1391s)

Install: `uv add langchain-text-splitters`

Two classes cover the first three strategies:

| Class | Used for | Settings |
|---|---|---|
| `CharacterTextSplitter` | Fixed size and paragraph | one `separator`, `chunk_size`, `chunk_overlap` |
| `RecursiveCharacterTextSplitter` | Recursive | a list of separators (has a default), `chunk_size`, `chunk_overlap` |

`chunk_size` and `chunk_overlap` count **characters**, not words. A space counts too. In his overlap demo, `chunk_overlap=20` repeats about three words, because 20 characters is about three words.

> **Correction 1:** He says the paragraph splitter will cut a paragraph in the middle when it is longer than `chunk_size` ([[26:13]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=1573s)). It does not. `CharacterTextSplitter` only cuts at the separator you gave it. A long paragraph stays whole, and you get a warning. In the run below, a limit of 100 produced a chunk of 191 with the message `Created a chunk of size 191, which is longer than the specified 100`. This is exactly why the recursive splitter exists.

> **Correction 2:** He says the recursive splitter already knows about full stops and commas ([[24:11]](https://www.youtube.com/watch?v=bm_0jH5ve8U&t=1451s)). Its default list is only `["\n\n", "\n", " ", ""]`: paragraph, line, space, single character. It has no full stop or comma, so by default it can cut in the middle of a sentence. To cut at sentence ends, add that separator yourself, as in the example below. ([LangChain docs](https://docs.langchain.com/oss/python/integrations/splitters/recursive_text_splitter))

## Full example

This runs without any API key. It cuts the same story in four ways, then checks which chunk would be found for "Who did the crime?".

Install: `uv add langchain-text-splitters sentence-transformers`

```python
from langchain_text_splitters import CharacterTextSplitter, RecursiveCharacterTextSplitter
from sentence_transformers import SentenceTransformer

text = """The old house stood at the end of the lane. Rain hit the windows all night.

The detective ran upstairs. Everyone in the room was silent and the clock had stopped. On the table lay a blood stained letter that nobody wanted to touch. The man who did the crime was John.

Nobody spoke."""

splitters = {
    # Cut every 100 characters, no matter what is there
    "FIXED SIZE": CharacterTextSplitter(separator="", chunk_size=100, chunk_overlap=0),

    # Cut only where there is an empty line between paragraphs
    "PARAGRAPH": CharacterTextSplitter(separator="\n\n", chunk_size=100, chunk_overlap=0),

    # Try paragraphs, then lines, then spaces, then single characters
    "RECURSIVE (default)": RecursiveCharacterTextSplitter(chunk_size=100, chunk_overlap=20),

    # The same, but also told where sentences end
    "RECURSIVE (+ sentences)": RecursiveCharacterTextSplitter(
        chunk_size=100, chunk_overlap=20,
        separators=["\n\n", "\n", r"(?<=[.!?])\s+", " ", ""],
        is_separator_regex=True,
    ),
}

model = SentenceTransformer("all-MiniLM-L6-v2")
question = "Who did the crime?"
question_vector = model.encode(question, normalize_embeddings=True)

for name, splitter in splitters.items():
    chunks = splitter.split_text(text)
    scores = model.encode(chunks, normalize_embeddings=True) @ question_vector
    best = scores.argmax()
    print(f"\n{name}")
    for i, chunk in enumerate(chunks):
        mark = "<-- best match" if i == best else ""
        print(f"  {i + 1}. [{len(chunk):>3}] {scores[i]:.2f} {chunk!r} {mark}")
```

The separator `(?<=[.!?])\s+` is a small pattern meaning "the space after a full stop, exclamation mark or question mark".

Real output. The number in brackets is the length in characters, and the next number is the similarity to the question:

```text
Created a chunk of size 191, which is longer than the specified 100

FIXED SIZE
  1. [100] 0.38 'The old house stood at the end of the lane. Rain hit the windows all night.\n\nThe detective ran upsta' 
  2. [100] 0.37 'irs. Everyone in the room was silent and the clock had stopped. On the table lay a blood stained let' 
  3. [ 83] 0.59 'ter that nobody wanted to touch. The man who did the crime was John.\n\nNobody spoke.' <-- best match

PARAGRAPH
  1. [ 75] 0.17 'The old house stood at the end of the lane. Rain hit the windows all night.' 
  2. [191] 0.54 'The detective ran upstairs. Everyone in the room was silent and the clock had stopped. On the table lay a blood stained letter that nobody wanted to touch. The man who did the crime was John.' <-- best match
  3. [ 13] 0.17 'Nobody spoke.' 

RECURSIVE (default)
  1. [ 75] 0.17 'The old house stood at the end of the lane. Rain hit the windows all night.' 
  2. [ 99] 0.40 'The detective ran upstairs. Everyone in the room was silent and the clock had stopped. On the table' 
  3. [ 98] 0.60 'On the table lay a blood stained letter that nobody wanted to touch. The man who did the crime was' 
  4. [ 23] 0.74 'did the crime was John.' <-- best match
  5. [ 13] 0.17 'Nobody spoke.' 

RECURSIVE (+ sentences)
  1. [ 75] 0.17 'The old house stood at the end of the lane. Rain hit the windows all night.' 
  2. [ 86] 0.36 'The detective ran upstairs. Everyone in the room was silent and the clock had stopped.' 
  3. [ 68] 0.29 'On the table lay a blood stained letter that nobody wanted to touch.' 
  4. [ 35] 0.71 'The man who did the crime was John.' <-- best match
  5. [ 13] 0.17 'Nobody spoke.' 
```

What to notice:

- **Fixed size** cut two words in half: `upsta|irs` and `let|ter`. In his own demo it cut the word "windows".
- **Paragraph** ignored the limit of 100 for chunk 2 (Correction 1).
- **Recursive (default)** really did cut before "John" (chunk 3). Chunk 4 repeats "did the crime was", so the name can still be found. Small changes in settings move the cuts, so whether a key sentence survives is partly luck (see Practice 1).
- **Recursive with sentence ends** is the cleanest: every chunk is made of whole sentences.

## Extra (not in the video): choosing chunk size

**Think in tokens, not characters.** Models read tokens (Lesson 4), and their limits are in tokens. In English, 1 token is roughly 4 characters, so 500 tokens is about 2,000 characters. LangChain can count tokens for you:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

# Counts tokens exactly as the embedding model does
splitter = RecursiveCharacterTextSplitter.from_huggingface_tokenizer(
    model.tokenizer, chunk_size=200, chunk_overlap=20
)
```

**Check the limit of your embedding model first.** The video description suggests starting at 500 tokens with an overlap of 50. That is fine for models that accept long inputs, but MiniLM stops at 256 tokens, so half of each chunk would be ignored. With MiniLM, stay near 200.

**What one benchmark found.** Chroma tested chunkers on several document sets ([report](https://www.trychroma.com/research/evaluating-chunking)). *Recall* is how much of the needed text was found; *precision* is how much of the returned text was needed (both are explained in Lesson 16).

| Chunker (size / overlap, in tokens) | Recall | Precision |
|---|---|---|
| Recursive 200 / 0 | 88.1% | 7.0% |
| Recursive 400 / 0 | 89.5% | 3.6% |
| Recursive 800 / 400 | 85.4% | 1.5% |
| Their own semantic chunker, 400 | 91.3% | 4.5% |

Huge chunks with huge overlap did worst, and plain recursive chunking was close to the semantic one. Your data may behave differently, so test it.

**Two more strategies worth knowing** (the description mentions both):

- **Markdown-aware:** for docs and wikis, cut at headings and keep the heading as payload, for example `{"title": "HR Handbook", "section": "Leave"}`. LangChain has `MarkdownHeaderTextSplitter`.
- **Parent-child:** embed small chunks, because they match precisely, but send the bigger section they came from to the LLM, because it has the full context. This avoids choosing between small and big.

## Common mistakes

- Saying "recursive is the best" in an interview. Say "it depends on the data", then explain how you would choose and measure.
- Thinking `chunk_size=500` means 500 words or tokens. It means characters unless you say otherwise.
- Making chunks longer than the embedding model can read. There is no error; text just disappears.
- Ignoring the "longer than the specified" warning.
- Choosing a strategy without printing and reading twenty of your own chunks.
- Changing the chunk size but not re-embedding. Old chunks stay in Qdrant; rebuild the collection.

## Interview questions

**From the video**

**1. What is chunking and why is it needed?**
It is cutting a large document into pieces so that each piece has its own vector. One vector cannot describe a whole book, and the LLM should receive only the relevant parts. The quality of the chunks limits the quality of everything after them.

**2. What is the best chunking strategy?**
There is no single best one; it depends on the use case. I look at the structure of the data, start with something simple such as recursive, and compare options with a RAG evaluation.

**3. What is wrong with fixed-size chunking?**
It cuts without looking at the text, so sentences and even words are broken and the meaning is lost. The size is also an arbitrary guess. It can still be fine for uniform text or a quick baseline.

**4. How does recursive chunking work?**
It has an ordered list of separators and a maximum size. It cuts at the strongest separator first, such as paragraphs, and uses weaker ones only for pieces that are still too big.

**5. What is overlap and why use it?**
The end of one chunk is repeated at the start of the next, so an idea cut at the border is still complete in one of them. The cost is extra storage and some repeated text in the context.

**From the description and me**

**6. Should chunk size be in tokens or characters?**
Tokens, because model limits are in tokens. Characters are a quick estimate at about 4 per token in English, and the estimate is worse for Hindi and for code.

**7. What happens when chunks are too big? Too small?**
Too big: many topics are mixed, similarity scores drop, and text beyond the model's limit is lost. Too small: a chunk may match the question but not contain the answer.

**8. What is parent-child chunking?**
You search over small chunks but return the larger parent section to the LLM. You get precise matching and complete context together.

## Quick revision

| Strategy | Rule | Good | Bad |
|---|---|---|---|
| Fixed size | Cut every N characters | Simple, predictable size | Breaks words and sentences |
| Paragraph | Cut at empty lines | Keeps ideas whole | Sizes vary wildly |
| Recursive | Try separators in order until small enough | Natural breaks and controlled size | Can still cut a sentence |
| Semantic | Cut where the topic changes | Follows the meaning | Slower, threshold is hard to choose |

- Too small: no complete thought. Too big: too many thoughts.
- Overlap repeats the border text. Start near 10%.
- `chunk_size` in LangChain is in characters.
- MiniLM reads 256 tokens at most.
- No best strategy. Measure.

## Practice

1. In the full example, set `chunk_overlap=0` for the default recursive splitter. Is the John sentence whole now? (In my run it was, because the cuts moved.) Then try `chunk_size=80` and `120`, and see when it breaks.
2. His suggestion: change the paragraph separator to `"."`, then to `","`, and look at the chunks. Which is useful?
3. Take a page of your own notes and split it with sizes 200, 500 and 1,000. Read the chunks. Which size gives chunks that make sense alone?
4. Write your own splitter that cuts only at full stops, without LangChain.

## Sources and further reading

- [LangChain: Recursive text splitter](https://docs.langchain.com/oss/python/integrations/splitters/recursive_text_splitter)
- [Chroma: Evaluating chunking strategies for retrieval](https://www.trychroma.com/research/evaluating-chunking)
- [Is Semantic Chunking Worth the Computational Cost?](https://arxiv.org/html/2410.13070v1)
- [all-MiniLM-L6-v2 model card](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)

---

← [Previous: Lesson 14](14-multi-tenant-rag.md) | [Next: Lesson 16](16-rag-evaluation.md) →
