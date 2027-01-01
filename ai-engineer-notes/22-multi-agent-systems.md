# Lesson 22: Multi-Agent Systems (one agent or many?)

> **Video:** [Intro To Multi-Agent Systems | AI Engineer in 8 Weeks Series](https://www.youtube.com/watch?v=F-Rz0EpBsfc) · 20:47 · **Code:** none (theory lesson; the code comes in [Lesson 23](23-build-multi-agent-system.md))

## In one minute

An AI agent is one LLM plus some tools. A **multi-agent system** splits the same work between several LLMs: each one gets only the tools for its own job, and a **director** LLM on top decides who works next. The result is the same; only the way the work is organised changes. The gain is that no single LLM has to hold everything in its memory. The price is more LLM calls, more tokens and more money. So always build a single agent first, and split it only when it really struggles.

## What you will learn

- What single-agent and multi-agent systems are, using one example for both
- What the director (also called manager, orchestrator or coordinator) does
- Why splitting helps: the context window
- Why splitting costs more: hand-overs
- A simple rule for deciding between the two

## Recap: what an agent is

[[0:00]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=0s) So far the course has covered LLM calls, RAG (giving the LLM your documents), agents, and LangGraph. The one line you need today:

```
agent = LLM + tools
```

- **LLM**: the language model. In this course it is called through Groq.
- **Tool**: a normal Python function the LLM may ask your program to run, such as a calculator or a web search.

## The example task: NVIDIA's share price

[[1:02]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=62s) Your company gives you a daily job with three parts:

1. **Search** for NVIDIA's share price. An LLM cannot answer this from memory, because the price changes all the time.
2. **Plot** the last 30 days as a graph.
3. **Email** the graph to your boss.

### Way 1: a single-agent system

[[2:04]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=124s) One LLM gets all three tools and uses whichever it needs, whenever it wants.

```
                 ┌─ Tool 1: web search (Tavily)
You ──► one LLM ─┼─ Tool 2: graph (Python, Matplotlib)
                 └─ Tool 3: email (connected to Gmail)
```

It searches, passes the numbers to the graph tool, then writes and sends the email. One LLM and three tools finish the whole job.

### Way 2: a multi-agent system

[[4:07]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=247s) Now use three LLMs, each with **one** tool, and a director above them.

```mermaid
flowchart TD
    U[You] --> D[Director LLM<br/>no search, graph or email tool]
    D -->|1. find the prices| A[LLM 1<br/>web search only]
    A -->|prices| D
    D -->|2. draw these prices| B[LLM 2<br/>graph tool only]
    B -->|graph| D
    D -->|3. email this graph| C[LLM 3<br/>Gmail only]
    C -->|sent| D
```

- Ask LLM 1 for a graph and it cannot make one. It only has search.
- Ask LLM 2 to send an email and it cannot. It only has the graph tool.
- Ask LLM 3 "Who is Pratyush Narayan?" and it cannot look it up. It only has Gmail.

"Three LLMs" does not have to mean three different models. It means three separate LLM clients, each with its own role and tools. They can all run the same model (Lesson 23 comes back to this).

### What the director does

[[6:10]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=370s) The director does none of the work itself. It:

1. asks LLM 1 for the prices and gets data back, for example 18 Sep = 100, 19 Sep = 120;
2. passes that data to LLM 2 and gets a graph back;
3. passes the graph to LLM 3 and asks it to write and send the email.

Director, manager, orchestrator and coordinator are four names for the same role.

> **Extra (not in the video):** "The director has no tools" means it has no *work* tools. In code, the helpers themselves are given to it as tools: `ask_search(task)` looks to the director like any other function. You will see this in Lesson 23.

## The real question: why split at all?

[[9:13]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=553s) Both ways do the same task, so before building a multi-agent system you must ask: *why do I need it?* His blunt answer is that usually you don't. It has one big advantage and one big disadvantage.

### The advantage: each LLM's context stays small

[[10:13]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=613s) Splitting makes sense when the tasks are **completely different** from each other. Searching, plotting and emailing have little in common.

The reason is the **context window**: the maximum amount of text (measured in tokens, which are small pieces of words) that an LLM can look at in one call.

**His office example.** [[11:13]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=673s) You hire one person and give them this day:

| Time | Work |
|---|---|
| 5:00 | open the gate (watchman) |
| 7:00 | make tea for everyone |
| 7:30 | sweep the office |
| 9:00 | sit down and write code |
| 14:00 | cook lunch |
| 17:00 | make a PPT about the code and present it |
| 18:00 | make tea again |
| 20:00 | close the gate and go home |

Sooner or later this person gets overloaded and mixes things up. An LLM with too many jobs has the same problem. He calls it **context overflow**: the context fills up and old things get forgotten. You may have seen it in a long ChatGPT conversation, which starts well and later forgets what you said at the beginning.

**The fix** [[14:14]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=854s) is to group similar work and give each group to a different person:

| Group | Work | Who |
|---|---|---|
| Kitchen | morning tea, lunch, evening tea | person 1 |
| Cleaning and gate | sweep, open and close the gate | person 2 |
| Office | code, PPT | person 3 |

That is the move from single-agent to multi-agent. You don't need one agent per task. You need one agent per **kind** of task.

> **Extra (not in the video): what "forgetting" really is.** Two different things happen.
>
> 1. *A hard limit.* An LLM has no memory between calls. The program sends the whole history again each time. When the history is longer than the context window, the program must drop or summarise the old part, or the API returns an error.
> 2. *Weaker attention, well before the limit.* The paper [Lost in the Middle](https://arxiv.org/abs/2307.03172) found that models use information at the start and end of a long input best, and miss things in the middle.
>
> Splitting helps with both, because each agent reads only its own part.

### The disadvantage: more calls, more tokens, more money

[[15:14]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=914s) In the single-agent system the search result stays in the same conversation, so the LLM can use it directly for the graph. Nobody has to explain anything to anybody.

In the multi-agent system every step needs a **hand-over**:

```
director → LLM 1 → full report back to the director → LLM 2 → graph back to the director → LLM 3
```

LLM 1 and LLM 2 are not connected. LLM 2 knows only what it is told. So each agent must write its result out in full, and those extra output tokens cost money.

**His website example.** [[17:16]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=1036s) If you build the back-end, front-end and database alone, you remember everything. If three people build them, the back-end person must explain their work, the front-end person must list every button, and the database person must describe every table. If someone explains badly, the system breaks.

Here is the same idea in numbers. An LLM call sends the whole history again, so the input tokens of a run add up like this:

```python
# tokens.py
def agent_input_tokens(base, result, steps):
    """Input tokens over a whole run. On every call the full history is sent again."""
    return sum(base + result * done for done in range(steps + 1))


# Small job: 2 tool calls, each result 300 tokens, 500 tokens of instructions
single = agent_input_tokens(500, 300, 2)
workers = 2 * agent_input_tokens(500, 300, 1)        # two workers, one tool call each
manager = agent_input_tokens(500, 150, 2)            # two short reports of 150 tokens
print("small job  single:", single, " multi:", workers + manager)

# Big job: 10 tool calls, each result 2000 tokens
single = agent_input_tokens(500, 2000, 10)
workers = 2 * agent_input_tokens(500, 2000, 5)       # two workers, five tool calls each
manager = agent_input_tokens(500, 500, 2)            # two reports of 500 tokens
print("big job    single:", single, " multi:", workers + manager)
```

Output (really run):

```text
small job  single: 2400  multi: 4550
big job    single: 115500  multi: 69000
```

How to read it. In the small job the single agent makes three calls of 500, 800 and 1,100 tokens, which is 2,400. The team needs almost twice as much (4,550 ÷ 2,400 ≈ 1.9), because each worker and the manager repeat their instructions.

> **Extra (not in the video):** The second line shows the other side. When one agent collects ten big results, it pays for the first result again on all ten later calls. Two agents with five results each can then be *cheaper*. These are made-up numbers for input tokens only, and real teams usually still cost more. Anthropic reports that multi-agent versions [typically use 3 to 10 times more tokens](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them) than a single agent for the same task.

## Should you build one? The rule

[[18:17]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=1097s) He gives this as the industry rule:

1. **Always build a single agent first**: one LLM plus all the tools. Multi-agent is never the first step.
2. **Measure it.** If it is right more than about 85% of the time, leave it alone.
3. If it is not good enough, because the context fills up or it makes mistakes midway, look for a **logical separation** in the work and give each part its own LLM.

[[20:19]](https://www.youtube.com/watch?v=F-Rz0EpBsfc&t=1219s) The old software rule applies: *if it works, don't touch it.*

```mermaid
flowchart TD
    A[New task] --> B[Build ONE agent with all tools]
    B --> C{Good enough<br/>when you measure it?}
    C -->|yes| D[Stop. Leave it alone.]
    C -->|no| E{Are the sub-tasks<br/>really different?}
    E -->|no| F[Improve the prompt, tools and model]
    F --> C
    E -->|yes| G[Split into agents and measure again]
```

> **Extra (not in the video): about the 85%.** Treat this number as a rule of thumb, not a fixed standard. 85% is excellent for a tool that suggests blog titles and terrible for one that sends payments. The idea behind it has support: a study of agent systems found that adding agents gives [smaller and smaller returns once the single agent is already good](https://arxiv.org/abs/2512.08296). In the same study, teams did 80.8% better than one agent on a finance task that splits into parts, and up to 70% *worse* on step-by-step planning.

## Extra (not in the video): patterns, communication and frameworks

The video's description lists these topics, but the video itself does not reach them. Here is the short version.

**Common shapes**

| Pattern | How it works | Good for |
|---|---|---|
| Orchestrator–worker | A director sends tasks to workers and collects the results (today's design) | Most cases |
| Sequential pipeline | A → B → C in a fixed order | Steps that never change. The NVIDIA task is one, so plain code could replace the director. |
| Hierarchical | Directors under a director | Very large jobs |
| Debate / critic | One agent writes, another looks for mistakes | Work where errors are expensive |

**How agents share information**

| Way | Meaning |
|---|---|
| Message passing | An agent returns text and the director forwards it |
| Shared state | Everyone reads and writes one common object or file (LangGraph's state works this way) |
| Hand-off | One agent passes the whole conversation to another, which takes over |

**Frameworks:** LangGraph, CrewAI and the OpenAI Agents SDK. The description also names AutoGen. Its [repository](https://github.com/microsoft/autogen) now says it is in maintenance mode and sends new users to Microsoft Agent Framework.

**When splitting is a good idea**, according to [Anthropic's guide](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them): one sub-task fills the context with things the others don't need; sub-tasks can run at the same time; or a specialist with fewer tools makes better choices. The guide suggests splitting by *the context each part needs*, not by job title.

## Full example

The NVIDIA team in plain Python. There is no LLM here: the director's decisions are written as fixed steps, so you can see the structure clearly. It needs no API key.

```python
# director.py
# ---- the three tools (fake data, so the program runs without any key) ----
def web_search(query):
    return {"18 Sep": 100, "19 Sep": 120, "20 Sep": 90}


def make_graph(prices):
    return "\n".join(f"{day} | {'#' * (p // 10)} {p}" for day, p in prices.items())


def send_email(to, body):
    return f"email sent to {to} ({len(body)} characters)"


# ---- an agent = a role + the ONLY tools it may use ----
class Agent:
    def __init__(self, name, tools):
        self.name = name
        self.tools = tools

    def use(self, tool_name, *args):
        if tool_name not in self.tools:
            return f"{self.name}: I do not have the tool '{tool_name}'"
        return self.tools[tool_name](*args)


search_agent = Agent("search_agent", {"web_search": web_search})
graph_agent = Agent("graph_agent", {"make_graph": make_graph})
email_agent = Agent("email_agent", {"send_email": send_email})


# ---- the director: no search, no graph, no email. It only delegates. ----
def director():
    prices = search_agent.use("web_search", "NVIDIA share price, last 3 days")
    print("1. search_agent returned:", prices)

    graph = graph_agent.use("make_graph", prices)          # hand-over no. 1
    print("2. graph_agent returned:\n" + graph)

    receipt = email_agent.use("send_email", "boss@example.com", graph)   # hand-over no. 2
    print("3. email_agent returned:", receipt)


director()
print("\nAsk the wrong agent:")
print(search_agent.use("make_graph", {}))
```

Output (really run):

```text
1. search_agent returned: {'18 Sep': 100, '19 Sep': 120, '20 Sep': 90}
2. graph_agent returned:
18 Sep | ########## 100
19 Sep | ############ 120
20 Sep | ######### 90
3. email_agent returned: email sent to boss@example.com (71 characters)

Ask the wrong agent:
search_agent: I do not have the tool 'make_graph'
```

`prices` and `graph` both travel through the director. Those are the hand-overs you pay for.

## Common mistakes

- **Starting with many agents because it sounds advanced.** Build one and measure it first.
- **One agent for every small step.** Group similar work, as in the office example.
- **Short hand-overs.** "Make the graph" is useless to an agent that never saw the prices. Send the data with the task.
- **Thinking you need several different models.** Different roles are enough.
- **Forgetting the cost.** More agents means more calls.
- **No limit on rounds.** Two agents can send work back and forth forever. Set a maximum.

## Interview questions

**1. What is the difference between a single-agent and a multi-agent system?** *(his)*
In a single-agent system one LLM has all the tools and makes every decision. In a multi-agent system the tools are divided between several LLMs, and a director LLM sends each task to the right one. The final result can be the same; only the organisation differs.

**2. Why would you use a multi-agent system?** *(his)*
When the sub-tasks are really different and one agent's context gets overloaded. Each agent then sees only what its own job needs, so it stays focused.

**3. What are the disadvantages?** *(his)*
More LLM calls, more output tokens and a higher bill, because agents must explain their results to each other. Every hand-over is also a chance to lose information.

**4. Should a new project start as multi-agent?** *(his)*
No. Build one agent with all the tools and measure it. If it performs well (his guide number is above 85%), keep it. Split only when you can name the problem that splitting will solve.

**5. What does the orchestrator do?** *(extra)*
It breaks the goal into tasks, picks the agent for each, passes along the needed data, and decides when the job is finished. It does no specialist work itself.

**6. Can a multi-agent system use fewer tokens than a single agent?** *(extra)*
Sometimes. A single agent re-sends its growing history on every call, so many large results become expensive. If each agent keeps its own large results and returns a short summary, the total can drop. In practice teams usually cost more, so measure it.

## Quick revision

| | Single agent | Multi-agent |
|---|---|---|
| LLM clients | 1 | several, plus a director |
| Tools | all in one place | divided by job |
| Context | fills up faster | stays small for each agent |
| LLM calls and cost | lower | usually higher |
| Hand-overs | none | many |
| Build it | **first** | only if the single agent struggles |

- agent = LLM + tools
- director = manager = orchestrator = coordinator
- Split by kind of work, not by every small step.

## Practice

1. Draw single-agent and multi-agent versions of this job: "Read 50 resumes, pick the best 5, and email them an interview slot." Which would you build first, and why?
2. In `tokens.py`, change the big job to 4 tool calls in total (2 per worker). Which design wins now?
3. Add a `translate_agent` to `director.py` that turns the email into Hindi (fake it with a fixed string). Count the hand-overs.
4. Write a clear task message from the director to the graph agent. Could someone who has seen nothing else do the work from it?

## Sources and further reading

- [Anthropic: Building multi-agent systems, when and how to use them](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them)
- [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Towards a Science of Scaling Agent Systems (arXiv 2512.08296)](https://arxiv.org/abs/2512.08296)
- [Lost in the Middle (arXiv 2307.03172)](https://arxiv.org/abs/2307.03172)
- [LangChain docs: multi-agent patterns](https://docs.langchain.com/oss/python/langchain/multi-agent)
- [AutoGen repository](https://github.com/microsoft/autogen)

---
← Previous: [Lesson 21: LangGraph implementation](21-langgraph-implementation.md) | Next: [Lesson 23: Build a multi-agent system](23-build-multi-agent-system.md) →
