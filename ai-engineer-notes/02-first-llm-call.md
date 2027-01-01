# Lesson 2: Your first LLM call, and what happens inside it

## In one minute

Typing in ChatGPT and calling an LLM from Python are the same action done in two ways. In code you need an **API key**, a **client**, a **model name** and a list of **messages**. Each message has a **role** (who is speaking) and **content** (what they say). The reply is a large object; you mostly need two parts of it: **choices**, which holds the answer, and **usage**, which holds the token count. Before the first call you also need a virtual environment, which keeps each project's packages separate.

## What you will learn

- What a virtual environment (venv) is and why every project gets its own
- The parts you need for an LLM call
- What the roles `user`, `assistant` and `system` mean
- Why the model "remembers" a chat only if you send the old messages again
- How to read the response: `choices` and `usage`
- How to write, run and debug the full program

## How to study these lessons

Each topic has two parts: the idea and the code. Do not skip the idea. The programs here are short, and an interviewer is more likely to ask what is happening inside them, and why, than to ask you to write them from memory. Writing notes by hand can help.

## Virtual environments

This is not an AI topic. It is normal practice in every software company.

### The problem, with a GTA example

- GTA 5 needs driver version 2.0. Your laptop has 2.0, so it runs.
- GTA 6 arrives and needs version 4.0. You upgrade the driver for the **whole laptop**. GTA 6 runs.
- Two months later you open GTA 5 again. It fails, because it needs 2.0 and that version is gone.

Two programs needed two versions of one thing, but the laptop held only one.

Python has the same problem. Suppose project A uses version 2.0 of a package and project B needs 4.0. If you upgrade it for the whole computer, project A can break.

### The solution

A **virtual environment** is a private room for one project. It has its own Python and its own packages. Whatever you install or upgrade inside it stays inside it.

```
WITHOUT venv                      WITH venv
+----------------------+          projectA/.venv       projectB/.venv
| one Python           |          +---------------+    +---------------+
| one version of each  |          | package 2.0   |    | package 4.0   |
| package for everyone |          +---------------+    +---------------+
+----------------------+          changes here do not touch the other room
```

The game example shows the idea but is not technically exact. A venv separates **Python packages**, not hardware drivers.

You could work without a venv, and it may be fine for a while. Companies use one because this problem does appear sooner or later.

## What an LLM call needs

**LLM** means Large Language Model: a program trained on huge amounts of text that writes text in reply. An **LLM call** is one request to it. Typing into ChatGPT's "Ask anything" box is an LLM call too. Here is how the two match:

| Using the ChatGPT website | In your code |
|---|---|
| Log in with your account | Send your **API key** |
| The page opens, ready for you | Create a **client** |
| Pick a model in the dropdown | Give the **model** name |
| Type a question and press Enter | Send **messages** |
| Read the answer | Read the **response** |

### 1. API key

A kind of password that tells Groq who is calling. You created it in [lesson 1](01-intro-and-setup.md).

### 2. Client

In computing, a **client** asks and a **server** answers. Like a restaurant: you are the customer (client) and the kitchen is the server. Here your program is the client and Groq is the server. You create the client in one line using your key. After that line you are at the point where the ChatGPT page is open and waiting for your question.

### 3. Model

One provider offers many models, so you must say which one. The name must match **exactly**. One wrong letter and the call fails. You find the names on the provider's [models page](https://console.groq.com/docs/models).

A name often tells you the size. In `llama-3.3-70b-versatile`, for example, `70b` means 70 billion. A bigger number generally means a more powerful model.

> **Common misconception:** the number counts tokens. In fact it counts **parameters**: the internal numbers the model learned during training. Meta describes this model as the 70B-parameter size ([model card](https://github.com/meta-llama/llama-models/blob/main/models/llama3_3/MODEL_CARD.md)). Also, more parameters usually helps, but it is not a rule. A newer small model can beat an older big one.

> **Model note:** many older tutorials use `llama-3.3-70b-versatile`. Groq retired it for free and developer accounts on 16 August 2026 ([deprecations page](https://console.groq.com/docs/deprecations)). These notes use `openai/gpt-oss-120b`, which Groq recommends as a replacement.

### 4. Messages: role and content

You might expect to send only your question. In fact every message has two parts:

- **role**: who is speaking
- **content**: the text

```python
message = {"role": "user", "content": "What is AI?"}
```

There are three roles:

| Role | Who speaks | Example |
|---|---|---|
| `user` | You | "Who is Virat Kohli?" |
| `assistant` | The model | "Virat Kohli is an Indian cricketer." |
| `system` | The person who sets the rules | "Answer every question in one line." |

## Why roles are needed: conversation has context

**Example 1.** You open a new chat.

1. You (`user`): *Who is Virat Kohli?*
2. ChatGPT (`assistant`): *Virat Kohli is an Indian cricketer.*
3. You (`user`): *What is his age?*

Now imagine a stranger stops you on the road and asks only "What is his age?" You would say, "Whose age?" Question 3 makes sense only because of messages 1 and 2. The earlier conversation that gives meaning to the new message is called **context**.

So the model must receive the whole conversation. It must also know *who said what*.

**Example 2.** You sent some code, and ChatGPT also sent some code. Then you write, "The code you gave is wrong." Whose code? The roles settle it: "you" means the `assistant`, so the model checks its own code and not yours.

### The model has no memory of its own

This point matters a lot in later lessons: if you build something like ChatGPT, *you* must store the replies and send everything again each time.

An LLM API is **stateless**, which means each call starts fresh, knowing nothing about earlier calls. The ChatGPT website feels like it remembers because its code re-sends the history for you.

```
Call 1 sends:  [user: Who is Virat Kohli?]
Call 1 gets:   assistant: An Indian cricketer.

Call 2 sends:  [user: Who is Virat Kohli?,
                assistant: An Indian cricketer.,
                user: What is his age?]          <- the full history, again
```

If call 2 sent only the last line, the model would be that stranger on the road.

### The system role

Example: before an interview, some people tell ChatGPT, "I am giving an interview. Give every answer in one line." That sentence is not a question. It sets the behaviour for the whole chat, and that is the job of the `system` role. [Lesson 3](03-system-role-and-temperature.md) is about this.

## What comes back: the response

Beginners expect to receive only the answer text. You receive a large object with many fields. Two matter now.

### choices: the answer

`choices` is a **list** of answers. Why a list? Because some LLM APIs can produce several answers to one question. You may have seen ChatGPT show two answers side by side and ask which you prefer. Normally there is one answer, so you take the first item, number 0:

```python
answer = response.choices[0].message.content
```

Read it from left to right: the response → its list of choices → the first one → its message → the text.

> **Going deeper:** two details. (1) The parameter that asks for several answers is called `n`. Groq currently accepts only `n=1`; any other value returns an error ([API reference](https://console.groq.com/docs/api-reference)). (2) If you ask for five blog titles and get five, that is *one* choice whose text contains five titles. It is not five choices.

### usage: what it cost

`usage` says how many **tokens** the call used. A token is a small piece of text, and providers charge by tokens. A common starting rule is about four letters per token. "I love you" is three tokens: `I`, `love`, `you`. The longer the text, the more tokens.

Why care, if Groq is free? Because most services are not. A price might be, for example, about $2 per 1 million tokens. [Lesson 4](04-tokens-explained.md) covers tokens properly, and shows why the four-letter rule is only an average.

## The whole picture

```mermaid
sequenceDiagram
    participant Y as Your code (client)
    participant G as Groq (server)
    participant M as The model
    Y->>G: API key + model name + messages
    G->>G: Is the key valid? Does the model exist?
    G->>M: messages
    M-->>G: generated text
    G-->>Y: response (choices + usage + other details)
    Y->>Y: print response.choices[0].message.content
```

## Project setup for this lesson

Run these inside the `ai-engineering` folder from lesson 1:

```bash
uv init lesson02
cd lesson02
uv venv --python 3.11
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# Mac / Linux
source .venv/bin/activate
```

Then add the packages and create the file:

```bash
uv add groq python-dotenv
code hello_llm.py
```

| Command | What it does |
|---|---|
| `uv init lesson02` | Creates the folder `lesson02` with starter project files |
| `uv venv --python 3.11` | Creates the private room, with Python 3.11 in it |
| `Activate` | Walks into the room. `(lesson02)` appears at the start of the terminal line. `deactivate` walks out. |
| `uv add groq python-dotenv` | Installs two packages: one talks to Groq, one reads `.env` |

Two useful details:

- The command asks for Python 3.11, although you may have installed a newer one in lesson 1. This works because uv downloads a missing Python version by itself ([uv docs](https://docs.astral.sh/uv/concepts/python-versions/)).
- You can skip activation. `uv run hello_llm.py` runs the file inside the project's environment directly.

### Where should `.env` be?

Leave it where it is, at the top of `ai-engineering`.

> **Common misconception:** every project folder needs its own copy of `.env`. In fact you do not need to copy it. When you run a script, `load_dotenv()` looks in the script's own folder, then the parent folder, then the one above, until it finds a `.env`. In a test with this layout (`.env` at the top, script in `lesson02/`), the key loaded. One `.env` at the top is also safer: fewer copies of a secret, and only one file to update. Copying works too, if you prefer it.

## Full example

Save this as `hello_llm.py`.

```python
import os

from dotenv import load_dotenv
from groq import Groq

# 1. API key: read .env, then fetch one value from it
load_dotenv()
my_api_key = os.getenv("GROQ_API_KEY")
if not my_api_key:
    raise ValueError("GROQ_API_KEY not found. Check your .env file.")

# 2. Client: our connection to Groq
client = Groq(api_key=my_api_key)

# 3. Model: the exact name matters
model = "openai/gpt-oss-120b"

# 4. Messages: a LIST of dictionaries, each with role and content
prompt = "Who is Virat Kohli? Answer in one sentence."
message = {"role": "user", "content": prompt}
messages = [message]

# 5. The call
response = client.chat.completions.create(model=model, messages=messages)

# 6. The two useful parts of the response
print("Answer:", response.choices[0].message.content)
print("Input tokens: ", response.usage.prompt_tokens)
print("Output tokens:", response.usage.completion_tokens)
print("Total tokens: ", response.usage.total_tokens)
```

Run it with `python hello_llm.py` (environment active) or `uv run hello_llm.py`.

Sample output (an illustration, not a real run; your words and numbers will differ):

```text
Answer: Virat Kohli is an Indian cricketer and former national captain, widely seen as one of the best batsmen of his time.
Input tokens:  81
Output tokens: 62
Total tokens:  143
```

### Line by line

- `load_dotenv()` copies the values from `.env` into the program's environment, and `os.getenv(...)` reads one of them. The key never appears in the code.
- `if not my_api_key` stops early with a clear message. Without it you would get a confusing error later.
- `messages = [message]` has square brackets because Groq always wants a **list**, even for one message.
- `client.chat.completions.create(...)` is the actual call. The name `client` is your own variable; you could call it anything.

### When the model does not know

Suppose you ask the model about a small coding institute in your town. It may answer confidently and get some of it wrong, for example by describing an IIT-JEE/NEET coaching centre. The model did not know, so it produced something that *sounded* likely. This is called a **hallucination**. RAG and evaluation (lessons [10](10-what-is-rag.md) to [16](16-rag-evaluation.md)) exist largely because of this problem.

## A second question that needs memory

This sends the Virat Kohli conversation properly, and then sends the question alone for comparison.

```python
import os

from dotenv import load_dotenv
from groq import Groq

load_dotenv()
client = Groq(api_key=os.getenv("GROQ_API_KEY"))
MODEL = "openai/gpt-oss-120b"

def ask(messages):
    response = client.chat.completions.create(model=MODEL, messages=messages)
    return response.choices[0].message.content

history = [{"role": "user", "content": "Who is Virat Kohli? One sentence."}]
first_answer = ask(history)

# Save the model's reply, then add the new question
history.append({"role": "assistant", "content": first_answer})
history.append({"role": "user", "content": "In which city was he born?"})

print("WITH history:   ", ask(history))
print("WITHOUT history:", ask([history[-1]]))
```

Sample output (an illustration, not a real run):

```text
WITH history:    Virat Kohli was born in Delhi, India.
WITHOUT history: Could you tell me who you mean by "he"?
```

## How to debug an error

Suppose your first run fails because you wrote `"prompt"` as the dictionary key where the API expects `"content"`. This method finds the fault:

1. Read the error, and find the **line number**.
2. Ask whether everything *before* that line works. Comment out the last lines, from the API call on, and run again. If it works now, the fault is in those lines.
3. Look at what those lines use. Here, the message dictionary.
4. Compare it with the documentation.

The fix is one word:

```python
prompt = "Who is Virat Kohli?"
wrong = {"role": "user", "prompt": prompt}   # the API does not know "prompt"
right = {"role": "user", "content": prompt}  # correct
```

Your *variable* may have any name. The *dictionary keys* `role` and `content` are fixed by the API.

Try to read an error yourself before pasting it into ChatGPT, because debugging is a skill you need.

## Common mistakes

| Mistake | What you see | Fix |
|---|---|---|
| `"prompt"` used as the key in the message | 400 error about the message | Use `"content"` |
| `messages=message` without a list | 400 error | `messages=[message]` |
| Spelling mistake in the model name, or a retired model | Model-not-found error | Copy the name from the models page |
| Wrong API key | 401 error | Create or paste the key again |
| `.env` missing or misnamed | Our `ValueError` | Check the file name and where it is |
| Forgot `uv add groq` | `No module named 'groq'` | Run `uv add groq python-dotenv` |
| `print(response)` and then confusion | A huge block of text | Print `response.choices[0].message.content` |
| Too many calls too fast | 429 error | Wait, then try again |

## Interview questions

**1. What happens when you make an LLM call?**
My program creates a client with an API key and sends a request with the model name and a list of messages. The server checks the key, the text is turned into tokens, and the model generates the reply token by token. The response comes back as an object, where `choices` holds the answer and `usage` holds the token counts.

**2. What comes back in an LLM response?**
More than the text. The important parts are `choices`, a list of answers where I normally read `choices[0].message.content`, and `usage`, with input, output and total tokens. There is also extra information such as an ID, the model name and the reason the answer stopped.

**3. Why does each message need a role?**
The role tells the model who said what. In "the code you gave is wrong", the model needs roles to know which code was its own. The system role also separates the developer's instructions from the user's questions.

**4. Why use a virtual environment?**
Different projects can need different versions of the same package. A venv gives each project its own set, so an upgrade in one cannot break another. It also lets teammates recreate the same setup.

**5. How does ChatGPT remember what I said earlier?**
The model itself does not. The application stores the conversation and sends the earlier messages again with every new question. That is why long chats use more tokens per message.

**6. Why should the API key not be in the code?**
Code is shared, and a leaked key lets others use your quota or money. I keep it in `.env`, load it at run time and list `.env` in `.gitignore`.

## Quick revision

| Term | Remember |
|---|---|
| venv | A private room of packages for one project |
| API key | A password for your code |
| Client / server | Your program asks / Groq answers |
| Model | Exact name needed |
| Message | `{"role": ..., "content": ...}` |
| Messages | Always a list |
| `user` / `assistant` / `system` | You / the model / the rules |
| Context | Earlier messages that give meaning to the new one |
| Stateless | The API forgets everything between calls |
| `choices[0].message.content` | The answer text |
| `usage` | Token counts |

## Practice

1. Run the full example with three questions of your own, and write down the total tokens each time.
2. Break it on purpose in three ways: a wrong model name, `"prompt"` as the key, and a wrong API key. Read each error and note how they differ.
3. Ask about your own name or a small local shop. Does the model admit it does not know, or does it invent something?
4. Turn the memory example into a small chat: a `while` loop that reads `input()`, adds to `history`, and stops when you type `quit`.

## Sources and further reading

- [Groq API reference](https://console.groq.com/docs/api-reference) and [Groq text chat guide](https://console.groq.com/docs/text-chat)
- [Groq models](https://console.groq.com/docs/models) and [deprecations](https://console.groq.com/docs/deprecations)
- [groq-python README](https://github.com/groq/groq-python)
- [uv: running commands in projects](https://docs.astral.sh/uv/concepts/projects/run/) and [uv: Python versions](https://docs.astral.sh/uv/concepts/python-versions/)
- [Llama 3.3 model card](https://github.com/meta-llama/llama-models/blob/main/models/llama3_3/MODEL_CARD.md)

---

[← Previous: Intro and setup](01-intro-and-setup.md) | [Next: System role and temperature →](03-system-role-and-temperature.md)
