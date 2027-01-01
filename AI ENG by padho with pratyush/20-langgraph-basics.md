# Lesson 20: LangGraph basics (what it is and why it exists)

> **Video:** [The Easiest Video On LangGraph](https://www.youtube.com/watch?v=VlvVpDZuykA) · 19:23 · whiteboard lesson, no code of his own (the coding is in [Lesson 21](21-langgraph-implementation.md))

## In one minute

The agent from Lesson 18 had two tools, and plain Python was enough. A company system may have 20 steps that depend on each other, can fail, and sometimes go backwards. Written by hand, it becomes a tangle of `if-else`.

**LangGraph** is a Python library that lets you describe such a system as a **graph**. It has three parts. The **state** is a shared whiteboard, the **nodes** are the workers, and the **edges** say who works next. It adds no new AI ability. It gives you a tidy structure for the steps.

## What you will learn

- Why `if-else` code breaks down in larger agent systems
- What state, nodes and edges are
- How to turn a business process into a graph
- Why it is called "LangGraph"
- Why it was still worth building an agent without it first

## Recap: the small agent [[1:00]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=60s)

An agent is an LLM plus functions, which are called tools. In [Lesson 18](18-first-ai-agent.md) you had two: a calculator and a web search. The LLM read the question, chose one, and answered. "What is 10*21?" went to the calculator and "Who is Pratyush Narayan?" went to the search.

That worked because there were only two tools, and neither depended on the other.

## The problem: a purchase system [[3:01]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=181s)

Imagine you join a chip company. He uses Nvidia as the example. The company buys many things: RAM, semiconductors, machines. Today the process is manual:

1. An engineering team asks for a part.
2. A manager approves it.
3. The request goes to the shop.
4. The part is delivered.

You are asked to automate it with an agent. These are the tools you might need: [[5:03]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=303s)

| Step | What it does | What can go wrong |
|---|---|---|
| Review | The LLM checks whether the part is really needed ("why do you need a 3D printer?") | Not needed |
| Human approval | Emails a manager and waits for a yes or no | Rejected, or no reply |
| Database update | Records what is being bought | Database is down |
| Vendor request | Asks the shop if it has the part | Out of stock |
| Payment | Pays from the company account | Payment fails |
| Delivery | The part arrives | Part is faulty |

### Why this is harder than two tools [[6:03]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=363s)

- **The steps depend on each other.** You must not order a part before the review has passed.
- **Every step can fail,** and each failure needs a different reaction.
- **The flow can go backwards.** The manager says no, the engineering team sends more reasons, and the request returns to the manager. [[8:04]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=484s)
- **Steps can wait.** A human may take days, so you may need to ask again.

### What happens with plain `if-else` [[9:07]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=547s)

The code would start to look like this (pseudocode):

```
if review passed:
    if human approved:
        if database saved:
            if vendor has stock:
                if payment worked: deliver
                else: ...
            else: ...
        else: retry? how many times?
    elif no reply yet: ask again...
    else: email engineering, and if they send more data, go back to... where?
else: ...
```

The person who wrote it may understand it. Someone else cannot quickly answer a simple question such as "order 52 failed: was it the approval, the database, the vendor or the payment?"

This is the gap LangGraph fills.

## What is LangGraph? [[10:07]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=607s)

He describes it as a **management service**, or an orchestrator. To **orchestrate** means to decide who does what, and in which order, like the conductor of an orchestra. Technically it is a framework: a library that gives your code a ready-made structure.

Its own documentation calls it a "low-level orchestration framework and runtime for long-running, stateful agents".

It gives you three building blocks.

### 1. State: the shared whiteboard [[11:07]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=667s)

Picture an office where five people build one website. One does the front end, one the back end, one the database, one the payment gateway, and so on. A manager walks in and asks how the project is going.

If there is a big whiteboard on the wall, the answer is already there:

```
+------------- WHITEBOARD --------------+
| back end        : done                |
| payment gateway : done                |
| database        : ERROR               |
| front end       : button must be red, |
|                   currently green     |
+---------------------------------------+
```

Everyone writes their progress on it, and everyone can read it.

**State** is that whiteboard for your program. It holds the current situation: what the LLM said, what each tool returned, what passed and what failed. Every step can read it, and every step can update it.

For one purchase request, the state might be:

| Key | Value |
|---|---|
| item | RAM |
| review | pass |
| approval | pass |
| database | failed |

One look tells you where the request is stuck.

### 2. Nodes: the workers [[13:07]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=787s)

A **node** is one unit that does some work. If you know graphs from DSA (data structures and algorithms), it is the same word: a node, or vertex, is one of the circles.

His examples:

- `call_llm` calls the LLM
- `human_review` emails a person and collects the reply
- `make_payment` transfers the money
- the calculator and the web search from Lesson 18

> **Extra (not in the video):** Here he says every tool is its own node. That is one valid design, and it suits a fixed process like this purchase flow. For an agent that picks freely from many tools, it is common to have just **one** node that runs whichever tool the LLM asked for. LangGraph ships a ready-made one called `ToolNode`. Lesson 21 gives a more exact meaning: a node is a function that works on the state.

### 3. Edges: what happens next [[14:08]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=848s)

An **edge** is a line between two nodes. It answers one question: after this node finishes, which node runs?

- A plain edge always goes to the same place.
- A **conditional edge** depends on the result: on a pass go here, on a fail go there. (He draws these in this lesson and names them in the next one.)

## The purchase system as a graph [[15:08]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=908s)

His drawing, as text:

```mermaid
flowchart TD
    S([Start]) --> R[Review]
    R -->|pass| H[Human approval]
    R -->|fail| E[Email engineering team]
    H -->|pass| D[Database entry]
    H -->|fail| E
    D --> N([Next steps: vendor, payment, delivery])
```

The boxes do the work. The arrows decide what follows.

Earlier in the video [[6:03]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=363s) he sketches another version, where a *failed* review goes to a human and a *passed* review goes straight to the database. He says it depends on your use case. Both are fine. The point is that changing the plan means changing arrows, not rewriting nested `if-else`.

**Why the name?** "Graph" because your system becomes a graph of nodes and edges. You do not draw circles with a mouse, though. You still write code, and the graph is the way to think about it. [[16:09]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=969s)

**Why it helps when something fails.** If a request stops at human approval, you look at that one node. You do not need to read the whole program.

So to use LangGraph you answer three questions:

1. What information goes on the whiteboard? → **state**
2. Which workers do I need? → **nodes**
3. After each worker, who is next? → **edges**

## Why did we not use it in Lesson 18? [[17:09]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=1029s)

He did it on purpose. You should be able to build an agent without the library, so that you understand what the library does for you. A two-tool agent could also be written in LangGraph, but it is not necessary.

He also says LangGraph is not a separate technology you must fear. It is a way to structure work, and the code is mostly short lines such as "add a node" and "add an edge". [[18:11]](https://www.youtube.com/watch?v=VlvVpDZuykA&t=1091s)

> **Correction:** Near the end he says that when an LLM call fails or the structured output does not come back, LangGraph handles all of that for you. It gives you the *tools* to handle it, but you must switch them on and decide what they do. By default, if a node raises an error, the run stops with that error. You can add a retry rule to a node, or a conditional edge that leads to a repair step. Source: [LangGraph, fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance).

## LangGraph, LangChain and plain Python

> **Extra (not in the video):**
>
> | | Good for |
> |---|---|
> | Plain Python | One LLM call, or a small agent like Lesson 18 |
> | LangChain | Ready-made connections to models and tools, and ready-made agents |
> | LangGraph | Your own flow, with branches, loops, pauses and saved progress |
>
> They come from the same company, but LangGraph does not need LangChain. The documentation says so directly.
>
> Besides the structure, LangGraph offers features that are hard to build yourself:
>
> - **Persistence:** it can save the state after each step, so a run can continue after a crash.
> - **Human in the loop:** a node can pause with `interrupt()` and wait for a person's answer, even for days, if you save the state in a durable place. This is exactly the "human approval" step above.
> - **Streaming:** you can watch each step as it happens.

> **Extra (not in the video): is the purchase system really an "agent"?** LangGraph's documentation separates *workflows*, which have "predetermined code paths", from *agents*, which "define their own processes and tool usage". In the purchase flow *you* decide the order, and the LLM only judges one step, the review. By that definition it is a workflow with an LLM inside. For payments and approvals that is usually what you want, because nobody wants a model deciding to skip the approval. LangGraph supports both kinds.

## Example: the purchase graph in code

> **Extra (not in the video):** He shows no code in this lesson. If you prefer to see the idea first, here is his drawing in LangGraph. The nodes are simple stand-ins, so no API key is needed. Lesson 21 explains each line.

```bash
uv add langgraph
```

```python
from typing import TypedDict

from langgraph.graph import END, START, StateGraph


# ---------- STATE: the shared whiteboard ----------
class State(TypedDict):
    item: str
    review: str
    approval: str
    database: str
    log: str


# ---------- NODES: each one does a job and writes on the board ----------
# These are stand-ins. In a real system review() would call an LLM,
# human_approval() would wait for a person, and so on.
def review(state: State) -> dict:
    needed = state["item"] != "gold-plated chair"
    return {"review": "pass" if needed else "fail"}


def human_approval(state: State) -> dict:
    approved = state["item"] != "3D printer"
    return {"approval": "pass" if approved else "fail"}


def update_database(state: State) -> dict:
    return {"database": "saved"}


def email_engineering(state: State) -> dict:
    return {"log": f"Told engineering: request for {state['item']} was rejected"}


# ---------- ROUTERS: read the board, choose the next node ----------
def after_review(state: State) -> str:
    return state["review"]


def after_approval(state: State) -> str:
    return state["approval"]


# ---------- GRAPH ----------
builder = StateGraph(State)
builder.add_node("review", review)
builder.add_node("human_approval", human_approval)
builder.add_node("update_database", update_database)
builder.add_node("email_engineering", email_engineering)

builder.add_edge(START, "review")
builder.add_conditional_edges(
    "review", after_review, {"pass": "human_approval", "fail": "email_engineering"}
)
builder.add_conditional_edges(
    "human_approval", after_approval, {"pass": "update_database", "fail": "email_engineering"}
)
builder.add_edge("update_database", END)
builder.add_edge("email_engineering", END)
graph = builder.compile()

for item in ["RAM", "3D printer", "gold-plated chair"]:
    print(f"\nRequest: {item}")
    for step in graph.stream({"item": item}, stream_mode="updates"):
        print("  ", step)
```

Real output (LangGraph 1.3.6):

```
Request: RAM
   {'review': {'review': 'pass'}}
   {'human_approval': {'approval': 'pass'}}
   {'update_database': {'database': 'saved'}}

Request: 3D printer
   {'review': {'review': 'pass'}}
   {'human_approval': {'approval': 'fail'}}
   {'email_engineering': {'log': 'Told engineering: request for 3D printer was rejected'}}

Request: gold-plated chair
   {'review': {'review': 'fail'}}
   {'email_engineering': {'log': 'Told engineering: request for gold-plated chair was rejected'}}
```

Each line is one node writing on the whiteboard. You can see at once where each request ended: the 3D printer was stopped at human approval, and the chair was stopped at the review.

Now try a change. Suppose payment must follow the database update. You add one node and move one arrow:

```
builder.add_node("payment", payment)
builder.add_edge("update_database", "payment")   # was: END
builder.add_edge("payment", END)
```

The other nodes stay as they are.

### Adding a retry

> **Extra (not in the video):** His "what if the database fails?" case needs one argument. This test node fails twice on purpose:

```python
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import RetryPolicy


class State(TypedDict):
    database: str


attempts = 0


def update_database(state: State) -> dict:
    global attempts
    attempts += 1
    print("attempt", attempts)
    if attempts < 3:
        raise ConnectionError("database is down")
    return {"database": "saved"}


builder = StateGraph(State)
builder.add_node(
    "update_database",
    update_database,
    retry_policy=RetryPolicy(max_attempts=3, initial_interval=0.1),
)
builder.add_edge(START, "update_database")
builder.add_edge("update_database", END)
print(builder.compile().invoke({"database": "empty"}))
```

Real output:

```
attempt 1
attempt 2
attempt 3
{'database': 'saved'}
```

Be careful with payments. Retrying a database save is usually safe, but retrying a payment could charge twice, unless the payment service can recognise a repeated request.

## Common mistakes

- **Learning LangGraph before understanding a simple agent.** Build Lesson 18 first.
- **Using it for everything.** For one LLM call it only adds code.
- **Thinking it makes the LLM smarter.** It organises steps. A bad prompt stays bad.
- **Drawing only the happy path.** For each node, ask "what if this fails?" and add that arrow.
- **Loops with no end.** "Ask the manager again" needs a maximum number of tries, just like the iterations in Lesson 18.
- **Mixing up state and edges.** State is information. Edges are decisions about what runs next.

## Interview questions

He asks no formal interview questions here, but he builds the lesson on "what, why and how". The first two follow from that.

**1. What is LangGraph?**
A Python framework for building LLM systems as a graph. A shared state holds the data, nodes do the work and edges decide the order. It is useful when a system has branches, loops and steps that can fail.

**2. Why use it instead of `if-else`?**
With many dependent steps, nested conditions become hard to read and change. A graph keeps each step separate and makes the routes visible. When something fails, you can see at which node.

**3. Explain state, nodes and edges with an example.**
In a purchase system, the state holds the item, the review result and the approval result. Nodes are functions such as `review` and `make_payment`. Edges connect them, for example "if the review passes, go to human approval".

**4. What is a conditional edge?**
An edge whose destination is chosen while the program runs, based on the state. For example, a failed approval leads to an email, and a passed one leads to the database.

**5. Can you build agents without LangGraph?**
Yes. A loop, a list of messages and some functions are enough for a small agent. LangGraph becomes worthwhile when you need complex routing, saved progress, pauses for humans or easier debugging.

**6. What is the difference between a workflow and an agent?**
In a workflow the developer fixes the order of steps. In an agent the LLM chooses the next step while running. Many real systems mix the two: fixed steps for risky actions, and free choice for research.

## Quick revision

| Part | Analogy | Question it answers |
|---|---|---|
| State | Office whiteboard | What is the situation now? |
| Node | One worker in the office | Who does this job? |
| Edge | The arrow in a flowchart | Who is next? |
| Conditional edge | An arrow with a condition | Who is next, *if* this happened? |
| LangGraph | The office manager | How is it all organised? |

- The problem: many steps, each depending on others, each able to fail.
- Without structure: messy `if-else` that is hard to debug.
- LangGraph is a way to organise the work, not a new kind of AI.

## Practice

1. Draw a graph for ordering food: check the menu, take payment, cook, deliver. Add one failure arrow for every node.
2. For your drawing, list the keys you would put in the state.
3. Extend his purchase graph on paper with vendor and payment. Where should a failed payment go? How many retries would you allow?
4. Run the purchase example, then change it so that a *failed* review goes to human approval, as in his first sketch. Which line changes?

## Sources and further reading

- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph: workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents) (also covers `ToolNode`)
- [LangGraph: fault tolerance](https://docs.langchain.com/oss/python/langgraph/fault-tolerance)
- [LangGraph: interrupts (human in the loop)](https://docs.langchain.com/oss/python/langgraph/interrupts)

← Previous: [Lesson 19: ARC-AGI-3 and reading benchmarks](19-arc-agi-3-and-benchmarks.md) | Next: [Lesson 21: LangGraph implementation](21-langgraph-implementation.md) →
