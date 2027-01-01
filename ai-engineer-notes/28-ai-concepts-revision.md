# Lesson 28: AI concepts revision

## In one minute

This is a revision sheet for the main ideas in Lessons 1 to 27. An LLM predicts text, and everything else is built around that fact: prompts guide it, tools let it act, RAG gives it your documents, LangGraph organises it, MCP connects it to tools, and evals, traces and guardrails make it fit for real users. Each section gives the idea in a few lines and links to the full lesson.

## How to use this sheet

Cover the right column of the table, say your answer aloud, then check. If you cannot explain a row in two sentences, open that lesson.

| Topic | One-line answer | Full lesson |
|---|---|---|
| LLM | A model that predicts the next token | [02](02-first-llm-call.md) |
| Roles | system = rules, user = question, assistant = the model's earlier replies | [03](03-system-role-and-temperature.md) |
| Temperature | How random the answer may be | [03](03-system-role-and-temperature.md) |
| Token | A piece of text. About 3/4 of an English word | [04](04-tokens-explained.md) |
| JSON + Pydantic | Output that code can read and check | [05](05-json-and-pydantic.md) |
| Prompt engineering | Role, task, constraints, format, examples, fallback | [06](06-prompt-engineering.md) |
| Agent / ReAct | LLM + tools in a loop: reason, act, observe | [07](07-react-and-intro-to-agents.md), [18](18-first-ai-agent.md) |
| Streaming | Show the text while it is being written | [09](09-streaming.md) |
| RAG | Find the right documents, then answer from them | [10](10-what-is-rag.md), [12](12-first-rag-system.md) |
| RAG evaluation | Check knowledge, retrieval and answer separately | [16](16-rag-evaluation.md) |
| LangGraph | State, nodes, edges | [20](20-langgraph-basics.md), [21](21-langgraph-implementation.md) |
| MCP | One standard way to connect apps to tools | [25](25-what-is-mcp.md), [26](26-build-mcp-server.md) |
| Eval, observability, guardrails | Is it working? Where did it fail? What is forbidden? | [27](27-eval-observability-guardrails.md) |

```mermaid
flowchart LR
    P[Prompt and roles] --> L[LLM]
    D[Your documents: RAG] --> L
    L <--> T[Tools, often through MCP]
    L --> O[Text or JSON answer]
    G[Guardrails] -. limit .-> L
    G -. limit .-> T
    V[Evals and traces] -. check .-> O
```

## LLM basics

### What an LLM is

An LLM (Large Language Model) learns from a huge amount of text and then predicts what comes next. Asked "What is a dog?", it predicts that "A dog is an animal" is a likely continuation.

It is **not a truth machine**. It does not look up whether 2 + 2 is 4. It gives the likely answer. This is why it can be wrong with full confidence. See [why LLMs fail at maths](17-why-llms-fail-at-maths.md).

### Roles and memory

- **System:** who the model is and which rules last for the whole chat. Example: "act as a senior HR interviewer".
- **User:** the message you send.
- **Assistant:** the model's own earlier replies.

Suppose you ask "What is today's date?" and then "What happened on this day?". The second question only makes sense with the first. That earlier conversation is called **context**. The maximum amount that fits is the **context window**. For example, Claude Opus 5.6 has a window of 1 million tokens. Even so, a very long chat can make a model forget the beginning.

> **Common misconception:** The assistant role is how the model "remembers". In fact, the model remembers nothing between calls. **Your code** stores the chat and sends all of it again each time. The assistant role only labels which of those messages came from the model. ([Claude docs: context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows))

### Temperature

| Setting | Behaviour | Use it for |
|---|---|---|
| 0 | The most expected answer | Extracting data, classification, medicine |
| 1 to 2 | More surprising answers | Names, stories, ideas |

Example: a restaurant name at 0 might be "Singh Dhaba". At a high setting you may get something unusual, such as "Zomato". Use a low temperature wherever creativity is dangerous, as in medicine.

> **Going deeper:** Temperature 0 makes answers stable, but not perfectly identical every time, because of how servers group requests together. It also does not make an answer true.

### Tokens

The model does not read words. Text is cut into **tokens**, and each token becomes a number. In English, 1 token is about 3/4 of a word.

Worked example: 750 words ÷ 0.75 = about 1,000 tokens. Hindi can need more tokens for the same meaning, depending on the model. You pay for input and output tokens.

### JSON and Pydantic

If a human reads the answer, a paragraph is fine. If **code** reads it, ask for JSON:

```json
{"name": "Ananya", "occupation": "Software Engineer", "experience_years": 3}
```

Now the code reads `data["experience_years"]` instead of searching a paragraph. Pydantic checks that the fields exist and have the right type.

## Prompts, agents and streaming

### Prompt engineering

Explain the work as you would to a new colleague. The six parts from [Lesson 6](06-prompt-engineering.md) are role, task, constraints, output format, examples and fallback (what to do when it cannot answer).

- Weak: "Write a research paper."
- Better: say the topic, that it is for IEEE, the format, an example paper, and what to do when something is unclear.

> **Watch out:** Even a good prompt is not foolproof. It makes the answer much more reliable, but never guaranteed. [Lesson 29](29-eval-observability-guardrails-practical.md) makes this point too.

### Agents and ReAct

An LLM alone takes text in and gives text out. Give it **tools** (functions it may ask for) and it becomes an **agent** that can finish a task.

Example: "book a flight from Delhi to Bombay". The agent searches for the price, checks the bank balance, does the calculation, and then books and pays.

```text
Reason: I need the price        Act: search_flights("DEL", "BOM")    Observe: 4,500 rupees
Reason: can the user pay?       Act: get_balance()                   Observe: 2,000 rupees
Reason: not enough money        Answer: "You need 2,500 rupees more."
```

(The prices and the balance are made up.)

ReAct and agent do not mean the same thing. ReAct (reason + act) is the most common **pattern** for an agent. Also remember that the LLM never runs a tool. It asks for one, and your code runs it.

### Streaming

Streaming sends the answer piece by piece. The total time stays the same, but the user is not left waiting in front of an empty screen.

An airport story shows why this helps. Passengers at one airport complained about waiting 8 to 10 minutes for their bags, so the airport made the walk to the baggage belt longer. The bags took just as long, but the complaints stopped, because walking feels better than standing still.

> **Going deeper:** The story is usually told about Houston airport and was in a New York Times article. The details have never been confirmed, so use it as an illustration.

## RAG

### The idea

ChatGPT has not read your company's HR policy. **RAG** (Retrieval Augmented Generation) finds the right pages and gives them to the LLM together with the question.

```text
Once:             documents -> chunks -> embeddings (lists of numbers) -> vector database (Qdrant)
Every question:   question -> embedding -> top 3 similar chunks -> LLM reads them -> answer
```

Why not upload everything? A 20 GB knowledge base does not fit, and reading all of it for each question would be slow and expensive.

> **Common misconception:** RAG trains the model on your documents. In fact, RAG does **not** train the model. The model stays the same, and the text is added to the prompt when a question arrives. That is why you can update a document without any training. See [Lesson 10](10-what-is-rag.md).

More depth: [embeddings](11-embeddings.md), [Qdrant](13-qdrant-vector-database.md), [multi-tenant RAG](14-multi-tenant-rag.md), [chunking](15-chunking-strategies.md).

### RAG evaluation: three places it can fail

| Failure | Example | Where to fix it |
|---|---|---|
| 1. The knowledge is wrong | The document itself has an error | Correct the document |
| 2. Retrieval is wrong | Question on stomach pain, pages on headache | Chunks, embeddings, search |
| 3. The answer is wrong | The page says Combiflam, the LLM says Dolo | Prompt or model |

To find out which one it is, write a **golden dataset**: questions with the right source and the right answer. Run it, then check the three places in order.

## LangGraph, multi-agent and MCP

### LangGraph

One LLM with one tool is easy to code by hand. With many tools and decisions, the code becomes a mess. LangGraph gives it a shape:

- **State:** a shared whiteboard that every part can read and update
- **Nodes:** the steps
- **Edges:** which step comes next

You can build the same agent without LangGraph. It is a convenience, not a requirement.

> **Common misconception:** Every tool becomes a node. In fact, a node is any function: an LLM call, a check, or a step that runs tools. Often one node runs all the tools. ([LangGraph docs: Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api))

Two more LangGraph words are useful. A **checkpointer** saves the state, so a chat can continue later. **`interrupt()`** pauses the graph until a human approves. For several agents working together, see [Lesson 22](22-multi-agent-systems.md) and [Lesson 23](23-build-multi-agent-system.md).

### MCP

**The problem:** Claude uses a search tool from Tavily. Tavily changes its function from two parameters to three. Claude's built-in code breaks until the next release.

**The fix:** MCP (Model Context Protocol). The tool company runs an **MCP server**. The AI app asks that server "which tools do you have, and how do I call them?" each time. When the tool changes, only the server changes.

**Comparison:** Think of Zomato. If a restaurant raises the biryani price from ₹300 to ₹350, it updates Zomato. You read the new price there, and do not need to remember each restaurant's menu.

## Running AI safely

### Eval and observability

- **Eval:** is it right or not? For a cheapest-flight agent: was a flight booked, and was it the cheapest one? It tells you that India lost the match.
- **Observability:** every call, tool, cost, delay and error. It tells you which over lost the match.

Agents can give different results on the same task, so run each task several times (k times). **pass@k** = at least one of k tries passed. **pass^k** = all k tries passed. If one try passes 80% of the time and k = 3, then pass@3 = 1 − 0.2³ = 99.2% and pass^3 = 0.8³ = 51.2%. Real users need the second number. See [Lesson 24](24-agent-evaluation.md).

### Guardrails

An LLM is not deterministic, which means that the same question can get a different answer. And anyone can attack it just by typing.

The most important point is **access**. Suppose your LLM only reads resumes. Why would it have your UPI password? If it does, somebody can write "transfer ₹2,000" inside a resume, and the model may obey. Do not only tell it "no". Take the access away.

Guardrails also keep the bot on its job: Zomato's support bot should not write Python code. They are like steel beams on a highway. Cars still break through sometimes, so make the beams strong and do not promise that nothing will happen.

The resume attack has a name: **indirect prompt injection**, an instruction hidden in a file the model reads. Giving only the needed access is called **least privilege**. See [Lesson 31](31-ai-security-red-vs-blue.md).

## Common mistakes

- Saying "the LLM knows". It predicts.
- Saying "RAG trains the model". It adds text to the prompt.
- Saying "the LLM runs the tool". Your code runs it.
- Saying "temperature 0 means correct". It means less random.
- Saying "streaming is faster overall". It only *feels* faster.
- Saying "our guardrails make it 100% safe". Nobody can promise that.
- Reading only this revision sheet. It does not replace the full lessons.

## Interview questions

**1. Explain an LLM in two sentences.**
It is a model trained on a lot of text that predicts the next token again and again. It produces likely text, not checked facts, so it can be confidently wrong.

**2. How does a chatbot remember, if the LLM has no memory?**
The application stores the messages and sends them again with each new question. When the chat grows too long, older parts are cut or summarised.

**3. When do you use RAG, and why not train the model again?**
Use it when answers depend on private or changing documents. Training is slow and costly, while with RAG you only update the document. You can also show the source of an answer.

**4. Your RAG bot gives a wrong answer. What do you check?**
First whether the correct fact is in the documents. Then whether the search returned the right chunk. If both are fine, the LLM misread the text, so improve the prompt or the model.

**5. What is the difference between an LLM and an agent?**
An LLM turns input text into output text. An agent puts the LLM in a loop with tools, so it can take steps, see the results and continue until the task is done.

**6. Why MCP, if function calling already exists?**
Function calling lets a model ask for a tool inside one app. MCP is a shared standard for offering tools, so one server works with many apps and tool changes stay on the server.

**7. What is the difference between eval and observability?**
Eval gives a verdict on test cases. Observability records each step of a run, so you can find the cause. You need the first to know *that* it fails and the second to know *why*.

**8. How do you stop a resume bot from sending money?**
Never give it a payment tool. A prompt rule can be tricked, but a tool that does not exist cannot be called.

## Practice

1. Explain each row of the first table aloud in 30 seconds. Mark the weak ones and open those lessons.
2. Draw the RAG pipeline from memory, then compare it with the one above.
3. A single try passes 90% of the time. Calculate pass@3 and pass^3. (Answer: 99.9% and 72.9%.)
4. Write the three RAG failure points for a college FAQ bot, with one example for each.

## Sources and further reading

- [Claude docs: context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)
- [LangGraph docs: Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [Simon Willison on "Defeating nondeterminism in LLM inference"](https://simonwillison.net/2025/Sep/11/defeating-nondeterminism) (why temperature 0 can still vary)
- [Now I Know: the airport baggage story](https://nowiknow.com/cant-hardly-wait/)

← [Previous: Eval, observability and guardrails](27-eval-observability-guardrails.md) | [Next: Eval, observability and guardrails practical](29-eval-observability-guardrails-practical.md) →
