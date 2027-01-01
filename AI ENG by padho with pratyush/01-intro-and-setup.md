# Lesson 1: What an AI engineer does, the course roadmap, and your setup

> **Video:** [Episode 01: Intro + Setup](https://www.youtube.com/watch?v=ruxb9RjAv4E) · 25:14
> **Also covered here:** the short course trailer, [I Will Make You An AI Engineer In 10 Weeks](https://www.youtube.com/watch?v=ahaLgJr3HcU) · 4:16
> **Code:** none for this lesson. The course repo is [padho_with_pratyush_Ai_Enginner](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner).

## In one minute

An AI engineer builds products with existing AI models; they do not train new models from scratch. This course teaches that job in about eight weeks, with no heavy maths, working backwards from what interviewers ask. This lesson has one practical goal: prepare your laptop. You install Python, VS Code, Git and uv, create free accounts on Groq (to call an AI model) and Qdrant (to store data for search), and save the secret keys in a file called `.env`. Nothing here is hard, but every later lesson depends on it.

## What you will learn

- What "AI engineer" means, and how it differs from an AI researcher
- What the course covers, and in what order
- Why the course uses a cloud model (Groq) and not a model on your own laptop
- How to install and check Python, VS Code, Git and uv
- How to create Groq and Qdrant keys and keep them safe in `.env`
- Which details have changed since the video was recorded

## What is an AI engineer?

*Trailer, [1:02](https://www.youtube.com/watch?v=ahaLgJr3HcU&t=62s)*

People mix up two different jobs:

| | AI researcher | AI engineer |
|---|---|---|
| Main work | Creates new models | Builds products that use existing models |
| Where | Model companies such as Anthropic or OpenAI | Almost any company that wants AI in its product |
| Usual background | PhD, many years of research | Software development |
| Needs deep maths? | Yes | Not to get started |
| Example task | Train the next Claude model | Build a support bot that answers from company documents |

His point: a company like Anthropic does not hire a fresh B.Tech graduate to design its next model. Thousands of other companies need people who can take a ready model, connect it to their data and ship a working product. That second job is the one this course prepares you for.

**An everyday comparison (mine):** a car maker designs engines. A taxi company does not. It buys cars and builds a good service around them. The AI engineer works at the "taxi company".

## Why this course is different

*[0:01](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=1s)*

He says most AI courses fall at one of two extremes:

1. **Too much maths.** They start with transformer internals, backpropagation and PyTorch. That is useful for research, but many beginners give up. In the trailer he says this happened to him with Andrew Ng's machine learning course: the formulas arrived and his interest went.
2. **Too shallow.** "Build a chatbot in 10 minutes." You press the buttons the teacher presses and it works, but you cannot say *why* it works, so you cannot answer a single interview question about it.

This course aims for the middle. He calls it **reverse-engineered**: they looked at what is asked in fresher and early-career AI interviews, and made lessons to answer those questions.

He is also honest about limits. In the trailer he says he cannot promise a job, a certificate or a salary. He promises only to teach what he has understood, in easy language.

## Who it is for, and what you need

*[2:02](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=122s) to [5:03](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=303s)*

**For:** college students, working professionals with one to three years of experience who want to switch, and people in service companies who want to join AI projects.

**Not for:** people who want a PhD, or the maths behind deep learning.

**You need:** a laptop, an internet connection, a notebook for handwritten notes, and basic Python. Basic means variables, lists, tuples, dictionaries, loops and functions. If Python is new to you, he suggests the Python part of his "DSA basics in four days" playlist, which he estimates at a little over one hour in total.

## The roadmap

*[5:03](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=303s)*

He expects roughly 40 to 45 episodes of 30 to 60 minutes each. The week-by-week plan below is from the video description.

| Week | Topic | In plain words |
|---|---|---|
| 1 | LLM fundamentals and APIs | Talk to an AI model from Python |
| 2 | Prompt engineering, structured outputs | Ask well, and get clean data back |
| 3 | RAG foundations | Let the model answer from your documents |
| 4 | Advanced RAG, evaluation | Make those answers better, and measure them |
| 5 | Agents and tool use | Let the model take actions, not only talk |
| 6 | LangGraph, MCP, multi-agent | Organise bigger agent systems |
| 7 | Observability, guardrails, security | Watch it, limit it, protect it |
| 8 | Deployment, fine-tuning, capstone | Put it online for real users |
| Bonus | Interview and resume preparation | |

Do not worry if these words mean nothing yet. He says the same: on day one you only need a picture of where you are going.

**Extra (not in the video):** a mini-glossary for the words above.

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

*[6:05](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=365s)*

Many courses use **Ollama**, which runs a model on your own computer. It is free, but a model needs a lot of memory and works best with a good graphics card. He has a gaming laptop, so it works for him. On a 4 GB or 8 GB student laptop it will be very slow, or will not run.

So the course uses **Groq**, a company that runs models on its own servers. Your laptop only sends a small text request and receives text back, so the laptop's power does not matter.

```
LOCAL (Ollama)                    CLOUD (Groq)
your laptop                       your laptop          Groq's servers
+--------------------+            +-----------+        +-----------+
| your code          |            | your code | -----> | the model |
| + the whole model  |            |           | <----- |           |
| (needs lots of RAM)|            +-----------+  text  +-----------+
+--------------------+
```

> **Correction:** he describes Ollama as "a free LLM", like ChatGPT. Ollama is not a model. It is a *tool* that downloads and runs open models such as Llama, Gemma or Qwen ([Ollama docs](https://docs.ollama.com)). Compare a music player with a song: Ollama is the player, the model is the song.

Also do not confuse **Groq** (with a q, the company used here) with **Grok** (with a k, xAI's chatbot). Auto-captions mix them up constantly.

## Setup, step by step

*[10:07](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=607s) onwards.* He works on Windows, because he says most of his students do. Mac and Linux commands are added below.

He also gives one piece of advice to keep for the whole course: **do not fear errors.** Close the window and try again. If it still fails, paste the exact error into ChatGPT or Claude along with your operating system.

### 1. Python

*[10:07](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=607s)*

Download it from [python.org/downloads](https://www.python.org/downloads/) and run the installer. In the video a terminal window asks a few Y/N questions, and he answers `Y` to nearly all of them. His version was 3.14.6.

Check it in a **new** terminal (Windows: press `Win + R`, type `powershell`, press Enter):

```bash
python --version
```

**Update (January 2027):** the newest Python is 3.15.3. You do not need to match his version exactly, because uv (step 4) can fetch the version a project asks for. On Windows, python.org now offers the "Python install manager"; that is where the Y/N questions come from. On a Mac the command may be `python3`.

### 2. VS Code

*[12:10](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=730s)*

VS Code is the editor where you write code. Download it from [code.visualstudio.com](https://code.visualstudio.com/). During installation on Windows, **keep "Add to PATH" ticked.**

**What is PATH, and why does he insist on it?** PATH is a list of folders your computer searches when you type a command. If VS Code's folder is not on the list, typing `code` gives "command not found", even though the program is installed.

Then open the Extensions panel and install three extensions, all published by Microsoft:

- **Python**: run and debug Python files
- **Pylance**: autocomplete and error hints
- **Jupyter**: run notebooks, where code runs in small cells

### 3. Git and GitHub

*[14:10](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=850s) and [17:15](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=1035s)*

**Git** records the history of your code on your computer. **GitHub** is a website that stores a copy online so that you can share it. Install Git from [git-scm.com](https://git-scm.com/), create a GitHub account, then tell Git who you are:

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
```

Use the same email as your GitHub account. The last command should show both values.

At the end of the video he mentions setting a "username and password" in Git. These commands set a **name and an email** only. Git never asks you to store a password here; you sign in to GitHub separately the first time you push.

### 4. uv

*[16:12](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=972s)*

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

The reopening matters: a terminal reads PATH only when it starts, so the old window does not know about the new program. He had 0.11.26. The current docs show 0.14.0, and any recent version works for this course.

### 5. Windows Terminal (optional)

*[17:15](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=1035s)*

A nicer terminal window with tabs, free in the Microsoft Store. You can skip it.

### 6. Groq account and API key

*[18:16](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=1096s)*

An **API key** is a long secret string that tells a service who is calling. Treat it exactly like a password.

1. Open [console.groq.com](https://console.groq.com) and sign in with Google.
2. Go to **API Keys**, then **Create API Key**.
3. Give it any name.
4. **Copy it now.** It is shown only once. If you lose it, you must create a new one.

### 7. Qdrant account, cluster and API key

*[19:16](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=1156s)*

**Qdrant** is a vector database. You will not use it until the RAG weeks. A **cluster** is your own running copy of the database on their servers.

1. Open [cloud.qdrant.io](https://cloud.qdrant.io) and sign in with Google.
2. Create a **free** cluster. Any name, default AWS option.
3. Copy **two** things: the **API key** (shown only once) and the **cluster endpoint**, which is the web address of your database.

> **Correction (it has changed):** he promises that you never need a credit card for this course. Qdrant's current docs say you must **add a credit card on the Billing Details screen to create a free cluster**, and that you will not be charged ([Qdrant: Create a Cluster](https://qdrant.tech/documentation/cloud/create-cluster/)). If you do not want to add a card, skip this step for now. Nothing in weeks 1 and 2 needs Qdrant, and [lesson 13](13-qdrant-vector-database.md) is where it is first used properly.

There is a second reason to wait. An unused free cluster is **suspended after 1 week and deleted after 4 weeks** of inactivity. If you create it today and reach the RAG lessons next month, it may be gone.

### 8. Folder and `.env` file

*[21:17](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=1277s)*

Keys must not be written inside your code, because you share code. They go in a separate file named `.env`. The values in it are called **environment variables**.

Windows PowerShell:

```powershell
cd C:\Users\$env:USERNAME
mkdir padho-with-pratyush
cd padho-with-pratyush
notepad .env
mkdir week1
```

Mac / Linux:

```bash
cd ~
mkdir padho-with-pratyush
cd padho-with-pratyush
touch .env
mkdir week1
```

Put this in `.env`, with your own values, and save:

```env
GROQ_API_KEY=paste_your_groq_key_here
QDRANT_URL=paste_your_cluster_endpoint_here
QDRANT_API_KEY=paste_your_qdrant_key_here
```

His rules: no spaces around `=`, no quotes, no commas, no full stop at the end. (The variable names are your choice, but your code must use exactly the same names.)

Finally, in VS Code choose **File → Open Folder** and open `padho-with-pratyush`. You should see `week1` and `.env`:

```
padho-with-pratyush/
├── .env        <- secrets, never shared
└── week1/      <- your code goes here
```

### 9. Final check

*[24:17](https://www.youtube.com/watch?v=ruxb9RjAv4E&t=1457s)*

```bash
python --version
uv --version
git --version
code --version
```

If all four print a version, you are ready.

**Extra (not in the video): a safer setup for your keys**

- He suggests parking the new key in Notepad or WhatsApp for a few minutes. Avoid WhatsApp: the key then sits in a chat history and in backups. Paste it straight into `.env`, or use a password manager.
- Create a file named `.gitignore` next to `.env`, containing these two lines. Git will then never upload them:

  ```gitignore
  .env
  .venv/
  ```

- If a key ever leaks, delete it in the provider's console and create a new one. Removing it from your latest code is not enough, because Git keeps the history.

## Free tiers today

Free limits change often. These were checked on 1 January 2027. He sets up only Groq and Qdrant in the video; Gemini and OpenRouter are listed in the description.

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

> **Important change:** the model used throughout the videos, `llama-3.3-70b-versatile`, was shut down for free and developer accounts on **16 August 2026** ([Groq deprecations](https://console.groq.com/docs/deprecations)). These notes use `openai/gpt-oss-120b`, one of the replacements Groq recommends. Only the model name changes; the code works the same way.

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

He asks no interview questions in this lesson. These are mine.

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
