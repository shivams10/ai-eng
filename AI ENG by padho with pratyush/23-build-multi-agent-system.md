# Lesson 23: Build a Multi-Agent System from Scratch

> **Video:** [Build Multi-Agent Ai system From Scratch | Ai Engineer Series](https://www.youtube.com/watch?v=Uf71it2BKgQ) · 35:49 · **Code:** [week5/multiagent](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week5/multiagent)

## In one minute

This lesson turns Lesson 22 into code, without LangGraph. First comes a single agent with two tools (web search and calculator). Then the same work is split into a manager LLM, a search LLM and a maths LLM, where each "LLM" is the same function called with a different system prompt and different tools. The manager writes every helper's answer in a notes file so that it knows what is done. Both versions answer the same question and their tokens are counted: in the video the multi-agent version used about 20% more tokens.

## What you will learn

- How one `ask_llm` function becomes three different agents
- How a manager "calls" another LLM
- Why the manager needs a notes file, and why every loop needs a limit
- When to use different models for different agents
- How to compare the token cost of two designs
- Problems that appeared in the real run: rate limits, invalid tool calls, wasted searches

## The idea again: running a YouTube channel

[[0:00]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=0s) When he runs the channel alone, he teaches, edits and uploads. If he finds a mistake he fixes it himself. Everything is in one head. That is a **single agent**.

[[1:00]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=60s) Now put a manager on top of three people:

| Person | Only job |
|---|---|
| Teacher | record the lesson |
| Editor | join the clips, make the final video and thumbnail |
| Uploader | put it on YouTube |

The manager gets the task "upload the multi-agent video today" and has to think about the **order**. Calling the uploader first is pointless because there is no video. The editor has nothing to edit. So: teacher → editor → uploader. If the editor finds a mistake, the manager sends the work back to the teacher and then to the editor again.

Notice two things, because both appear in the code:

- The manager cannot teach, edit or upload. Like a building contractor who doesn't lay bricks, the manager only assigns work.
- The teacher doesn't know when the video will be uploaded or what the thumbnail is. Each worker sees only their own task.

## From one `ask_llm` to three

[[3:00]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=180s) The single agent from earlier lessons has one function, `ask_llm()`, with two tools. It chooses by itself:

- "Who was eliminated on Bigg Boss today?" → web search
- "What is 400 × 19?" → calculator
- "What does 100 g of gold cost today, and how much can I buy with ₹1 crore?" → **both**

### Worked example: gold

[[4:00]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=240s) Say the search finds ₹1 lakh for 100 g (his invented price). ₹1 crore is 100 lakh, so:

```
1,00,00,000 ÷ 1,00,000 = 100 packs of 100 g = 10,000 g = 10 kg
```

[[5:00]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=300s) The multi-agent version has three functions instead of one:

| Function | Tools | Job |
|---|---|---|
| `ask_manager_llm` | no search, no calculator | decide who works next |
| `ask_search_llm` | web search only | find facts |
| `ask_maths_llm` | calculator only | calculate |

[[7:01]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=421s) The same question now runs like this, with a price of ₹2 lakh this time:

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

## Do I need different models?

[[9:01]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=541s) Viewers asked whether "different LLMs" means one from Groq, one from ChatGPT and so on. It doesn't have to. An LLM client is like one open ChatGPT window, and you can open three windows of the same model. What differs is the **role**.

[[10:03]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=603s) You *may* mix models when the jobs need different amounts of thinking:

| Job | Needs | Model choice |
|---|---|---|
| Deep research | strong reasoning | a strong, expensive model (he says Opus) |
| Writing a simple email | little reasoning | a cheaper or free model |
| Manager | good decisions, because one bad decision ruins everything | he suggests you could give it the smartest model |

It depends on your problem. In this lesson all three use the same model.

## Should you build it?

[[12:05]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=725s) The same rule as Lesson 22: if the single agent works well (around 85% correct), leave it. Measuring that is called **evaluation**, and it is [the next lesson](24-agent-evaluation.md). Wanting to build a team is not a reason to build one.

**Why tokens go up.** [[13:07]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=787s) Alone, he doesn't have to tell anyone what he taught. With a team, the video goes teacher → manager → editor → manager → uploader, with an explanation at each step. Then the uploader says the thumbnail is wrong and it goes round again. For an LLM, every explanation is tokens, and tokens are money.

[[22:19]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1339s) He adds that two tools never need a multi-agent system. Two hundred tools, with 50 of one kind, 70 of another and the rest of a third, might. There is no single right answer here. Software architecture means listing the possible approaches and choosing one for *your* problem.

> **Extra (not in the video):** [Anthropic's guide](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them) says an agent starts to spend real attention on just understanding its tools at about 15–20 tools. It also suggests trying *tool search* (loading only the tools that fit the task) before adding agents.

## The plan he gives to Claude

[[15:07]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=907s) He writes the specification in English and lets Claude write the code. The specification is worth copying, because it is a complete design:

1. A single agent: one Groq model, two tools (Tavily search, Python calculator), one `ask_llm` function, **at most five attempts**.
2. Convert it to multi-agent **without LangGraph**, so you can see how it works inside.
3. Three functions: manager, search LLM (search tool only), maths LLM (calculator only).
4. Each role is set by its **system prompt**.
5. The manager keeps a **notes file** with the helpers' answers.
6. Count tokens in both systems and compare them on one fairly complex query that needs both tools more than once.

**Why a limit of five?** [[17:10]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1030s) If the task is impossible, an agent without a limit keeps calling tools forever. At some point it must stop and say so.

**Why a notes file?** [[19:13]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1153s) The manager has to remember what the teacher delivered and what went to the editor. An LLM remembers nothing between calls, so the program writes everything down and shows the notes to the manager each round. This is also one source of the extra tokens.

## How his code works

His folder has four Python files: `tools.py` (tools and token counter), `single_agent.py`, `multi_agent.py` and `main.py` (runs both and compares). Three ideas matter.

**1. An agent is a function call with different arguments.** [[27:27]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1647s) Both helpers reuse the single agent's loop:

```python
def ask_search_llm(task, tracker):
    return ask_llm(task, tracker, SEARCH_PROMPT, [SEARCH_TOOL], label="search_llm")


def ask_maths_llm(task, tracker):
    return ask_llm(task, tracker, MATHS_PROMPT, [CALC_TOOL], label="maths_llm")
```

The limit is real, not just a request in the prompt. The search LLM is never told that a calculator exists, and the code refuses a tool that isn't in its list.

**2. The manager's tools are the helpers.** The manager gets two tool descriptions, `ask_search_llm(task)` and `ask_maths_llm(task)`. When it "calls a tool", your program runs another whole agent and returns that agent's final answer.

**3. The manager's memory is `notes.md`.** In each round the program builds the manager's messages again from two things: the original question and the current notes. The manager never sees the raw search results, only the helper's short answer.

This is his notes file after a run, shortened:

```text
Round 1: ask_search_llm   Task: find the official heights of both buildings
                          Answer: Eiffel Tower 330 m, Burj Khalifa 828 m
Round 2: ask_maths_llm    Task: what percentage is 330 of 828? how many 330s reach 828?
                          Answer: 39.86 % and 2.51 towers
```

Checking it: 330 ÷ 828 × 100 = 39.855…, which rounds to 39.86. And 828 ÷ 330 = 2.509…, which rounds to 2.51.

## What went wrong in the live run

This is the most useful part of the video, because you will meet the same problems.

**Rate limit.** [[28:29]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1709s) Groq's free tier allows 8,000 tokens per minute for this model. The first test question was too big, so the program kept stopping and waiting. The fix was a smaller question. (Groq's [rate-limit page](https://console.groq.com/docs/rate-limits) still lists 8K tokens per minute for `gpt-oss-120b`, plus daily limits.)

> **Extra (not in the video):** He reads a message as "429 seconds". I can't see his screen, but **429** is the standard HTTP status code for "too many requests", and the comment in his code says the SDK should "retry on 429s". So it was probably the error code and not a waiting time. His fix in code is `Groq(max_retries=10)`, which waits and tries again.

**The model calls tools it shouldn't.** [[24:22]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1462s) Claude reports that the model tries to call tools even when none are passed.

> **Correction:** He explains this as the *manager* calling tools although it has none. The code in the repo shows something else. The manager does have tools (the two helpers). The problem was in the last step of `ask_llm`: after five attempts the program asks for a final answer **without** tools, and `gpt-oss` sometimes still tries to call one, which Groq rejects. The code handles this by catching `BadRequestError` and returning the partial findings. Source: the comments at the end of [`single_agent.py`](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/blob/main/week5/multiagent/single_agent.py).

**Invalid tool calls.** [[31:46]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1906s) The model sometimes invents a browser-style tool call, and Groq rejects it. The code counts that as one used attempt and tries again.

**Wasted searches.** [[32:50]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1970s) The agent searched, then searched again to check, then checked once more, and used up its five attempts. The fix was one line in the prompt: *search each fact once, take the first reasonable number, don't verify it again.*

## A warning about letting AI write everything

[[25:22]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=1522s) Coding tools used to stop and ask for permission at each step. Now they write, run, find the bug and fix it without asking. He calls this dangerous for a learner: the less you are involved, the less you understand.

[[33:50]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=2030s) He compares it to watching someone else code a website in a tutorial. At the end there is a website, but you don't know which bugs appeared or how they were solved. You don't have to read every line, but keep watching what the tool does and why.

## The result

[[34:50]](https://www.youtube.com/watch?v=Uf71it2BKgQ&t=2090s) Single agent versus multi-agent on the Eiffel Tower question:

- the multi-agent version used **about 20% more tokens**, a difference of roughly 1,500;
- it made **almost twice as many LLM calls**.

From these two numbers the single agent must have used about 1,500 ÷ 0.20 = 7,500 tokens. This was a small task with only two tools.

> **Correction:** He says that 20%, 30% or 40% more tokens in every single thing makes your cost double. Percentages spread over separate steps don't add up like that. If every step costs 30% more, the whole bill is 30% more: 10 steps of ₹1 become 10 × ₹1.30 = ₹13, not ₹20. The warning itself is right, because larger teams can cost far more than double. Anthropic's figure is [3 to 10 times the tokens](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them).

> **Correction:** He says a single agent will *always* use fewer tokens. Usually, yes. But a single agent re-sends all its old tool results on every call, so with many large results a team can use fewer. [Lesson 22](22-multi-agent-systems.md) has the arithmetic: 115,500 tokens against 69,000. Measure your own case.

> **Extra (not in the video):** The comparison counts tokens but doesn't check which *answer* was better. A fair decision needs both. If the team costs 20% more but is right 95% of the time instead of 70%, it may be worth it.

## Full example

One file, based on his four. Changes: there is a demo mode that runs without API keys, and the calculator is safer (explained below).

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

The real mode was not run for these notes because it needs API keys. Your real numbers will be different each time.

**Where the extra calls come from.** The single agent needs 3 calls: search, calculate, answer. The team needs 7: the manager 3 (send, send, answer), search 2 (search, report) and maths 2 (calculate, report).

> **Extra (not in the video): why the calculator changed.** His `calculate` uses Python's `eval` with the built-in functions removed. That looks safe but isn't: an expression like `().__class__.__base__.__subclasses__()` still runs and reaches Python's internals. The text comes from an LLM, which may have read a harmful web page, so don't `eval` it. The version above accepts only numbers and `+ - * /`.

## Common mistakes

- **A helper task that isn't complete.** "Calculate the percentage" fails, because the maths LLM has never seen the heights. Write "Calculate 330 / 828 * 100".
- **No maximum number of turns**, for the manager *and* for each helper.
- **Giving the manager the real tools too.** It will start doing the work itself.
- **Sending raw search results to the manager.** You lose the benefit of a small context. Return short answers.
- **Testing with a huge question on a free tier.** Start small.
- **Comparing tokens only**, without checking whether the answers are right.
- **Accepting AI-written code without reading it.**

## Interview questions

**1. Does a multi-agent system need different LLM models?** *(his)*
No. All agents can use the same client and the same model; what differs is the system prompt and the tools. You can mix models when one job needs strong reasoning and another is simple.

**2. What does the manager LLM do, and which tools does it have?** *(his)*
It decides which helper to call, with what task, and when the work is finished. It has no search tool and no calculator. In code, its "tools" are the helper agents.

**3. Why does a multi-agent system use more tokens?** *(his)*
Agents don't share memory, so every result must be written out and read again by someone else. There are also more LLM calls, and each call carries its own instructions. In his test it was about 20% more tokens and almost twice the calls.

**4. Why do you set a maximum number of attempts?** *(his)*
An agent with an impossible task would keep calling tools and spending money forever. A limit makes it stop and give its best answer or an honest failure.

**5. How does the manager remember what has been done?** *(extra)*
The LLM itself remembers nothing. The program saves each helper's answer in a notes file (or a state object) and puts those notes into the manager's prompt in every round.

**6. How would you make this faster?** *(extra)*
Run independent helpers at the same time, for example two searches with `asyncio.gather`. Tasks that depend on each other, like search and then calculate, must still run in order.

## Quick revision

- Agent = the same loop + a system prompt + a list of tools.
- The manager's tools are functions that run other agents.
- Helpers see only the task text, so put every number in it.
- Notes file = the manager's memory, rebuilt into the prompt each round.
- Put a limit on every loop.
- His result: about 20% more tokens, almost twice the calls.
- HTTP 429 = too many requests: wait, retry, or make the job smaller.

## Practice

1. Run the demo. Then change the maths task to "Calculate the percentage" without numbers. With a real LLM, what would happen?
2. Add a third helper, `ask_writer`, that turns the notes into a two-line message. Count the calls before and after.
3. Use `openai/gpt-oss-20b` for the helpers and keep `gpt-oss-120b` for the manager. Are the answers still right?
4. Rebuild the manager as a LangGraph graph (see [Lesson 21](21-langgraph-implementation.md)). Which part of the code does the graph's state replace?

## Sources and further reading

- [Course code: week5/multiagent](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week5/multiagent)
- [Anthropic: Building multi-agent systems, when and how to use them](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them)
- [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (good advice on writing tasks for helpers)
- [Groq: models](https://console.groq.com/docs/models) and [rate limits](https://console.groq.com/docs/rate-limits)
- [Groq: tool calling](https://console.groq.com/docs/tool-use/local-tool-calling)

---
← Previous: [Lesson 22: Multi-agent systems](22-multi-agent-systems.md) | Next: [Lesson 24: Agent evaluation](24-agent-evaluation.md) →
