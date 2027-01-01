# Lesson 21: LangGraph implementation (your first graph in code)

> **Video:** [LangGraph Implementation | AI Engineer Course](https://www.youtube.com/watch?v=ZvYU7OlLAAE) · 41:23 · his notebook for this lesson is not in the course repo

## In one minute

This is the "Hello World" of LangGraph. There is no LLM and no AI in it. You take a number, keep doubling it while it is below 100, then print it and stop.

A `while` loop could do this in three lines. The small problem is chosen so that you can concentrate on the LangGraph parts: a `State` class, node functions that read the state and return updates, a decision function, edges, `compile()` and `invoke()`. Once these make sense, replacing a node with an LLM call is a small step.

## What you will learn

- How to write a state with `TypedDict`
- What makes a function a node, and what does not
- How a node reads from and writes to the state
- Direct edges and conditional edges
- Entry point, `END`, `compile()` and `invoke()`
- How to avoid loops that never end

## First, what a framework is for [[0:00]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=0s)

A framework makes a long, messy job shorter. That is all LangGraph is. Nothing in AI engineering is *impossible* without it. If you are writing many `if-else` statements to control a flow, LangGraph makes that simpler.

## The problem [[1:00]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=60s)

> You get a number. While it is less than 100, double it. When it is 100 or more, stop and print it.

Starting with 5:

```
5 → 10 → 20 → 40 → 80 → 160 → stop, print 160
```

In plain Python:

```python
n = 5
while n < 100:
    n = n * 2
print(n)      # 160
```

## Think of a flowchart [[3:01]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=181s)

You may remember flowcharts from school: a circle for start, a box for a process, a diamond for a condition with "yes" and "no" arrows. LangGraph turns that kind of drawing into code.

```mermaid
flowchart TD
    S([Start]) --> D[double]
    D --> Q{number < 100?}
    Q -->|yes| D
    Q -->|no| F[finish: print]
    F --> E([End])
```

| Flowchart | LangGraph |
|---|---|
| The data being processed | State |
| Process box | Node |
| Arrow | Edge |
| Diamond | Decision function + conditional edge |

## The three parts, in more detail

### State: the whiteboard [[4:02]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=242s)

Five engineers build a website. Every morning at 10 the manager asks for an update, so they keep a whiteboard. One writes "database ready". Another writes "Paytm is integrated, PhonePe is not". The front-end developer writes "three pages done, two left". Everyone can read all of it.

What belongs on the board? **Whatever changes while the program runs.** In our problem only one thing changes: the number.

You cannot write "whiteboard" in Python, so the state is a dictionary with fixed keys: [[11:06]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=666s)

```python
from typing import TypedDict

class State(TypedDict):
    number: int
```

A `TypedDict` is a normal dictionary plus a note of which keys it has and what type each value should be. You can have as many keys as you need:

```python
from typing import TypedDict

class Person(TypedDict):
    name: str
    age: int
    address: str
    phone_number: str
```

He uses `int` for the phone number. A string is safer, because an `int` loses a leading zero and cannot hold `+91`.

> **Extra (not in the video):** `TypedDict` does **not** check the values while the program runs. I passed the text `"5"` instead of the number 5. `"5" * 2` in Python is `"55"`, and the program crashed only later with `TypeError: '<' not supported between instances of 'str' and 'int'`. If you need checking, LangGraph also accepts a Pydantic model as the state ([Lesson 05](05-json-and-pydantic.md)).

### Nodes: the engineers [[7:04]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=424s)

A node is a Python function that works on the data in the state.

Not every function is a node. In the same office, one person serves tea. That is real work, but they never write on the whiteboard. They are not a node, just a helper. In your program too, some functions are only helpers.

A node follows two rules: [[13:07]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=787s)

1. It **receives the whole state**.
2. It **returns a dictionary** with the keys it wants to change.

```python
def double(state: dict) -> dict:
    board_number = state["number"]     # read the board
    new_number = board_number * 2      # do the work
    return {"number": new_number}      # say what should change
```

The node does not edit the board itself. It hands back `{"number": 10}`, and **LangGraph** writes it on the board. [[15:08]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=908s)

```
 state {"number": 5}
        |
        v
   double(state)  ---returns--->  {"number": 10}
                                        |
              LangGraph updates the board
                                        v
                              state {"number": 10}
```

You return only what changed. If the state has name, age, address and phone number, and your node changes two of them, return those two. The others stay as they are. Do not return a key that is not in the state. His example: if the state has no "wife's name", a node cannot return one. Add it to the state first. [[24:13]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=1453s)

> **Extra (not in the video):** I tested what LangGraph 1.3.6 does when a node breaks these rules:
>
> | The node returns | Result |
> |---|---|
> | `{"number": 10}` | number is updated |
> | `{}` or `None` | no error, nothing changes |
> | a key that is not in the state | **no error, silently ignored** |
> | a string or a number | `InvalidUpdateError: Expected dict, got ...` |
>
> The third row is a nasty one. A typo such as `{"nubmer": 10}` gives no message; the value simply never changes. If your graph loops forever, check the key names first. The documentation still tells you to return a dict with keys from your state, so follow his rule.

**The second node, `finish`** [[16:08]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=968s), prints the number. It changes nothing, so he returns the same number again.

### The decision function: a helper, not a node [[19:08]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=1148s)

Someone must check whether the number is below 100. That is a small function that returns a **string**:

```python
def decision(state: dict) -> str:
    if state["number"] < 100:
        return "double"
    return "finish"
```

It reads the board and never changes it, like the person serving tea.

> **Extra (not in the video):** He says it is not a node because it returns no dictionary and does not change the board. That works as a rule of thumb, but notice that `finish` changes nothing either, and it *is* a node. The precise difference is how you register the function. You pass nodes to `add_node`, and a decision function to `add_conditional_edges`. The usual name for it is a **routing function**, or router. His later point is also right: it may return other values, such as yes/no or a number, as long as you map each value to a node. [[34:18]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=2058s)

### Edges: the connections [[9:05]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=545s)

| Type | Meaning | His office example |
|---|---|---|
| Direct edge | After A, always B | When the back end is done, the front end starts |
| Conditional edge | After A, ask a function, then B or C | If the back end is built, go to the front end. If it failed, call an expert, or Claude |

Our graph has one conditional edge (from `double`) and one direct edge (from `finish` to the end).

## Building the graph, line by line [[27:15]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=1635s)

**Create the builder.** Tell it what the state looks like. Note the capital G in `StateGraph`.

```python
from typing import TypedDict
from langgraph.graph import END, StateGraph

class State(TypedDict):
    number: int

builder = StateGraph(State)
```

**Add the nodes.** Two things each time: a node name, and the Python function.

```
builder.add_node("double", double)
builder.add_node("finish", finish)
```

The name can be anything, but keep it the same as the function's name. A node called "triple" that runs `double` would confuse everyone. Everywhere else, LangGraph knows the node by its **node name**, not by its function name. [[28:15]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=1695s)

**Choose where to start.**

```
builder.set_entry_point("double")
```

> **Extra (not in the video):** `builder.add_edge(START, "double")` does the same thing, with `START` imported from `langgraph.graph`. LangGraph's own code describes the two as equivalent, and the current documentation uses `START`, so you will see that form more often.

**Add the conditional edge.** [[29:16]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=1756s)

```
builder.add_conditional_edges(
    "double",                                  # 1. from which node?
    decision,                                  # 2. who decides?
    {"double": "double", "finish": "finish"},  # 3. answer -> node
)
```

Read the dictionary as: "if `decision` answers `"double"`, go to the node `double`. If it answers `"finish"`, go to the node `finish`." The left side is the function's answer and the right side is the node name. They look the same here only because the names match. With yes/no answers it would be `{"yes": "double", "no": "finish"}`.

The method is `add_conditional_edges`, plural. He first types `add_conditional_edge` and gets stuck on it. [[36:18]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=2178s)

**Add the last edge, compile and run.** [[31:17]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=1877s)

```
builder.add_edge("finish", END)
graph = builder.compile()
result = graph.invoke({"number": 5})
```

- `END` marks the end of the flowchart.
- `compile()` turns the plan into something you can run.
- `invoke()` runs it. You give it the starting values, because the whiteboard cannot be empty at the beginning. [[36:18]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=2178s)

## Full example

```bash
uv add langgraph
```

He says to install LangChain for this. You only need `langgraph`. In a notebook, use `!pip install langgraph`.

```python
from typing import TypedDict

from langgraph.graph import END, StateGraph


# 1. STATE: what is written on the whiteboard
class State(TypedDict):
    number: int


# 2. NODES: read the board, do work, return what should change
def double(state: State) -> dict:
    new_number = state["number"] * 2
    print("double:", new_number)
    return {"number": new_number}


def finish(state: State) -> dict:
    print("finish:", state["number"])
    return {"number": state["number"]}      # same value, so nothing changes


# 3. ROUTER: a helper, not a node. It only picks the next step.
def decision(state: State) -> str:
    if state["number"] < 100:
        return "double"
    return "finish"


# 4. BUILD THE GRAPH
builder = StateGraph(State)
builder.add_node("double", double)          # ("node name", python_function)
builder.add_node("finish", finish)

builder.set_entry_point("double")           # start here
builder.add_conditional_edges(
    "double",                               # from this node
    decision,                               # ask this function
    {"double": "double", "finish": "finish"},  # answer -> node name
)
builder.add_edge("finish", END)             # after finish, stop

graph = builder.compile()

# 5. RUN IT
if __name__ == "__main__":
    result = graph.invoke({"number": 5})
    print("final state:", result)
```

Real output (LangGraph 1.3.6):

```
double: 10
double: 20
double: 40
double: 80
double: 160
finish: 160
final state: {'number': 160}
```

### Following the whiteboard

| Step | Node | Board before | Board after | `decision` says |
|---|---|---|---|---|
| 1 | double | 5 | 10 | double |
| 2 | double | 10 | 20 | double |
| 3 | double | 20 | 40 | double |
| 4 | double | 40 | 80 | double |
| 5 | double | 80 | 160 | finish |
| 6 | finish | 160 | 160 | (goes to END) |

In the video his first successful run starts from 3, so the first printed number is 6. He then changes it to 5. [[39:32]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=2372s)

## Two bugs hiding in this small graph

> **Extra (not in the video):** Both are worth trying yourself.

### 1. Starting at 100 or more

The problem says to double only *while the number is less than 100*. But the graph enters at `double`, and the check comes afterwards. Real output when starting with 150:

```
double: 300
finish: 300
```

The correct answer is 150. His graph behaves like a `do-while` loop: act first, check later. To check first, make the **start** conditional as well. Replace the `set_entry_point` line with this:

```
from langgraph.graph import START

builder.add_conditional_edges(
    START, decision, {"double": "double", "finish": "finish"}
)
```

Now 150 prints `finish: 150`, and 5 still ends at 160.

### 2. A loop that never ends

Start with 0. Twice 0 is 0, which is always below 100, so `double` runs forever. Negative numbers have the same problem.

LangGraph has a safety stop called the **recursion limit**: the maximum number of steps in one run. In the current version the default is 10,007, which is far too many if each step is a paid LLM call. Set your own:

```
graph.invoke({"number": 0}, {"recursion_limit": 5})
```

After printing `double: 0` five times, it stops with:

```
GraphRecursionError: Recursion limit of 5 reached without hitting a stop condition.
```

This is the same idea as `max_iterations` in Lesson 18. A better fix is to handle the case in the graph, for example with an `attempts` counter in the state that the router checks.

## Two helpers for debugging

> **Extra (not in the video):**
>
> **See each step.** Use `stream` instead of `invoke`:
>
> ```
> for step in graph.stream({"number": 30}, stream_mode="updates"):
>     print(step)
> ```
>
> It prints what each node wrote on the board. Starting from 30, leaving out the nodes' own `print` lines:
>
> ```
> {'double': {'number': 60}}
> {'double': {'number': 120}}
> {'finish': {'number': 120}}
> ```
>
> **See the drawing.** `print(graph.get_graph().draw_mermaid())` prints your graph as Mermaid text. Paste it into [mermaid.live](https://mermaid.live) and compare it with the flowchart you had in mind.

## From numbers to an agent

> **Extra (not in the video):** Here is the calculator agent from Lesson 18 in the same shape. A stand-in function plays the LLM, so it runs without an API key.

```python
import operator
from typing import Annotated, TypedDict

from langgraph.graph import END, START, StateGraph


class State(TypedDict):
    question: str
    tool_request: str                        # "" means: no tool needed
    notes: Annotated[list[str], operator.add]  # new notes are ADDED to the list
    answer: str


def llm(state: State) -> dict:
    """Stand-in for a real LLM call, so this runs without an API key."""
    if not state["notes"]:
        return {"tool_request": "10*21"}
    return {"tool_request": "", "answer": f"The answer is {state['notes'][-1]}."}


def calculator(state: State) -> dict:
    left, right = state["tool_request"].split("*")
    return {"notes": [str(int(left) * int(right))]}


def next_step(state: State) -> str:
    return "calculator" if state["tool_request"] else END


builder = StateGraph(State)
builder.add_node("llm", llm)
builder.add_node("calculator", calculator)
builder.add_edge(START, "llm")
builder.add_conditional_edges("llm", next_step, ["calculator", END])
builder.add_edge("calculator", "llm")        # the loop: tool result goes back
agent = builder.compile()

for step in agent.stream({"question": "What is 10*21?", "notes": []}, stream_mode="updates"):
    print(step)
```

Real output:

```
{'llm': {'tool_request': '10*21'}}
{'calculator': {'notes': ['210']}}
{'llm': {'tool_request': '', 'answer': 'The answer is 210.'}}
```

It is the same pattern as the doubling graph: a node, a router and a loop.

| Doubling graph | Agent graph |
|---|---|
| `double` runs again and again | `llm` runs again and again |
| `decision` checks `number < 100` | `next_step` checks "did the LLM ask for a tool?" |
| `finish`, then `END` | answer, then `END` |

One line is new: `Annotated[list[str], operator.add]`. Normally a returned value **replaces** the old one. That is right for a number, but wrong for a history. This extra part, called a **reducer**, tells LangGraph to **add** the new items to the list. Because of that, a node that changes nothing should return `{}` here. Returning the old list, as `finish` does with its number, would add every item a second time.

To make it a real agent, replace the body of `llm` with a Groq call. His repo has a larger LangGraph project, a restaurant order agent, in [week4/restproject](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week4/restproject).

## Common mistakes

| Mistake | What you see | Fix |
|---|---|---|
| `add_conditional_edge` | `AttributeError: 'StateGraph' object has no attribute 'add_conditional_edge'` | `add_conditional_edges` |
| `Stategraph` or `stateGraph` | `ImportError` | `StateGraph` |
| Typo in `TypedDict` | `ImportError` (this happens in the video) | `from typing import TypedDict` |
| Node returns a plain value | `InvalidUpdateError: Expected dict, got 5` | Return `{"number": 5}` |
| Typo in a returned key | No error, the value never changes | Check the keys against `State` |
| No entry point | `ValueError: Graph must have an entrypoint...` | `set_entry_point` or an edge from `START` |
| Edge to a name that does not exist | `ValueError: Found edge ending at unknown node ...` | Use the node name, not the function name |
| Calling `builder.invoke` | `AttributeError` | Compile first, then `graph.invoke` |
| Starting without a needed value | `KeyError: 'number'` | Pass it in `invoke({...})` |

He also fights with Google Colab for a good part of the video: shortcuts and autocomplete do not respond, and a cell hangs. He keeps this in because it happens to everyone, and recommends running the code on your own laptop. [[40:33]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=2433s) None of it is a LangGraph problem.

## Interview questions

The video has no interview section. These cover what it teaches.

**1. What does a LangGraph node receive and return?**
It receives the current state and returns a dictionary with only the keys it wants to change. LangGraph applies the update. The node does not need to return the full state.

**2. What is the difference between `add_edge` and `add_conditional_edges`?**
`add_edge` always goes from one node to another fixed node. `add_conditional_edges` calls a routing function while the graph runs, and uses its answer to pick the next node. You can pass a dictionary that maps answers to node names.

**3. Is a routing function a node?**
No. It is attached to an edge, reads the state and returns where to go. It does not update the state.

**4. Why must you call `compile()`?**
The builder is only a plan. `compile()` checks it, for example for a missing entry point or an edge to an unknown node, and returns an object you can run with `invoke` or `stream`.

**5. How do you stop a graph from looping forever?**
Make sure the exit condition can really be reached, and keep a counter in the state for retries. As a last protection, set `recursion_limit`, which raises `GraphRecursionError`.

**6. What is a reducer?**
A rule for combining a node's update with the existing value of a key. Without one, the new value replaces the old. With `operator.add` on a list, new items are added, which is useful for message history.

## Quick revision

| Code | Meaning |
|---|---|
| `class State(TypedDict)` | What is on the whiteboard |
| `def node(state) -> dict` | Read the state, return the changes |
| `def router(state) -> str` | Read the state, return where to go |
| `StateGraph(State)` | Start a plan |
| `add_node("name", function)` | Add a worker |
| `set_entry_point("name")` | Where to start, same as an edge from `START` |
| `add_edge("a", "b")` | Always a, then b |
| `add_conditional_edges("a", router, {...})` | After a, ask the router |
| `add_edge("z", END)` | Where to stop |
| `compile()` | Plan → runnable graph |
| `invoke({...})` | Run with starting values |

Order to write it in: **state → nodes → router → builder → add nodes → entry point → edges → compile → invoke.**

## Practice

His advice is to try small programs with no AI: different nodes, different updates, direct and conditional edges, and to watch what changes on the board. [[40:33]](https://www.youtube.com/watch?v=ZvYU7OlLAAE&t=2433s) Some ideas:

1. Add `steps: int` to the state and make `double` count how many times it ran. For a start of 5 the answer should be 5.
2. Fix the "starting with 150" bug, then test with 5, 100 and 150.
3. Build a graph that takes a number and goes to an `even` node or an `odd` node. Each one prints a message, and both lead to `END`.
4. Collatz: if the number is even, halve it; if it is odd, multiply by 3 and add 1; stop at 1. Starting from 6 you should get 3, 10, 5, 16, 8, 4, 2, 1.

## Sources and further reading

- [LangGraph: Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) (state, reducers, nodes, edges, recursion limit)
- [LangGraph error: invalid node return value](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_GRAPH_NODE_RETURN_VALUE)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [His LangGraph project: week4/restproject](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week4/restproject)

← Previous: [Lesson 20: LangGraph basics](20-langgraph-basics.md) | Next: [Lesson 22: Multi-agent systems](22-multi-agent-systems.md) →
