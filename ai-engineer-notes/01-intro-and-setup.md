# Lesson 1: What an AI engineer does, a learning roadmap, and your setup

## In one minute

An AI engineer builds products with existing AI models; they do not train new models from scratch. The job needs no heavy maths to get started. This lesson explains the role, shows the order in which the 32 lessons build on each other, and then has one practical goal: prepare your laptop. You install Python, VS Code, Git and uv, create free accounts on Groq (to call an AI model) and Qdrant (to store data for search), and save the secret keys in a file called `.env`. Nothing here is hard, but almost every later lesson depends on it.

## What you will learn

- What "AI engineer" means, and how it differs from an AI researcher
- Which topics to learn, and in what order
- Why these notes use a cloud model (Groq) and not a model on your own laptop
- How to install and check Python, VS Code, Git and uv
- How to create Groq and Qdrant keys and keep them safe in `.env`
- What the free plans offer today

## What is an AI engineer?

People mix up two different jobs:

| | AI researcher | AI engineer |
|---|---|---|
| Main work | Creates new models | Builds products that use existing models |
| Where | Model companies such as Anthropic or OpenAI | Almost any company that wants AI in its product |
| Usual background | PhD, many years of research | Software development |
| Needs deep maths? | Yes | Not to get started |
| Example task | Train the next Claude model | Build a support bot that answers from company documents |

A company like Anthropic does not hire a fresh B.Tech graduate to design its next model. Thousands of other companies need people who can take a ready model, connect it to their data and ship a working product. That second job is the one these notes are about.

**An everyday comparison:** a car maker designs engines. A taxi company does not. It buys cars and builds a good service around them. The AI engineer works at the "taxi company".

## How to learn it: avoid two extremes

Beginners often get stuck at one of two extremes:

1. **Too much maths.** Starting with transformer internals, backpropagation and PyTorch is useful for research, but many beginners give up when the formulas arrive.
2. **Too shallow.** "Build a chatbot in 10 minutes." You press the buttons you are told to press and it works, but you cannot say *why* it works, so you cannot answer a single interview question about it.

Aim for the middle: build small programs, and make sure you can explain what each part does and why it is there.

## What you need before you start

- A laptop and an internet connection. It does not need to be powerful.
- A notebook, if you like to write notes by hand.
- Basic Python: variables, lists, tuples, dictionaries, loops and functions. If Python is new to you, learn these first.

You do not need the maths behind deep learning.

## The roadmap

The lessons are in six parts. Read them in order, because later ones build on earlier ones.

| Part | Lessons | Topic | In plain words |
|---|---|---|---|
| 1 | 1 to 5 | LLM basics: [first call](02-first-llm-call.md), [system role and temperature](03-system-role-and-temperature.md), [tokens](04-tokens-explained.md), [JSON and Pydantic](05-json-and-pydantic.md) | Talk to an AI model from Python, and get clean data back |
| 2 | 6 to 9 | [Prompt engineering](06-prompt-engineering.md), [ReAct](07-react-and-intro-to-agents.md), [prompt chaining](08-prompt-chaining.md), [streaming](09-streaming.md) | Ask well, split big jobs into steps, and show the answer as it is written |
| 3 | 10 to 16 | [RAG](10-what-is-rag.md), [embeddings](11-embeddings.md), [a first RAG system](12-first-rag-system.md), [Qdrant](13-qdrant-vector-database.md), [multi-tenant RAG](14-multi-tenant-rag.md), [chunking](15-chunking-strategies.md), [RAG evaluation](16-rag-evaluation.md) | Let the model answer from your documents, then measure and improve the answers |
| 4 | 17 to 21 | [Why LLMs fail at maths](17-why-llms-fail-at-maths.md), [a first agent](18-first-ai-agent.md), [benchmarks](19-arc-agi-3-and-benchmarks.md), LangGraph [basics](20-langgraph-basics.md) and [code](21-langgraph-implementation.md) | Let the model take actions, not only talk |
| 5 | 22 to 26 | [Multi-agent systems](22-multi-agent-systems.md), [building one](23-build-multi-agent-system.md), [agent evaluation](24-agent-evaluation.md), [MCP](25-what-is-mcp.md), [your own MCP server](26-build-mcp-server.md) | Organise bigger agent systems and connect them to tools |
| 6 | 27 to 32 | Evaluation, observability and guardrails ([ideas](27-eval-observability-guardrails.md), [practice](29-eval-observability-guardrails-practical.md)), [revision](28-ai-concepts-revision.md), [deployment](30-deployment.md), [security](31-ai-security-red-vs-blue.md), [multimodal AI](32-multimodal-ai.md) | Watch it, limit it, protect it, put it online, and go beyond text |

Do not worry if these words mean nothing yet. On day one you only need a picture of where you are going. Here is a mini-glossary:

| Word | Simple meaning |
|---|---|
| **LLM** (Large Language Model) | A program trained on huge amounts of text that produces text in reply. ChatGPT, Claude and Gemini are products built on LLMs. |
| **API** (Application Programming Interface) | A way for your code to use someone else's service over the internet |
| **RAG** (Retrieval-Augmented Generation) | First find the relevant documents, then give them to the LLM so it can answer from them |
| **Vector database** | A database that searches by *meaning*, not by exact words. Qdrant is one. |
| **Agent** | An LLM that can use tools (search, run code, send email) to finish a task |
| **MCP** (Model Context Protocol) | A common standard for connecting AI apps to tools and data |
| **Fine-tuning** | Training an existing model a little more on your own examples |

## Why a cloud model and not a local one?

Many tutorials use **Ollama**, which runs a model on your own computer. It is free, but a model needs a lot of memory and works best with a good graphics card. A gaming laptop can handle it. On a 4 GB or 8 GB student laptop it will be very slow, or will not run.

So these notes use **Groq**, a company that runs models on its own servers. Your laptop only sends a small text request and receives text back, so the laptop's power does not matter.

```
LOCAL (Ollama)                    CLOUD (Groq)
your laptop                       your laptop          Groq's servers
+--------------------+            +-----------+        +-----------+
| your code          |            | your code | -----> | the model |
| + the whole model  |            |           | <----- |           |
| (needs lots of RAM)|            +-----------+  text  +-----------+
+--------------------+
```

> **Common misconception:** Ollama is "a free LLM", like ChatGPT. In fact Ollama is not a model. It is a *tool* that downloads and runs open models such as Llama, Gemma or Qwen ([Ollama docs](https://docs.ollama.com)). Compare a music player with a song: Ollama is the player, the model is the song.

Also do not confuse **Groq** (with a q, the company used here) with **Grok** (with a k, xAI's chatbot).

## Setup, step by step

The steps work on Windows, Mac and Linux. Where the commands differ, both versions are shown.

One piece of advice to keep for all the lessons: **do not fear errors.** Close the window and try again. If it still fails, paste the exact error into ChatGPT or Claude along with your operating system.

### 1. Python

Download it from [python.org/downloads](https://www.python.org/downloads/) and run the installer. On Windows, python.org now offers the "Python install manager", which asks a few Y/N questions in a terminal window. Answering `Y` is fine for nearly all of them.

Check it in a **new** terminal (Windows: press `Win + R`, type `powershell`, press Enter):

```bash
python --version
```

On a Mac the command may be `python3`. In January 2027 the newest Python is 3.15.3. Your version does not have to be the newest, because uv (step 4) can fetch the version a project asks for.

### 2. VS Code

VS Code is the editor where you write code. Download it from [code.visualstudio.com](https://code.visualstudio.com/). During installation on Windows, **keep "Add to PATH" ticked.**

**What is PATH, and why does it matter?** PATH is a list of folders your computer searches when you type a command. If VS Code's folder is not on the list, typing `code` gives "command not found", even though the program is installed.

Then open the Extensions panel and install three extensions, all published by Microsoft:

- **Python**: run and debug Python files
- **Pylance**: autocomplete and error hints
- **Jupyter**: run notebooks, where code runs in small cells

### 3. Git and GitHub

**Git** records the history of your code on your computer. **GitHub** is a website that stores a copy online so that you can share it. Install Git from [git-scm.com](https://git-scm.com/), create a GitHub account, then tell Git who you are:

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```

Use the same email as your GitHub account. The last command should show both values.

These commands set a **name and an email** only. Git never asks you to store a password here; you sign in to GitHub separately the first time you push.

### 4. uv

**uv** installs Python packages (ready-made code written by other people). If you have used `pip install something`, uv does that job faster, and it also manages projects and Python versions.

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Mac / Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

On a Mac with Homebrew, `brew install uv` also works.

Close the terminal, open a new one, and check:

```bash
uv --version
```

The reopening matters: a terminal reads PATH only when it starts, so the old window does not know about the new program. The current docs show 0.14.0, and any recent version works for these lessons.

### 5. Windows Terminal (optional)

A nicer terminal window with tabs, free in the Microsoft Store. You can skip it.

### 6. Groq account and API key

An **API key** is a long secret string that tells a service who is calling. Treat it exactly like a password.

1. Open [console.groq.com](https://console.groq.com) and sign in with Google.
2. Go to **API Keys**, then **Create API Key**.
3. Give it any name.
4. **Copy it now.** It is shown only once. If you lose it, you must create a new one.

### 7. Qdrant account, cluster and API key

**Qdrant** is a vector database. You will not use it until the RAG lessons. A **cluster** is your own running copy of the database on their servers.

1. Open [cloud.qdrant.io](https://cloud.qdrant.io) and sign in with Google.
2. Create a **free** cluster. Any name, default AWS option.
3. Copy **two** things: the **API key** (shown only once) and the **cluster endpoint**, which is the web address of your database.

> **Watch out: a card is needed.** Older guides say that Qdrant's free cluster needs no credit card. Qdrant's current docs say you must **add a credit card on the Billing Details screen to create a free cluster**, and that you will not be charged ([Qdrant: Create a Cluster](https://qdrant.tech/documentation/cloud/create-cluster/)). If you do not want to add a card, skip this step for now. Nothing before [lesson 13](13-qdrant-vector-database.md) needs it.

There is a second reason to wait. An unused free cluster is **suspended after 1 week and deleted after 4 weeks** of inactivity. If you create it today and reach the RAG lessons next month, it may be gone.

### 8. Folder and `.env` file

Keys must not be written inside your code, because you share code. They go in a separate file named `.env`. The values in it are called **environment variables**.

Windows PowerShell:

```powershell
cd C:\Users\$env:USERNAME
mkdir ai-engineering
cd ai-engineering
notepad .env
```

Mac / Linux:

```bash
cd ~
mkdir ai-engineering
cd ai-engineering
touch .env
```

Put this in `.env`, with your own values, and save:

```env
GROQ_API_KEY=paste_your_groq_key_here
QDRANT_URL=paste_your_cluster_endpoint_here
QDRANT_API_KEY=paste_your_qdrant_key_here
```

The rules: no spaces around `=`, no quotes, no commas, no full stop at the end. (The variable names are your choice, but your code must use exactly the same names.)

Finally, in VS Code choose **File → Open Folder** and open `ai-engineering`. You should see `.env`. From lesson 2 on, each lesson's code gets its own folder next to it:

```
ai-engineering/
├── .env        <- secrets, never shared
├── lesson02/   <- created in lesson 2
└── lesson03/   <- created in lesson 3
```

### 9. Final check

```bash
python --version
uv --version
git --version
code --version
```

If all four print a version, you are ready.

### 10. Keep your keys safe

- Do not park a new key in WhatsApp or another chat app, even for a few minutes: the key then sits in a chat history and in backups. Paste it straight into `.env`, or use a password manager.
- Create a file named `.gitignore` next to `.env`, containing these two lines. Git will then never upload them:

  ```gitignore
  .env
  .venv/
  ```

- If a key ever leaks, delete it in the provider's console and create a new one. Removing it from your latest code is not enough, because Git keeps the history.

## Free plans today

Free limits change often. These were checked on 1 January 2027. The setup above covers Groq and Qdrant; Gemini and OpenRouter are other free ways to call an LLM.

| Service | Used for | Free tier | Card needed? |
|---|---|---|---|
| [Groq](https://console.groq.com) | Calling LLMs | Limited requests and tokens per minute and per day | No. A payment method is needed only to upgrade. |
| [Google AI Studio (Gemini)](https://aistudio.google.com) | Calling LLMs | Flash and Flash-Lite models are available free, Pro is not | The key page mentions billing only for the paid tier |
| [OpenRouter](https://openrouter.ai) | One key for many companies' models | Models ending in `:free`: 20 requests per minute, 50 per day (1,000 per day after buying at least 10 credits) | The limits page lists the 50-per-day level for accounts that have bought no credits |
| [Qdrant Cloud](https://cloud.qdrant.io) | Vector database | 1 GB RAM, 0.5 vCPU, 4 GB disk, 1 node | **Yes**, but not charged |

Notes:

- **Groq:** the public limits table shows 10 requests per minute, 100 per day, 8,000 tokens per minute and 200,000 tokens per day for `openai/gpt-oss-120b`. The page labels that table as the *Developer* plan, and other websites quote different numbers, so trust only the [Limits page](https://console.groq.com/settings/limits) of your own account.
- **Gemini:** on the free tier, Google says your data is used to improve its products. Do not send private information.
- **Too many requests?** You get error `429`. Wait a little and try again.

> **Model note:** many older tutorials use the model `llama-3.3-70b-versatile`. Groq shut it down for free and developer accounts on **16 August 2026** ([Groq deprecations](https://console.groq.com/docs/deprecations)). These notes use `openai/gpt-oss-120b`, one of the replacements Groq recommends. Only the model name changes; the code works the same way.

## Common mistakes

| Problem | Cause | Fix |
|---|---|---|
| `command not found` right after installing | The terminal was opened before the install | Close it and open a new one |
| `code` does not work | "Add to PATH" was not ticked | Reinstall VS Code with it ticked. On Mac: Command Palette → "Shell Command: Install 'code' command" |
| Python cannot find your key | The file is really `.env.txt` | Run `ls` and rename it to `.env` |
| Key is rejected | A space, quote or missing character | Paste it again with nothing around it |
| You closed the page before copying the key | It is shown only once | Delete that key and create a new one |
| Key uploaded to GitHub | No `.gitignore` | Delete the key at once, create a new one, add `.gitignore` |
| A Windows command fails on a Mac | Different system | Use the Mac version above, or ask an AI assistant to translate it |

## Interview questions

**1. What is the difference between an AI engineer and an ML researcher?**
A researcher creates or improves models, which needs deep maths and a lot of computing power. An AI engineer takes existing models and builds reliable products with them, using prompts, RAG, agents, evaluation and deployment. The AI engineer's work is closer to software engineering.

**2. When would you run a model locally, and when through a cloud API?**
Local is useful when data must not leave the machine, when there is no internet, or when you want no per-request cost and already have the hardware. A cloud API is better when you need a stronger model, have a weak machine, or must serve many users. The price is that you depend on the provider's limits, pricing and model retirements.

**3. Why keep API keys in `.env` and not in the code?**
Code gets shared through GitHub, screenshots and teammates, and anyone with the key can spend your quota. Keeping the key separate also lets each person or server use its own key without changing the code. `.env` must be listed in `.gitignore`.

**4. Your app broke because the provider retired a model. How would you prepare for that?**
Keep the model name in one setting instead of repeating it across files. Watch the provider's deprecation page, and keep a small set of test questions so that you can check a replacement quickly.

## Quick revision

- AI engineer = builds products **with** models. Researcher = builds the models.
- Ollama = tool to run models on your laptop. Groq = company that runs models in the cloud.
- uv = a faster pip that also manages projects and Python versions.
- PATH = the folders searched when you type a command. Reopen the terminal after installing anything.
- API key = password for code. Shown once. Lives in `.env`. Never on GitHub.
- Qdrant needs two values: the endpoint URL and the API key.
- Final check: `python`, `uv`, `git` and `code`, each with `--version`.

## Practice

1. Run the four version commands and write the results in your notebook.
2. Create the folder, `.env` and `.gitignore`. Then run `git init` and `git status`, and confirm that `.env` is **not** in the list.
3. Explain to a friend in under one minute what an AI engineer does, without using the words "model" or "API".
4. Open the Groq Limits page in your account and note your own requests per minute and per day.

## Sources and further reading

- [uv installation](https://docs.astral.sh/uv/getting-started/installation/) and [uv: Python versions](https://docs.astral.sh/uv/concepts/python-versions/)
- [Python downloads](https://www.python.org/downloads/) and [Python on Windows](https://docs.python.org/3/using/windows.html)
- [Groq deprecations](https://console.groq.com/docs/deprecations), [Groq rate limits](https://console.groq.com/docs/rate-limits), [Groq billing FAQ](https://console.groq.com/docs/billing-faqs)
- [Gemini pricing and free tier](https://aistudio.google.com/docs/pricing), [Gemini API keys](https://aistudio.google.com/docs/api-key)
- [OpenRouter limits](https://openrouter.ai/docs/api/reference/limits)
- [Qdrant: create a cluster](https://qdrant.tech/documentation/cloud/create-cluster/), [Qdrant Cloud quickstart](https://qdrant.tech/documentation/cloud-quickstart/)
- [Ollama documentation](https://docs.ollama.com)

---

← Previous: none (this is the first lesson) | [Next: Your first LLM call →](02-first-llm-call.md)
