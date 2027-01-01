# Lesson 25: What is MCP (Model Context Protocol)?

> **Video:** [Best Explanation Of MCP On The Internet](https://www.youtube.com/watch?v=XstMQwKpxcA) · 12:31 · **Code:** none (the code comes in [Lesson 26](26-build-mcp-server.md))

## In one minute

An AI app such as Claude or ChatGPT needs thousands of outside tools: Gmail, Slack, GitHub, web search. Without a standard, the app's developers must write special code for each tool and fix it whenever the tool changes. **MCP (Model Context Protocol)** is a shared set of rules for this conversation. Each tool company puts its tools in an **MCP server**. Any AI app can ask that server "which tools do you have, and how do I call them?" and then call one. Anthropic released MCP in 2024, and other AI companies use it too.

## What you will learn

- The problem MCP solves, through a story about hiring helpers
- What a protocol is
- What an MCP server does, step by step
- Why an AI app keeps working when a tool changes
- **Extra:** host, client and server; transports; what the real messages look like

## The story: everyone speaks a different language

[[0:00]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=0s) Pratyush needs help at home.

1. He needs a **driver**. A company offers a very good one, but the driver speaks French. He learns French.
2. He needs a **cook**. [[1:00]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=60s) Another company's cook speaks Japanese. He learns Japanese.
3. He needs a **cleaner**. That one speaks German. He learns German.
4. [[2:00]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=120s) Then the cook's company replaces the cook with someone who speaks Chinese. Learn another language!

He is tired of this, and so are the companies. Then a wise person says: *everyone agree on one language, English*. The workers can keep their own languages, but all of them also learn English. Now he learns one language once and can work with anybody.

| In the story | In AI |
|---|---|
| Pratyush, who needs help | the AI app (Claude, ChatGPT, …) |
| Driver, cook, cleaner | tools (web search, Gmail, Slack, …) |
| French, Japanese, German | each tool's own API syntax |
| The cook is replaced and the language changes | a company changes its API |
| English | **MCP** |
| The wise person | **Anthropic**, which created MCP in 2024 |

[[3:02]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=182s) "That is all MCP is", he says. The rest is detail.

> **Extra (not in the video):** Anthropic introduced MCP in November 2024. In December 2025 it gave the project to the [Agentic AI Foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation), part of the Linux Foundation, co-founded with Block and OpenAI. So no single company owns it now. ChatGPT, Gemini and Microsoft Copilot support it.

## The problem in technical words

[[3:02]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=182s) In our own agents we wrote a Python function for each tool. For web search we had to learn Tavily's API: its function names, its arguments, its format. An **API** (application programming interface) is the way one program calls another.

[[4:05]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=245s) Switch from Tavily to another search company (the captions say "Bravo", probably Brave) and the syntax is different, so you write the function again. For one small project that is fine. Now imagine you build Claude. Two problems appear.

**Problem 1: too many tools.** Almost anything on the internet can be a tool: YouTube, Slack, Gmail, GitHub, Drive. If Claude's developers wrote one function for each, they would do nothing else, and the code would grow by lakhs of lines.

**Problem 2: tools change.** [[5:05]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=305s) Suppose Tavily's search takes three arguments today and two tomorrow. Tavily is free to do that. Claude's code still sends three, so the tool breaks, and Claude's developers must change the code and release a new version.

> **Correction:** He describes this as Tavily working in "Opus 5.5" and needing "Opus 5.6" after the change. Opus is a *model*, and the code that calls tools is not inside the model. It is in the **application** around it, such as the Claude website or the desktop app. The model only writes "call this tool with these arguments". So a broken tool needs an app update, not a new model. His point still holds: without a standard, the app's developers must fix it every time. Source: [MCP architecture](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture), where the AI *application* is the part that connects to servers.

### The numbers

*(Extra, not in the video.)* Say there are 5 AI apps and 100 tools.

| | Connections to build |
|---|---|
| Without MCP: every app writes code for every tool | 5 × 100 = **500** |
| With MCP: each app learns MCP once, each tool learns MCP once | 5 + 100 = **105** |

If one tool changes its API, then without MCP five apps must change their code. With MCP, one server changes.

## What is a protocol?

[[6:05]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=365s) A protocol is a set of **rules for how two sides deal with each other**, like the VIP protocol when the Prime Minister visits somewhere.

**The restaurant example.** [[8:10]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=490s) There are countless restaurants. Each has its own menu and its own dishes. Still, if you can order at KFC, you can order at Domino's without taking a course. The *way* of ordering is the same everywhere:

1. Ask for the menu.
2. Order the dish you want.
3. Pay and leave.

No restaurant makes you dance first and wash the dishes before you may order. If one did, people would stop going there. [[11:12]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=672s) It is the same with MCP. So many companies follow the rules that a tool which ignores them gets left out.

The menus differ. The protocol is the same.

## How MCP works

[[6:05]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=365s) The tool company puts its tools into an **MCP server**. Then:

```mermaid
sequenceDiagram
    participant A as AI app (Claude, ChatGPT, ...)
    participant S as Tavily's MCP server
    participant T as Tavily's own code
    A->>S: Which tools do you have?
    S-->>A: free search and premium search, and here is how to call each one
    Note over A: The LLM picks a tool and fills in the arguments
    A->>S: Call free search with these arguments
    S->>T: run it
    T-->>S: results
    S-->>A: results
```

[[7:08]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=428s) The same steps, next to the restaurant:

| Restaurant | MCP |
|---|---|
| Ask for the menu | "Which tools do you have?" |
| The menu lists dishes | The server returns tool names, descriptions and arguments |
| Order a dish | "Call this tool with these arguments" |
| The kitchen cooks | The server runs its own code |
| The food arrives | The result comes back |

[[8:10]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=490s) **When Tavily changes something**, for example a new tool or different arguments, it updates only its own MCP server. The next time Claude asks for the menu, it gets the new one. Claude's code doesn't change, and Tavily doesn't have to phone Anthropic first.

[[7:08]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=428s) Each user can also connect different servers. You may need Gmail, a friend needs Slack, and a third person needs Tavily.

> **Correction (two words that get mixed up):** At one point he says the set of rules "is called an MCP server". Keep them apart:
> - **MCP** is the set of rules (the language).
> - An **MCP server** is a *program* that follows those rules and offers tools.
>
> He also says to think of a server as a box, a computer that each company has. That is true for a company's remote server. But the official docs use "MCP server" for the [program, wherever it runs](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture). In Lesson 26 the server is a small Python file on your own laptop.

## Do you have to use MCP?

[[11:12]](https://www.youtube.com/watch?v=XstMQwKpxcA&t=672s) No. For a small project with two tools, writing the functions yourself is fine. MCP becomes useful as you grow: many tools, many apps, or tools you want to share with others.

| Write a normal function when… | Use MCP when… |
|---|---|
| only your own program uses the tool | several apps should use it (Claude, Cursor, your own agent) |
| you have two or three tools | you want tools that others already built |
| you are learning how agents work | another team or company maintains the tool |

*(The table is an extra.)*

## Extra (not in the video): the correct names for the parts

Interviewers like these words.

```
┌────────────── HOST: the AI app (Claude Desktop) ──────────────┐
│   LLM        MCP client 1          MCP client 2               │
└──────────────────┬─────────────────────┬──────────────────────┘
                   │                     │
            MCP server A           MCP server B
          (a file on your PC)     (Tavily, on the internet)
```

| Word | Meaning |
|---|---|
| **Host** | the AI application the user sees |
| **Client** | a small part inside the host that talks to **one** server |
| **Server** | the program that offers tools |

The video says "Claude asks the server". More exactly, the host's client asks, and the host shows the tool list to the LLM. The LLM never talks to the server directly.

**A server can offer three things:**

| Name | What it is | Example |
|---|---|---|
| Tools | functions the model can run | `search(query)` |
| Resources | data the app can read | a file, a database table description |
| Prompts | ready-made prompt templates | "Review this code" |

**Two ways to connect (transports):**

| Transport | Where the server runs | How it talks |
|---|---|---|
| **stdio** | on your computer, started by the host | through the program's standard input and output |
| **Streamable HTTP** | usually on the internet | through a URL |

Older tutorials mention a separate "SSE" transport. Claude Code's docs now call it [deprecated](https://code.claude.com/docs/en/mcp); use HTTP.

**Versions are dates.** The current version of the protocol is [2026-07-28](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning). Since that version, every request carries all the information it needs. Older tutorials show an `initialize` handshake at the start, which belongs to the earlier versions.

**What the messages look like.** MCP messages are JSON, in a format called JSON-RPC 2.0. "Ask for the menu" is the method `tools/list`, and "order" is `tools/call`. This is a real order to the server from Lesson 26, without the version information that is also sent:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": { "name": "pratyush", "arguments": { "a": 10, "b": 30 } }
}
```

You never write this by hand. The SDK (the ready-made library) does it.

> **Extra (not in the video): safety.** MCP makes connecting easy, not safe. A local server is a normal program that can [read whatever your user account can read](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security). Tool descriptions are also text that the model reads, so a bad server can hide instructions in them. Install only servers from publishers you can identify, and give each one the smallest access that works.

## Full example

This program proves the main point of the lesson: **the tool changes, the AI app's code does not.** It contains two versions of a search company's server and one "AI app" function that asks for the menu. It needs no API key.

```bash
uv init mcp-demo && cd mcp-demo
uv add "mcp[cli]"
uv run menu_demo.py
```

```python
# menu_demo.py
import asyncio

from mcp import Client
from mcp.server import MCPServer

# ---------- the tool company's side ----------
v1 = MCPServer("Search_Company")


@v1.tool()
def free_search(query: str, max_results: int, language: str) -> str:
    """Basic web search."""
    return f"[v1] {max_results} results for '{query}' in {language}"


v2 = MCPServer("Search_Company")       # months later: the syntax changed, a tool was added


@v2.tool()
def free_search(query: str, max_results: int) -> str:
    """Basic web search."""
    return f"[v2] {max_results} results for '{query}'"


@v2.tool()
def premium_search(query: str) -> str:
    """Deep web search for paid users."""
    return f"[v2] premium results for '{query}'"


# ---------- the AI app's side: this function NEVER changes ----------
async def ask_for_menu(server):
    async with Client(server) as client:
        for tool in (await client.list_tools()).tools:
            args = list(tool.input_schema["properties"])
            print(f"  {tool.name}({', '.join(args)}) - {tool.description}")


async def main():
    print("Menu on Monday:")
    await ask_for_menu(v1)
    print("Menu after the company's update:")
    await ask_for_menu(v2)


asyncio.run(main())
```

Output (really run, `mcp` 2.4.1):

```text
Menu on Monday:
  free_search(query, max_results, language) - Basic web search.
Menu after the company's update:
  free_search(query, max_results) - Basic web search.
  premium_search(query) - Deep web search for paid users.
```

`free_search` lost an argument and a new tool appeared. `ask_for_menu` printed the right menu both times without any change. An LLM that reads this menu would send the right arguments each time.

## Common mistakes

- **"MCP is a tool" or "MCP is an AI model."** It is a set of rules for connecting AI apps to tools.
- **"MCP only works with Claude."** Anthropic created it, but any AI app can support it.
- **"MCP replaces APIs."** The server usually still calls the company's normal API inside. MCP is the common front door.
- **"MCP replaces tool calling."** The LLM still chooses a tool and its arguments, as in [Lesson 18](18-first-ai-agent.md). MCP standardises where the tools come from and how they are run.
- **Using MCP for everything.** Two private functions don't need a protocol.
- **Connecting any server you find.** See the safety note.

## Interview questions

**1. What is MCP?** *(his)*
MCP stands for Model Context Protocol. It is an open standard for how AI applications discover and call outside tools. Anthropic created it in 2024. Each tool provider runs an MCP server, and any AI app that supports MCP can use it.

**2. Which problem does it solve?** *(his)*
Without it, every AI app needs its own code for every tool, and that code breaks when a tool's API changes. With MCP, the tool's owner describes the tools in one standard way, and all apps read that description.

**3. What happens when a company changes its tool?** *(his)*
It updates its own MCP server. The next time an AI app asks for the tool list, it gets the new names and arguments, so the app needs no new code.

**4. Explain host, client and server.** *(extra)*
The host is the AI application, such as Claude Desktop. Inside it, one client is created for each connection. The server is the program that offers tools, resources and prompts, either on the same computer or on the internet.

**5. How is MCP different from normal function calling?** *(extra)*
Function calling is how an LLM says "run this function with these arguments". MCP is how the app finds functions offered by others and runs them in a standard way. They work together: tools from an MCP server are shown to the LLM as callable functions.

**6. Which transports does MCP have?** *(extra)*
stdio for local servers, where the host starts the server as a child process, and Streamable HTTP for remote servers behind a URL. The older SSE transport is deprecated.

## Quick revision

- MCP = Model Context Protocol = one common language between AI apps and tools.
- Created by Anthropic in 2024; now under the Linux Foundation.
- Protocol = rules. Server = a program that follows the rules.
- Three steps: ask for the menu (`tools/list`), order (`tools/call`), get the result.
- The tool changes → only its server changes.
- 5 apps and 100 tools: 500 connections without MCP, 105 with it.
- Small project: normal functions are fine.

## Practice

1. Explain MCP to a friend in under a minute using only the restaurant example.
2. There are 8 AI apps and 250 tools. How many connections are needed without and with MCP? *(Answer: 2,000 and 258.)*
3. In `menu_demo.py`, add a third version where `free_search` is renamed to `basic_search`. What must change in `ask_for_menu`?
4. Look at [Tavily's MCP page](https://docs.tavily.com/documentation/mcp). Which tools are on its menu?

## Sources and further reading

- [What is MCP? (official introduction)](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro)
- [MCP architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)
- [MCP versioning](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning)
- [MCP: local server security](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security)
- [Anthropic: donating MCP to the Agentic AI Foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation)
- [Tavily's MCP server](https://docs.tavily.com/documentation/mcp)

---
← Previous: [Lesson 24: Agent evaluation](24-agent-evaluation.md) | Next: [Lesson 26: Build an MCP server](26-build-mcp-server.md) →
