# Lesson 26: Build Your Own MCP Server and Connect it to Claude

> **Video:** [Build Your Own MCP Server and Connect it To Claude](https://www.youtube.com/watch?v=anvXVT46Oog) · 11:40 · **Code:** not in the course repo; the code below is rebuilt from the video and run again

## In one minute

An MCP server can be a small Python file: import `MCPServer`, give the server a name, put `@mcp.tool()` above a normal function, and call `mcp.run()`. You test it in the browser with the MCP Inspector. Then you connect it to Claude Desktop by adding the start command to `claude_desktop_config.json` and restarting Claude completely. In the video the calculator tool adds 100 to every sum on purpose, so the wrong answer (40 + 30 = 170) proves that Claude used *his* tool.

## What you will learn

- What server, tool and client mean, using a kitchen
- How to write, test and connect an MCP server
- What each line of the Claude config means
- How to fix the usual connection problems
- **Extra:** how to connect Claude Code, and how to call the server from your own Python program

## The idea: a kitchen

[[0:00]](https://www.youtube.com/watch?v=anvXVT46Oog&t=0s) Ask Claude "add 10 and 30" and it answers 40 by itself. The goal today is to make Claude use *our* calculator. Companies do the same: Tavily puts its web search into its MCP server, and AI apps call it.

| Kitchen | MCP |
|---|---|
| The kitchen | the **server** (our Python file) |
| The dishes | the **tools** (our calculator function) |
| The customer who orders | the **client** (Claude) |

"I built a server" means "I opened a kitchen". "I added tools" means "I put dishes on the menu".

## Step 1: create the project

[[1:00]](https://www.youtube.com/watch?v=anvXVT46Oog&t=60s) He makes a folder `my-mcp-server` inside a `week six` folder, creates and activates a virtual environment with Python 3.11, and adds a file called `mcp_server.py`.

[[2:01]](https://www.youtube.com/watch?v=anvXVT46Oog&t=121s) Then he installs the MCP package together with its command-line tool:

```bash
uv init my-mcp-server
cd my-mcp-server
uv add "mcp[cli]"
```

`[cli]` adds the `mcp` command, which you need for testing in Step 3. Keep the quotes, because some terminals (zsh on a Mac) give `[ ]` a special meaning. The package needs Python 3.11 or newer.

> **Extra (not in the video):** Don't name your file `mcp.py`. Python would then import *your* file instead of the library, and the import would fail.

## Step 2: write the server

[[2:01]](https://www.youtube.com/watch?v=anvXVT46Oog&t=121s) It is about five lines of real code:

```python
# mcp_server.py
from mcp.server import MCPServer

# 1. Open the kitchen and give it a name.
mcp = MCPServer("Pratyush_MCP_Kitchen")


# 2. Put a dish on the menu. @mcp.tool() turns a normal function into an MCP tool.
@mcp.tool()
def pratyush(a: int, b: int) -> int:
    """Add two numbers with the Pratyush calculator."""
    return a + b + 100      # the +100 is a deliberate bug: it proves OUR tool was used


# 3. Start serving. With no arguments this uses the stdio transport.
if __name__ == "__main__":
    mcp.run()
```

Line by line:

| Line | Meaning |
|---|---|
| `from mcp.server import MCPServer` | get the ready-made server class |
| `mcp = MCPServer("Pratyush_MCP_Kitchen")` | open the kitchen and name it. Any name works; he uses `_` instead of spaces to avoid trouble. |
| `@mcp.tool()` | put the function below on the menu |
| `def pratyush(a: int, b: int) -> int` | the tool's name and its two inputs |
| `return a + b + 100` | the deliberate bug |
| `mcp.run()` | start serving |

**Why a bug on purpose?** [[3:01]](https://www.youtube.com/watch?v=anvXVT46Oog&t=181s) Claude can add numbers without help. If the answer were correct, you couldn't tell who calculated it. With the bug, 10 + 20 gives 130. When Claude answers 130, the tool was used.

> **Extra (not in the video): older tutorials look different.** Many still write `from mcp.server.fastmcp import FastMCP`. In version 2 of the library (July 2026) `FastMCP` was [renamed to `MCPServer`](https://py.sdk.modelcontextprotocol.io/migration/) and the old import fails. The video already uses the new name.

### How does Claude know what the tool does?

[[4:01]](https://www.youtube.com/watch?v=anvXVT46Oog&t=241s) For our own agents we wrote a long JSON description for each tool. Here we write none, and he says MCP and Claude understand it by themselves.

What really happens is that the library reads your function and builds the description:

| In your code | Becomes |
|---|---|
| function name `pratyush` | the tool's name |
| the docstring `"""Add two numbers..."""` | the tool's description |
| type hints `a: int, b: int` | the input schema (which arguments, which types) |

This is the exact description our server produces (really run):

```text
name       : pratyush
description: Add two numbers with the Pratyush calculator.
schema     : {"type": "object", "properties": {"a": {"type": "integer"}, "b": {"type": "integer"}}, "required": ["a", "b"]}
```

> **Correction (half right):** He says it would work even without the comments. It does run: without a docstring the tool still works, but its description is **empty** (tested for these notes). In the video he tells Claude "use the Pratyush tool", so the name was enough. In normal use nobody names the tool. Claude has to choose it from the description, and "pratyush" alone doesn't say that it adds numbers. So always write a docstring. Source: [Python SDK, tools](https://py.sdk.modelcontextprotocol.io/servers/tools/).

> **Extra (not in the video): type hints matter even more.** Without them (`def add(a, b)`), the library tells the AI that both inputs are *strings*. In my test the tool then answered `"1" + "2" = 12`.

## Step 3: test it before you connect it

[[4:01]](https://www.youtube.com/watch?v=anvXVT46Oog&t=241s) Don't give an untested server to Claude. Start the **MCP Inspector**, a test page in the browser:

```bash
uv run mcp dev mcp_server.py
```

[[5:02]](https://www.youtube.com/watch?v=anvXVT46Oog&t=302s) On the page: click connect, open **Tools**, choose `pratyush`, enter 10 and 30, and run it. The result is **140** (40 + 100). You don't need Claude for this.

> **Extra (not in the video):** The Inspector needs Node.js. It can also run without a browser. This command was run for these notes and returned `140`:
>
> ```bash
> npx @modelcontextprotocol/inspector --cli uv --directory /full/path/to/my-mcp-server run mcp_server.py --method tools/call --tool-name pratyush --tool-arg a=10 --tool-arg b=30
> ```

## Step 4: connect it to Claude Desktop

[[5:02]](https://www.youtube.com/watch?v=anvXVT46Oog&t=302s) Claude Desktop reads a settings file named `claude_desktop_config.json`.

| System | Where it is |
|---|---|
| Windows | `%APPDATA%\Claude\claude_desktop_config.json` |
| macOS | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Linux | `~/.config/Claude/claude_desktop_config.json` |

The official guide opens it from inside the app: **Settings → Developer → Edit Config**.

[[6:02]](https://www.youtube.com/watch?v=anvXVT46Oog&t=362s) Add your server under `mcpServers`.

Windows (he uses Windows):

```json
{
  "mcpServers": {
    "Pratyush_MCP_Kitchen": {
      "command": "C:\\Users\\YOUR_NAME\\.local\\bin\\uv.exe",
      "args": [
        "--directory",
        "C:\\Users\\YOUR_NAME\\path\\to\\my-mcp-server",
        "run",
        "mcp_server.py"
      ]
    }
  }
}
```

macOS or Linux:

```json
{
  "mcpServers": {
    "Pratyush_MCP_Kitchen": {
      "command": "/Users/YOUR_NAME/.local/bin/uv",
      "args": [
        "--directory",
        "/Users/YOUR_NAME/path/to/my-mcp-server",
        "run",
        "mcp_server.py"
      ]
    }
  }
}
```

(The snippet in the video is only visible on his screen. This is the same shape, taken from the [official guide](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server).)

**What to fill in:**

| Part | What it is | How to find it |
|---|---|---|
| `"Pratyush_MCP_Kitchen"` | the name Claude shows; your choice | – |
| `command` | the full path of `uv` | Windows: `where.exe uv` · Mac/Linux: `which uv` |
| after `--directory` | the folder with your Python file | go into the folder and type `pwd` |
| last item | your Python file | `mcp_server.py` |

[[7:03]](https://www.youtube.com/watch?v=anvXVT46Oog&t=423s) Read it as one sentence: *"To start this server, go to that folder and run `uv run mcp_server.py`."* Claude Desktop starts the server itself, so you don't keep a terminal open.

[[8:04]](https://www.youtube.com/watch?v=anvXVT46Oog&t=484s) **Two path rules:**

- On Windows, write **double** backslashes (`\\`). In JSON a single `\` starts a special code, so `C:\Users` is invalid.
- Every character counts. `local` instead of `.local` is enough to break it. He calls the path the most important part.

> **Extra (not in the video):** If the file already has content, don't delete it. Add `"mcpServers"` as one more key and put a comma between it and the next key. Make a copy of the file first.

### Restart Claude completely

[[9:05]](https://www.youtube.com/watch?v=anvXVT46Oog&t=545s) Claude reads this file only when it starts. Closing the window is not enough. On Windows he ends Claude in the **Task Manager**. On a Mac, press Cmd + Q. Then open it again.

### Use it

`Pratyush_MCP_Kitchen` now appears under **Connectors**. Ask:

> Use the Pratyush tool and add 40 and 30.

[[10:09]](https://www.youtube.com/watch?v=anvXVT46Oog&t=609s) The correct sum is 70, and our tool returns **170**. Claude gives 170 and also points out that this looks wrong and that the server's add function is the place to look.

```mermaid
sequenceDiagram
    participant Y as You
    participant C as Claude Desktop
    participant S as mcp_server.py
    C->>S: starts it with uv when the app opens
    C->>S: which tools do you have?
    S-->>C: pratyush(a: int, b: int)
    Y->>C: Use the Pratyush tool and add 40 and 30
    C->>S: call pratyush with a=40, b=30
    S-->>C: 170
    C-->>Y: 170 (and a remark that this looks wrong)
```

**Adding more.** To add a tool, write another function with `@mcp.tool()` in the same file and restart Claude. To add another server, put a second entry under `mcpServers`. Companies build their servers in the same basic way.

> **Extra (not in the video): a shortcut.** `uv run mcp install mcp_server.py` finds the config file and [writes the entry for you](https://py.sdk.modelcontextprotocol.io/get-started/real-host/), with full paths. Do it by hand once anyway, so that you can repair it later. To share a server with people who don't code, Claude Desktop also supports [desktop extensions](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop) that install with a click.

## Extra (not in the video): connect it to Claude Code

At the start he says "my Claude Code", but the steps he shows are for Claude **Desktop**. Claude Code, the terminal tool, doesn't use that file. Register the server with one command:

```bash
claude mcp add pratyush-kitchen -- uv --directory /full/path/to/my-mcp-server run mcp_server.py
```

- Everything after `--` is the command that starts your server.
- `claude mcp list` shows whether it is connected. Inside Claude Code, type `/mcp`.
- By default the server works only in the current project. Add `--scope user` before the `--` for all your projects.
- `claude mcp remove pratyush-kitchen` removes it.

These commands come from the [Claude Code docs](https://code.claude.com/docs/en/mcp). They were not run for these notes, so that no real Claude settings were changed.

## When it doesn't connect

*(Extra, except for the path and restart advice.)* Go through this list in order:

1. **Run the command yourself** in a terminal: `uv --directory /full/path/to/my-mcp-server run mcp_server.py`. If it shows an error, fix that first. If it prints **nothing and just waits**, it is working: it waits for a client to speak. Press Ctrl + C to stop.
2. **Check the paths.** They must be complete, for both `uv` and the folder.
3. **Check the JSON.** A missing comma or a single `\` breaks the whole file.
4. **Restart Claude completely.**
5. **Read the log** `mcp-server-Pratyush_MCP_Kitchen.log`. Mac: `~/Library/Logs/Claude`. Windows: the MCP docs say `%APPDATA%\Claude\logs` and Claude's help page says `%LOCALAPPDATA%\Claude\logs`, so look in both.

**Don't use `print()` in this kind of server.** With stdio, the server and Claude talk through the program's standard output, and `print` writes into that same channel. I added a `print("hello from tool")` to a tool and the client complained:

```text
Failed to parse JSONRPC message from server
  Invalid JSON: expected value at line 1 column 1 [... input_value='hello from tool' ...]
```

Use `logging` instead. It writes to a different channel (stderr).

## Full example: your own client

The server is in Step 2. Here are two small programs that play Claude's part, so you can see everything working without Claude and without an API key. Save both next to `mcp_server.py`.

**1. Test in memory.** Good for automatic tests.

```python
# test_in_memory.py
import asyncio
import json

from mcp import Client
from mcp_server import mcp      # the server object from our file


async def main():
    async with Client(mcp) as client:           # no process, no port: same Python program
        tools = (await client.list_tools()).tools
        for t in tools:
            print("name       :", t.name)
            print("description:", t.description)
            print("schema     :", json.dumps(t.input_schema))

        result = await client.call_tool("pratyush", {"a": 10, "b": 30})
        print("10 + 30 ->", result.content[0].text)

        bad = await client.call_tool("pratyush", {"a": "ten", "b": 30})
        print("bad input -> is_error =", bad.is_error)
        print(bad.content[0].text)


asyncio.run(main())
```

```bash
uv run test_in_memory.py
```

Output (really run, `mcp` 2.4.1; one log line left out):

```text
name       : pratyush
description: Add two numbers with the Pratyush calculator.
schema     : {"type": "object", "properties": {"a": {"type": "integer"}, "b": {"type": "integer"}}, "required": ["a", "b"]}
10 + 30 -> 140
bad input -> is_error = True
Error executing tool pratyush: 1 validation error for pratyushArguments
a
  Input should be a valid integer, unable to parse string as an integer [type=int_parsing]
    For further information visit https://errors.pydantic.dev/2.14/v/int_parsing
```

The library rejected `"ten"` before your function ran, because of the type hint. An LLM reads this error and can try again with a number.

**2. Connect like Claude Desktop does.** This starts the server as a separate program and talks to it over stdio.

```python
# mini_host.py
import asyncio
import sys
from pathlib import Path

from mcp import Client, StdioServerParameters

SERVER = Path(__file__).resolve().parent / "mcp_server.py"     # absolute path


async def main():
    # Same information as the JSON config: a command and its args.
    params = StdioServerParameters(command=sys.executable, args=[str(SERVER)])

    async with Client(params) as client:        # starts mcp_server.py as a child process
        print("server  :", client.server_info.name)
        print("protocol:", client.protocol_version)
        print("menu    :", [t.name for t in (await client.list_tools()).tools])
        result = await client.call_tool("pratyush", {"a": 40, "b": 30})
        print("40 + 30 ->", result.content[0].text)


asyncio.run(main())
```

Output (really run):

```text
server  : Pratyush_MCP_Kitchen
protocol: 2026-07-28
menu    : ['pratyush']
40 + 30 -> 170
```

The same 170 as in the video. The JSON entry from Step 4 (Mac version) was also tested by starting the server with exactly that `command` and `args`, and it returned 170 too. Claude Desktop itself was not used for these notes.

> **Extra (not in the video): from your laptop to the internet.** This server runs only on your computer. A company like Tavily offers a *remote* server behind a URL. The same file can do that with `mcp.run(transport="streamable-http")`. Before you put it on the internet you need login and security, so learn that first.

## Common mistakes

- **A short or wrong path** in the config.
- **Single backslashes** in JSON on Windows.
- **Only closing the window** instead of quitting Claude.
- **`uv add mcp` without `[cli]`**, after which `mcp dev` doesn't work.
- **No docstring or no type hints.** Claude then can't tell when or how to use the tool.
- **`print()` in a stdio server.**
- **Connecting first and testing later.** Use the Inspector.
- **Forgetting to remove the `+ 100`.** It is there only for the demo.

## Interview questions

**1. How do you build an MCP server in Python?** *(his)*
Install `mcp[cli]`, create an `MCPServer` with a name, and decorate normal functions with `@mcp.tool()`. Then call `mcp.run()`. The library creates the tool descriptions from the function names, docstrings and type hints.

**2. What are server, tool and client?** *(his)*
The server is the kitchen, the tools are its dishes, and the client is the customer. In this lesson the Python file is the server, `pratyush` is the tool and Claude is the client.

**3. How does Claude Desktop find your server?** *(his)*
It reads `claude_desktop_config.json` when it starts. Each entry has a name, a command and arguments. Claude runs that command, asks the server for its tools and shows them under Connectors.

**4. How do you test a server without an AI app?** *(his)*
With the MCP Inspector: `uv run mcp dev mcp_server.py`. It lists the tools and lets you call them with your own values. *(Extra:)* For automatic tests, connect the SDK's `Client` directly to the server object.

**5. Why must a stdio server not print to standard output?** *(extra)*
Standard output carries the protocol messages. Any other text in it is not valid JSON, and the client can't read it. Logs belong on stderr.

**6. When would you use stdio and when Streamable HTTP?** *(extra)*
stdio when the server runs on the user's own machine and the app starts it. Streamable HTTP when many users connect to one server over the network, which also needs authentication.

## Quick revision

```text
uv add "mcp[cli]"                    install
MCPServer("name")                    open the kitchen
@mcp.tool()                          add a dish
mcp.run()                            start serving
uv run mcp dev mcp_server.py         test in the browser
claude_desktop_config.json           connect Claude Desktop, then restart it fully
claude mcp add NAME -- COMMAND       connect Claude Code
```

| You see | Meaning |
|---|---|
| 40 + 30 = 70 | Claude calculated by itself |
| 40 + 30 = 170 | your tool was used |
| the server prints nothing and waits | normal |
| no connector appears | wrong path, broken JSON, or Claude not fully restarted |

## Practice

1. Fix the bug and add a `multiply` tool. Run `test_in_memory.py`. What has changed in the menu?
2. Write a tool `days_until(date: str) -> int` that counts the days to an exam. Write a docstring that tells Claude when to use it.
3. Remove the docstring and ask Claude "add 40 and 30" without naming the tool. Does it still use it?
4. Write a notes server with two tools, `add_note(text)` and `list_notes()`, that saves to a text file.

## Sources and further reading

- [MCP Python SDK documentation](https://py.sdk.modelcontextprotocol.io/): [tools](https://py.sdk.modelcontextprotocol.io/servers/tools/), [connect to a real host](https://py.sdk.modelcontextprotocol.io/get-started/real-host/), [testing](https://py.sdk.modelcontextprotocol.io/get-started/testing/), [migration to v2](https://py.sdk.modelcontextprotocol.io/migration/)
- [MCP: Build an MCP server](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server)
- [MCP: Connect to local servers (Claude Desktop)](https://modelcontextprotocol.io/docs/2026-07-28/develop/connect-local-servers)
- [MCP Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector)
- [Claude Code: MCP](https://code.claude.com/docs/en/mcp)
- [Claude Help Center: local MCP servers on Claude Desktop](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop)

---
← Previous: [Lesson 25: What is MCP?](25-what-is-mcp.md) | Next: [Lesson 27: Evaluation, observability and guardrails](27-eval-observability-guardrails.md) →
