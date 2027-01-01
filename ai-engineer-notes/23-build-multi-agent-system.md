# Lesson 23: Build a Multi-Agent System from Scratch

## In one minute

This lesson turns Lesson 22 into code, without LangGraph. First comes a single agent with two tools (web search and calculator). Then the same work is split into a manager LLM, a search LLM and a maths LLM, where each "LLM" is the same function called with a different system prompt and different tools. The manager writes every helper's answer in a notes file so that it knows what is done. Both versions answer the same question and their tokens are counted: in one test with a real model, the multi-agent version used about 20% more tokens.

## What you will learn

- How one agent function becomes three different agents
- How a manager "calls" another LLM
- Why the manager needs a notes file, and why every loop needs a limit
- When to use different models for different agents
- How to compare the token cost of two designs
- Problems that appear with a real model: rate limits, invalid tool calls, wasted searches

## The idea again: a content team

Imagine Meera, who publishes short maths lessons for school students. At first Meera works alone: teaching, editing and uploading. A mistake gets fixed on the spot, because everything is in one head. That is a **single agent**.

Now the work grows, and Meera's small company puts a manager on top of three people:

| Person | Only job |
|---|---|
| Teacher | record the lesson |
| Editor | join the clips, make the final video and thumbnail |
| Uploader | publish it on the company's website |

The manager gets the task "publish the fractions lesson today" and has to think about the **order**. Calling the uploader first is pointless because there is nothing to publish. The editor has nothing to edit. So: teacher → editor → uploader. If the editor finds a mistake, the manager sends the work back to the teacher and then to the editor again.

Notice two things, because both appear in the code:

- The manager cannot teach, edit or upload. Like a building contractor who doesn't lay bricks, the manager only assigns work.
- The teacher doesn't know when the lesson will be uploaded or what the thumbnail is. Each worker sees only their own task.

## From one agent to three

The single agent is one function with two tools. It chooses by itself:

- "Who was eliminated on Bigg Boss today?" → web search
- "What is 400 × 19?" → calculator
- "What does 100 g of gold cost today, and how much can I buy with ₹1 crore?" → **both**

### Worked example: gold

Say the search finds ₹1 lakh for 100 g (an invented price). ₹1 crore is 100 lakh, so:

```
1,00,00,000 ÷ 1,00,000 = 100 packs of 100 g = 10,000 g = 10 kg
```

The multi-agent version has three functions instead of one:

| Function | Tools | Job |
|---|---|---|
| `manager` | no search, no calculator | decide who works next |
| `ask_search` | web search only | find facts |
| `ask_maths` | calculator only | calculate |

The same question now runs like this, with a price of ₹2 lakh this time:

```mermaid
sequenceDiagram
    participant U as You
    participant M as Manager LLM
    participant S as Search LLM
    participant C as Maths LLM
    U->>M: Price of 100 g gold? How much for 1 crore?
    M->>S: Find today's price of 100 g of gold
    S-->>M: 2 lakh rupees
    Note over M: writes it in the notes
    M->>C: Budget 1,00,00,000. Price 2,00,000 per 100 g. How many grams?
    C-->>M: 5,000 g
    Note over M: writes it in the notes
    M-->>U: 2 lakh per 100 g, so you can buy 5,000 g (5 kg)
```

The search LLM never hears about the ₹1 crore. The maths LLM never learns that the numbers are about gold unless the manager says so. That is why the manager must put **every number** into the maths task.

## Do you need different models?

Does "different LLMs" mean one from Groq, one from ChatGPT and so on? It doesn't have to. An LLM client is like one open ChatGPT window, and you can open three windows of the same model. What differs is the **role**.

You *may* mix models when the jobs need different amounts of thinking:

| Job | Needs | Model choice |
|---|---|---|
| Deep research | strong reasoning | a strong, expensive model (such as Claude Opus) |
| Writing a simple email | little reasoning | a cheaper or free model |
| Manager | good decisions, because one bad decision ruins everything | you could give it the smartest model |

It depends on your problem. In this lesson all three use the same model.

## Should you build it?

The same rule as Lesson 22: if the single agent works well (around 85% correct), leave it. Measuring that is called **evaluation**, and it is [the next lesson](24-agent-evaluation.md). Wanting to build a team is not a reason to build one.

**Why tokens go up.** Alone, Meera doesn't have to explain the lesson to anyone. With a team, the lesson goes teacher → manager → editor → manager → uploader, with an explanation at each step. Then the uploader says the thumbnail is wrong and it goes round again. For an LLM, every explanation is tokens, and tokens are money.

Two tools never need a multi-agent system. Two hundred tools, with 50 of one kind, 70 of another and the rest of a third, might. There is no single right answer here. Software architecture means listing the possible approaches and choosing one for *your* problem.

> **Going deeper:** [Anthropic's guide](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them) says an agent starts to spend real attention on just understanding its tools at about 15–20 tools. It also suggests trying *tool search* (loading only the tools that fit the task) before adding agents.

## The plan

Before any code, write the specification in plain English. You can build from it yourself or give it to an AI coding tool such as Claude. This one is a complete design:

1. A single agent: one Groq model, two tools (Tavily search, Python calculator), one agent function, **at most five attempts**.
2. Convert it to multi-agent **without LangGraph**, so you can see how it works inside.
3. Use three functions: manager, search LLM (search tool only), maths LLM (calculator only).
4. Each role is set by its **system prompt**.
5. The manager keeps a **notes file** with the helpers' answers.
6. Count tokens in both systems and compare them on one fairly complex query that needs both tools more than once.

**Why a limit of five?** If the task is impossible, an agent without a limit keeps calling tools forever. At some point it must stop and say so.

**Why a notes file?** The manager of the content team has to remember what the teacher delivered and what went to the editor. An LLM remembers nothing between calls, so the program writes everything down and shows the notes to the manager each round. This is also one source of the extra tokens.

## How the code works

The complete program is in the [full example](#full-example) below. Three ideas matter.

**1. An agent is a function call with different arguments.** The agent loop is one function, `run_agent`. Both helpers reuse the single agent's loop (prompts shortened to names here):

```python
def ask_search(task):
    return run_agent("search", SEARCH_PROMPT, task, [SEARCH], {"web_search": web_search})

def ask_maths(task):
    return run_agent("maths", MATHS_PROMPT, task, [CALC], {"calculate": calculate})
```

The limit is real, not just a request in the prompt. The search LLM is never told that a calculator exists, and the code refuses a tool that isn't in its list.

**2. The manager's tools are the helpers.** The manager gets two tool descriptions, `ask_search(task)` and `ask_maths(task)`. When it "calls a tool", your program runs another whole agent and returns that agent's final answer.

**3. The manager's memory is `notes.md`.** In each round the program builds the manager's messages again from two things: the original question and the current notes. The manager never sees the raw search results, only the helper's short answer.

This is what the notes look like after a run (sample, shortened):

```text
Round 1: ask_search   Task: find the official heights of both buildings
                      Answer: Eiffel Tower 330 m, Burj Khalifa 828 m
Round 2: ask_maths    Task: what percentage is 330 of 828? how many 330s reach 828?
                      Answer: 39.86 % and 2.51 towers
```

Checking it: 330 ÷ 828 × 100 = 39.855…, which rounds to 39.86. And 828 ÷ 330 = 2.509…, which rounds to 2.51.

## What goes wrong with a real model

A scripted demo always works. With a real model you will probably meet these problems.

**Rate limit.** Groq's free tier allows 8,000 tokens per minute for `gpt-oss-120b`, plus daily limits (see the [rate-limit page](https://console.groq.com/docs/rate-limits)). If the question is too big, the program keeps stopping and waiting. The simplest fix is a smaller question.

> **Watch out:** The error shows the number **429**. That is the standard HTTP status code for "too many requests", not a waiting time in seconds. In code, `Groq(max_retries=10)` waits and tries again.

**The model calls tools it shouldn't.** Some programs make one last call when the attempts are used up and ask for a final answer **without** tools. `gpt-oss` sometimes still tries to call a tool there, and Groq rejects the request. You can catch `BadRequestError` and return the partial findings. The full example below avoids that last call: it stops and says that the limit was reached.

**Invalid tool calls.** The model sometimes invents a browser-style tool call, and Groq rejects it. A robust program catches the error, counts it as one used attempt and tries again. (The full example leaves this out to stay short.)

**Wasted searches.** The agent searches, searches again to check, then checks once more, and its five attempts are gone. One line in the prompt fixes this: *search each fact once, take the first reasonable number, don't verify it again.*

## A warning about letting AI write everything

Coding tools used to stop and ask for permission at each step. Now they write, run, find the bug and fix it without asking. This is dangerous for a learner: the less you are involved, the less you understand.

It is like watching someone else code a website. At the end there is a website, but you don't know which bugs appeared or how they were solved. You don't have to read every line, but keep watching what the tool does and why.

## The result

Single agent versus multi-agent on the Eiffel Tower question, in one test with a real model:

- the multi-agent version used **about 20% more tokens**, a difference of roughly 1,500;
- it made **almost twice as many LLM calls**.

From these two numbers the single agent must have used about 1,500 ÷ 0.20 = 7,500 tokens. This was a small task with only two tools.

> **Common misconception:** 20%, 30% or 40% more tokens in every single step makes your cost double. In fact percentages spread over separate steps don't add up like that. If every step costs 30% more, the whole bill is 30% more: 10 steps of ₹1 become 10 × ₹1.30 = ₹13, not ₹20. The cost is still a real concern, because larger teams can cost far more than double. Anthropic's figure is [3 to 10 times the tokens](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them).

> **Common misconception:** A single agent *always* uses fewer tokens. Usually it does. But a single agent re-sends all its old tool results on every call, so with many large results a team can use fewer. [Lesson 22](22-multi-agent-systems.md) has the arithmetic: 115,500 tokens against 69,000. Measure your own case.

> **Going deeper:** This comparison counts tokens but doesn't check which *answer* was better. A fair decision needs both. If the team costs 20% more but is right 95% of the time instead of 70%, it may be worth it.

## Full example

Everything is in one file. It has a demo mode that runs without API keys, and a safe calculator (explained below).

Setup for the real mode:

```bash
uv init multiagent && cd multiagent
uv add groq python-dotenv tavily-python
# .env must contain GROQ_API_KEY=... and TAVILY_API_KEY=...
uv run multi_agent.py --demo     # no keys needed
uv run multi_agent.py            # real LLM and real search
```

```python
# multi_agent.py
#   uv run multi_agent.py --demo   -> scripted fake LLM and fake search, no keys needed
#   uv run multi_agent.py          -> real Groq + Tavily (GROQ_API_KEY, TAVILY_API_KEY in .env)
import ast
import json
import operator
import os
import sys
from pathlib import Path

DEMO = "--demo" in sys.argv
MODEL = "openai/gpt-oss-120b"
MAX_TURNS = 5
NOTES = Path("notes.md")
QUESTION = (
    "Search the height in metres of the Eiffel Tower and of the Burj Khalifa. Then calculate "
    "(1) what percentage of the Burj Khalifa's height the Eiffel Tower is, and "
    "(2) how many Eiffel Towers stacked up would reach the Burj Khalifa's height."
)

# ---------------- 1. The two real tools ----------------
def web_search(query):
    if DEMO:
        return "Eiffel Tower: 330 metres" if "Eiffel" in query else "Burj Khalifa: 828 metres"
    from tavily import TavilyClient
    found = TavilyClient(api_key=os.environ["TAVILY_API_KEY"]).search(query, max_results=2)
    return "\n\n".join(f"{r['url']}\n{r['content'][:400]}" for r in found["results"])

OPS = {ast.Add: operator.add, ast.Sub: operator.sub, ast.Mult: operator.mul,
       ast.Div: operator.truediv, ast.USub: operator.neg}

def calculate(expression):
    """Arithmetic only. It walks the parsed expression, so no other code can run."""
    def value(node):
        if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
            return node.value
        if isinstance(node, ast.BinOp) and type(node.op) in OPS:
            return OPS[type(node.op)](value(node.left), value(node.right))
        if isinstance(node, ast.UnaryOp) and type(node.op) in OPS:
            return OPS[type(node.op)](value(node.operand))
        raise ValueError("only + - * / and numbers are allowed")
    try:
        return str(value(ast.parse(expression, mode="eval").body))
    except Exception as error:
        return f"Calculation failed: {error}"       # the LLM reads this and can try again

def tool_schema(name, description, arg):
    return {"type": "function", "function": {
        "name": name, "description": description,
        "parameters": {"type": "object", "properties": {arg: {"type": "string"}}, "required": [arg]}}}

SEARCH = tool_schema("web_search", "Search the web for a fact.", "query")
CALC = tool_schema("calculate", "Evaluate arithmetic such as (330 / 828) * 100.", "expression")

# ---------------- 2. One function that talks to the LLM ----------------
usage = {}          # label -> [number of calls, total tokens]

def call_llm(label, messages, tools):
    """Returns (text, [(call_id, tool_name, arguments), ...]) and records the token usage."""
    if DEMO:
        text, calls = fake_llm(messages, {t["function"]["name"] for t in tools})
        tokens = len(json.dumps([messages, tools, text, calls])) // 4      # rough estimate
    else:
        from dotenv import load_dotenv
        from groq import Groq
        load_dotenv()
        extra = {"tools": tools, "tool_choice": "auto"} if tools else {}
        reply = Groq(max_retries=10).chat.completions.create(model=MODEL, messages=messages, **extra)
        message = reply.choices[0].message
        text, tokens = message.content or "", reply.usage.total_tokens
        calls = [(c.id, c.function.name, json.loads(c.function.arguments))
                 for c in message.tool_calls or []]
    entry = usage.setdefault(label, [0, 0])
    entry[0] += 1
    entry[1] += tokens
    return text, calls

# ---------------- 3. The agent loop: used by the single agent AND by every helper ----------------
def run_agent(label, system_prompt, task, tools, functions):
    messages = [{"role": "system", "content": system_prompt}, {"role": "user", "content": task}]
    for _ in range(MAX_TURNS):
        text, calls = call_llm(label, messages, tools)
        if not calls:
            return text                              # no tool wanted: this is the final answer
        messages.append({"role": "assistant", "content": text, "tool_calls": [
            {"id": i, "type": "function", "function": {"name": n, "arguments": json.dumps(a)}}
            for i, n, a in calls]})
        for call_id, name, args in calls:
            result = functions[name](**args) if name in functions else f"You do not have '{name}'."
            print(f"   [{label}] {name}({args}) -> {result[:60]}")
            messages.append({"role": "tool", "tool_call_id": call_id, "content": result})
    return "Stopped: turn limit reached."

def single_agent(question):
    return run_agent("single", "You are a research assistant. Search each fact once. Use calculate "
                     "for all arithmetic. Finish with a short answer.",
                     question, [SEARCH, CALC], {"web_search": web_search, "calculate": calculate})

# ---------------- 4. The helpers: same loop, smaller tool box, different system prompt ----------------
def ask_search(task):
    return run_agent("search", "You are a search specialist. Search each fact once. Reply with the "
                     "facts only. Do no maths.", task, [SEARCH], {"web_search": web_search})

def ask_maths(task):
    return run_agent("maths", "You are a maths specialist. Use calculate for every step. Reply with "
                     "the results.", task, [CALC], {"calculate": calculate})

# ---------------- 5. The manager: its only "tools" are the helpers ----------------
HELPERS = {"ask_search": ask_search, "ask_maths": ask_maths}
HELPER_SCHEMAS = [
    tool_schema("ask_search", "Send a fact-finding task to the search specialist.", "task"),
    tool_schema("ask_maths", "Send a calculation, with every number included.", "task"),
]

def manager(question):
    NOTES.write_text("", encoding="utf-8")
    system = ("You are a manager. You never search or calculate yourself. Send clear, complete tasks "
              "to your helpers. A helper sees only the task you write, so put the numbers in it. "
              "When your notes contain everything, write the final answer.")
    for round_no in range(1, MAX_TURNS + 1):
        notes = NOTES.read_text(encoding="utf-8")    # the manager's whole memory is this file
        messages = [{"role": "system", "content": system},
                    {"role": "user", "content": f"Question: {question}\n\nYour notes:\n{notes}"}]
        text, calls = call_llm("manager", messages, HELPER_SCHEMAS)
        if not calls:
            return text
        for _, name, args in calls:
            print(f"[manager] round {round_no} -> {name}: {args['task']}")
            answer = HELPERS[name](args["task"]) if name in HELPERS else f"No helper '{name}'."
            with NOTES.open("a", encoding="utf-8") as f:
                f.write(f"## Round {round_no}: {name}\nTask: {args['task']}\nAnswer: {answer}\n\n")
    return "Stopped: round limit reached."

# ---------------- 6. Scripted stand-in for the LLM (demo mode only) ----------------
def fake_llm(messages, tools):
    last, seen = messages[-1], messages[-1]["content"]
    maths = [("c1", "calculate", {"expression": "330 / 828 * 100"}),
             ("c2", "calculate", {"expression": "828 / 330"})]
    search = [("s1", "web_search", {"query": "Eiffel Tower height in metres"}),
              ("s2", "web_search", {"query": "Burj Khalifa height in metres"})]
    final = "The Eiffel Tower is 39.86% of the Burj Khalifa's height; about 2.51 would reach its top."
    if "ask_search" in tools:                                        # acting as the manager
        if "ask_search" not in seen:
            return "", [("m1", "ask_search", {"task": "Find the heights in metres of the Eiffel "
                                              "Tower and the Burj Khalifa."})]
        if "ask_maths" not in seen:
            return "", [("m2", "ask_maths", {"task": "Calculate 330 / 828 * 100 and 828 / 330."})]
        return final, []
    if last["role"] == "user":                                       # first turn of any agent
        return "", search if "web_search" in tools else maths
    if tools == {"web_search", "calculate"} and "metres" in seen:    # single agent, second turn
        return "", maths
    return ("Eiffel Tower 330 m, Burj Khalifa 828 m" if "web_search" in tools
            and "calculate" not in tools else final), []

if __name__ == "__main__":
    print("=== SINGLE AGENT ===")
    print("ANSWER:", single_agent(QUESTION))
    print("\n=== MULTI AGENT ===")
    print("ANSWER:", manager(QUESTION))

    print("\n=== TOKENS ===" + (" (demo: estimated as characters / 4)" if DEMO else ""))
    for label, (calls, tokens) in usage.items():
        print(f"{label:<8} calls={calls}  tokens={tokens}")
    multi_calls = sum(c for label, (c, _) in usage.items() if label != "single")
    multi_tokens = sum(t for label, (_, t) in usage.items() if label != "single")
    print(f"single: {usage['single'][0]} calls, {usage['single'][1]} tokens")
    print(f"multi : {multi_calls} calls, {multi_tokens} tokens")
```

Output of `--demo` (really run). The fake LLM follows a script, so this shows how the messages flow, not how clever a model is:

```text
=== SINGLE AGENT ===
   [single] web_search({'query': 'Eiffel Tower height in metres'}) -> Eiffel Tower: 330 metres
   [single] web_search({'query': 'Burj Khalifa height in metres'}) -> Burj Khalifa: 828 metres
   [single] calculate({'expression': '330 / 828 * 100'}) -> 39.85507246376812
   [single] calculate({'expression': '828 / 330'}) -> 2.5090909090909093
ANSWER: The Eiffel Tower is 39.86% of the Burj Khalifa's height; about 2.51 would reach its top.

=== MULTI AGENT ===
[manager] round 1 -> ask_search: Find the heights in metres of the Eiffel Tower and the Burj Khalifa.
   [search] web_search({'query': 'Eiffel Tower height in metres'}) -> Eiffel Tower: 330 metres
   [search] web_search({'query': 'Burj Khalifa height in metres'}) -> Burj Khalifa: 828 metres
[manager] round 2 -> ask_maths: Calculate 330 / 828 * 100 and 828 / 330.
   [maths] calculate({'expression': '330 / 828 * 100'}) -> 39.85507246376812
   [maths] calculate({'expression': '828 / 330'}) -> 2.5090909090909093
ANSWER: The Eiffel Tower is 39.86% of the Burj Khalifa's height; about 2.51 would reach its top.

=== TOKENS === (demo: estimated as characters / 4)
single   calls=3  tokens=1082
manager  calls=3  tokens=949
search   calls=2  tokens=383
maths    calls=2  tokens=374
single: 3 calls, 1082 tokens
multi : 7 calls, 1706 tokens
```

The real mode of this file was not run against the live API, because it needs API keys. Your real numbers will be different each time.

**Where the extra calls come from.** The single agent needs 3 calls: search, calculate, answer. The team needs 7: the manager 3 (send, send, answer), search 2 (search, report) and maths 2 (calculate, report).

> **Going deeper: why the calculator does not use `eval`.** Many examples write the calculator with Python's `eval` and remove the built-in functions. That looks safe but isn't: an expression like `().__class__.__base__.__subclasses__()` still runs and reaches Python's internals. The text comes from an LLM, which may have read a harmful web page, so don't `eval` it. The version above accepts only numbers and `+ - * /`.

## Common mistakes

- **A helper task that isn't complete.** "Calculate the percentage" fails, because the maths LLM has never seen the heights. Write "Calculate 330 / 828 * 100".
- **No maximum number of turns**, for the manager *and* for each helper.
- **Giving the manager the real tools too.** It will start doing the work itself.
- **Sending raw search results to the manager.** You lose the benefit of a small context. Return short answers.
- **Testing with a huge question on a free tier.** Start small.
- **Comparing tokens only**, without checking whether the answers are right.
- **Accepting AI-written code without reading it.**

## Interview questions

**1. Does a multi-agent system need different LLM models?**
No. All agents can use the same client and the same model; what differs is the system prompt and the tools. You can mix models when one job needs strong reasoning and another is simple.

**2. What does the manager LLM do, and which tools does it have?**
It decides which helper to call, with what task, and when the work is finished. It has no search tool and no calculator. In code, its "tools" are the helper agents.

**3. Why does a multi-agent system use more tokens?**
Agents don't share memory, so every result must be written out and read again by someone else. There are also more LLM calls, and each call carries its own instructions. In the test in this lesson it was about 20% more tokens and almost twice the calls.

**4. Why do you set a maximum number of attempts?**
An agent with an impossible task would keep calling tools and spending money forever. A limit makes it stop and give its best answer or an honest failure.

**5. How does the manager remember what has been done?**
The LLM itself remembers nothing. The program saves each helper's answer in a notes file (or a state object) and puts those notes into the manager's prompt in every round.

**6. How would you make this faster?**
Run independent helpers at the same time, for example two searches with `asyncio.gather`. Tasks that depend on each other, like search and then calculate, must still run in order.

## Quick revision

- Agent = the same loop + a system prompt + a list of tools.
- The manager's tools are functions that run other agents.
- Helpers see only the task text, so put every number in it.
- Notes file = the manager's memory, rebuilt into the prompt each round.
- Put a limit on every loop.
- Test result: about 20% more tokens, almost twice the calls.
- HTTP 429 = too many requests: wait, retry, or make the job smaller.

## Practice

1. Run the demo. Then change the maths task to "Calculate the percentage" without numbers. With a real LLM, what would happen?
2. Add a third helper, `ask_writer`, that turns the notes into a two-line message. Count the calls before and after.
3. Use `openai/gpt-oss-20b` for the helpers and keep `gpt-oss-120b` for the manager. Are the answers still right?
4. Rebuild the manager as a LangGraph graph (see [Lesson 21](21-langgraph-implementation.md)). Which part of the code does the graph's state replace?

## Sources and further reading

- [Anthropic: Building multi-agent systems, when and how to use them](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them)
- [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (good advice on writing tasks for helpers)
- [Groq: models](https://console.groq.com/docs/models) and [rate limits](https://console.groq.com/docs/rate-limits)
- [Groq: tool calling](https://console.groq.com/docs/tool-use/local-tool-calling)

---
← Previous: [Lesson 22: Multi-agent systems](22-multi-agent-systems.md) | Next: [Lesson 24: Agent evaluation](24-agent-evaluation.md) →
