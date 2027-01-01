# Lesson 30: Deployment

> **Video:** [Deployment Explained Like Never Before | AI Engineering Series](https://www.youtube.com/watch?v=gZT-ApWAw84) · 15:53 · **Code:** none (this is a concept lesson)

## In one minute

**Deployment** means moving your code from your laptop to a computer that is always on and that other people can reach. When more users arrive, you either take a bigger server (vertical scaling) or more servers (horizontal scaling). An AI app needs all of this plus extra care, because each answer is slow, costs money, can be attacked with plain words, and depends on another company's rate limits. Always set a spending limit, and never put API keys in your code.

## What you will learn

- What deployment, servers and scaling mean
- Vertical and horizontal scaling, and what a load balancer does
- Why an AI app is a chef and a normal app is a vending machine
- Rate limits on both sides: yours and the LLM provider's
- How to protect your keys and your bill
- Extra: a small production-style API, safe rollouts, and free places to deploy

## What is deployment? [[1:02]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=62s)

When you code, your app runs at `localhost` on your laptop. That has four problems:

| Problem | Why |
|---|---|
| It stops | Press Ctrl + C or close the laptop, and the app is gone |
| It needs you | Power and internet must stay on all day |
| It is small | A laptop has perhaps 8 CPU cores and 8 to 32 GB of RAM |
| Others cannot open it | `localhost` only works on your own machine |

**CPU cores** decide how many things can run at the same time. **RAM** is the working memory. If watching YouTube takes 25% of your CPU, your laptop cannot serve it to 200,000 people.

So you use a bigger computer, called a **server**. Google, Amazon, Microsoft and Akamai keep many of them in buildings called **data centres** and rent them out. This is **cloud computing**.

His short version: Ctrl + C your code from the laptop, Ctrl + V it on Google's "big laptop", and run it there.

```text
Laptop (localhost)  --copy the code-->  Server (always on, public address)  <--  users
```

What you get [[3:03]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=183s):

1. **A public address.** The server has a public IP address. **DNS** is the phone book that turns a name such as `google.com` into that address.
2. **It stays on.** The cloud company takes care of power and internet.
3. **Size.** At an earlier job he used servers with 256 cores and 1 TB of RAM.

It is not free. He gives the idea with example prices: about ₹10,000 for a small server and about ₹1 crore for the 256-core one. Treat these as illustrations, not as real quotes.

> **Extra (not in the video):** "Ctrl + C, Ctrl + V" is a picture. In practice you push the code to GitHub and the platform copies it, installs the packages and starts it. Many teams use **Docker**, which packs the code together with everything it needs, so that it runs the same way everywhere.

> **Extra (not in the video):** He says the cloud is guaranteed to be on 24/7, with very little downtime. Providers promise a percentage, not 100%. For a single EC2 server, AWS aims for at least 99.5% uptime. That allows up to 0.5% × 720 hours = 3.6 hours of downtime in a 30-day month. For more safety, run at least two servers in different places.

## Scaling [[6:04]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=364s)

**Scaling** means handling more users. Think of a restaurant with room for 10 people when 20 people arrive.

| | Vertical scaling | Horizontal scaling |
|---|---|---|
| Restaurant | Same building, more tables and cooks | Open a second, identical restaurant |
| Server | Change 16 GB to 32 GB | Add a second 16 GB server |
| Good | Simple, no code changes | No fixed upper limit, and one can fail |
| Bad | The biggest machine is a hard limit | You need a load balancer and shared data |

> **Correction:** He says a server of double size costs far more than double (₹10,000 becomes ₹40,000), as with TVs. Within one cloud server family, prices usually rise **in line** with size. AWS m7i servers in the US cost about $0.1008, $0.2016 and $0.4032 per hour for 8, 16 and 32 GB. Each step doubles both the size and the price. ([m7i.xlarge](https://www.devzero.io/instances/aws/m7i.xlarge), [m7i.2xlarge](https://www.devzero.io/instances/aws/m7i.2xlarge)) The real reasons to avoid endless vertical scaling are the hard limit, the restart when you change size, and the fact that one broken machine stops everything.

### Load balancing and shared data [[8:06]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=486s)

With two restaurants, Sita Hotel and Gita Hotel, two new problems appear:

1. **Who goes where?** Without help, everyone may enter Sita while Gita stays empty. So you place a person at the crossing who sends guests to each one. That person is the **load balancer**.
2. **They must share information.** A father is sent to Sita and his daughter to Gita, and neither restaurant knows about the other.

```mermaid
flowchart LR
    U[Users] --> LB[Load balancer]
    LB --> S1[Server 1]
    LB --> S2[Server 2]
    S1 --> DB[(Shared database)]
    S2 --> DB
```

> **Extra (not in the video):** The father and daughter problem is very real for chat apps. The LLM has no memory. If server 1 keeps the chat in its own RAM and the next message goes to server 2, the bot forgets everything. Store the chat history in a shared database or Redis (a fast shared memory), with an ID for each chat.

## What is different in AI deployment? [[9:07]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=547s)

Everything above still applies. But normal software is a **vending machine**: press the button for Lay's and Lay's comes out. An AI app is a **chef**: people can ask for anything, and the chef needs time to cook.

| | Vending machine (normal app) | Chef (AI app) |
|---|---|---|
| Speed | Almost instant | Seconds per answer |
| Cost of one more user | Almost nothing | Real money for each request |
| What users can ask | Only the buttons | Anything |
| How to attack it | Needs technical skill | Just type |

### 1. It is slow

Every LLM call takes time, so keep an eye on it. Show the answer while it is being written ([Lesson 9: streaming](09-streaming.md)), use a smaller model when it is good enough, and set a timeout.

### 2. Every request costs money [[11:09]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=669s)

If a thousand people sit on a sofa one after another, the sofa-maker pays nothing extra. With an LLM, each message costs money, so the bill grows in line with use.

> **Extra (not in the video):** A worked example with Groq's `openai/gpt-oss-20b` at $0.17 per million input tokens and $0.36 per million output tokens (checked 1 January 2027). One question uses 1,500 input and 300 output tokens:
>
> - One question: (1,500 × 0.17 + 300 × 0.36) / 1,000,000 = $0.000363
> - 1,000 users × 10 questions a day = 10,000 questions = **$3.63 a day, about $109 a month**
>
> A model that costs ten times more per token turns this into about $1,090. To save money: shorter prompts, a limit on output tokens, a smaller model, and **caching** (saving an answer and using it again for the same question).

### 3. It can be attacked with plain words [[12:09]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=729s)

Normal security is still needed. In addition, anyone can try to talk the AI into doing something wrong, such as "delete everything on this server". So check two things: what people may ask, and what the agent is **able** to do. This is the job of guardrails. See [Lesson 27](27-eval-observability-guardrails.md) and [Lesson 31](31-ai-security-red-vs-blue.md).

### 4. Rate limits on two sides [[13:09]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=789s)

A **rate limit** is a maximum number of requests in a period of time. Your app has one, and the LLM provider has its own.

His example: your interview platform can take 1,000 students a day, but the LLM provider allows 200 interviews a day.

```text
students who can finish = min(your limit, provider's limit) = min(1000, 200) = 200
left waiting            = 1000 - 200 = 800
```

So plan with the **smaller** number. Also count correctly: one interview may need 20 LLM calls, so 200 calls a day would be only 10 interviews.

> **Extra (not in the video):** When you go over the limit, the provider answers with HTTP status **429 Too Many Requests**. It may include a `Retry-After` header with the number of seconds to wait. Providers usually limit both requests and tokens, per minute and per day. If you get a 429, do not retry at once. Wait longer each time (1 s, 2 s, 4 s) and add a little randomness, so that all users do not retry at the same moment. This is called **exponential backoff with jitter**.

### 5. Set a maximum spend [[14:09]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=849s)

Imagine that you sleep, someone sends endless requests to your agent, and you wake up to an LLM bill of ₹2 crore. Set a limit such as "not more than ₹1 lakh a day". When it is reached, the app stops calling the LLM. A few unhappy users are better than a bill you cannot pay.

> **Extra (not in the video):** Set it in two places. Use the spending limit in the provider's dashboard, if it has one, and count the cost in your own code, as in the example below.

### 6. Protect your API keys [[14:09]](https://www.youtube.com/watch?v=gZT-ApWAw84&t=849s)

Never write a Groq or Gemini key in your code. Keep it in `.env` on your laptop and add `.env` to `.gitignore`. On the server, use the platform's "environment variables" or "secrets" page. Never put a key in website JavaScript, because every visitor can read it. If a key leaks, delete it and create a new one. Removing it from the latest commit is not enough, because Git keeps the history.

## Full example

> **Extra (not in the video):** He shows no code here. This small API puts the ideas together: a key check, a rate limit, an input limit, a daily budget, a timeout, retries with backoff, a fallback model and a health check.

Setup: `uv add fastapi uvicorn groq python-dotenv`. In `.env`, set `GROQ_API_KEY=...` and a long random `APP_KEY=...` (the key that your own users send).

```python
"""A small production-style AI API.   Run: uv run uvicorn main:app --reload"""
import os, random, secrets, time
from collections import defaultdict, deque

from dotenv import load_dotenv
from fastapi import Depends, FastAPI, Header, HTTPException
from groq import APIConnectionError, APITimeoutError, Groq, RateLimitError
from pydantic import BaseModel, Field

load_dotenv()
MODELS = ["openai/gpt-oss-20b", "openai/gpt-oss-120b"]   # second one is the fallback
PRICE_IN, PRICE_OUT = 0.33, 0.71      # dollars per 1M tokens, the dearer of the two models
MAX_OUTPUT_TOKENS = 500
REQUESTS_PER_MINUTE = 5               # per user
DAILY_BUDGET_USD = 1.00               # for the whole app

app = FastAPI()
recent = defaultdict(deque)           # user key -> times of recent requests
spend = {"day": "", "usd": 0.0}       # use Redis or a database once you run two servers

class Question(BaseModel):
    text: str = Field(min_length=1, max_length=2000)     # input check: no giant prompts

def check_user(x_api_key: str = Header()):
    """Authentication: who is calling?"""
    if not secrets.compare_digest(x_api_key.encode(), os.environ["APP_KEY"].encode()):
        raise HTTPException(401, "Wrong API key")
    now, times = time.time(), recent[x_api_key]
    while times and now - times[0] > 60:
        times.popleft()
    if len(times) >= REQUESTS_PER_MINUTE:
        raise HTTPException(429, "Too many requests", headers={"Retry-After": "60"})
    times.append(now)

def check_budget():
    today = time.strftime("%Y-%m-%d")
    if spend["day"] != today:
        spend.update(day=today, usd=0.0)
    if spend["usd"] >= DAILY_BUDGET_USD:
        raise HTTPException(503, "Daily AI budget is used up. Try again tomorrow.")

def ask_llm(text, tries=3):
    client = Groq(timeout=20, max_retries=0)              # we do our own retries below
    for model in MODELS:
        for attempt in range(tries):
            try:
                r = client.chat.completions.create(
                    model=model, max_completion_tokens=MAX_OUTPUT_TOKENS,
                    messages=[{"role": "user", "content": text}])
                return r.choices[0].message.content, r.usage.prompt_tokens, r.usage.completion_tokens
            except (RateLimitError, APITimeoutError, APIConnectionError):
                time.sleep(random.uniform(0, 2 ** attempt))   # wait up to 1 s, 2 s, 4 s
    raise HTTPException(503, "The AI service is busy. Please try again.")

@app.get("/health")
def health():
    return {"status": "ok"}           # no LLM call here: health checks run all day

@app.post("/ask", dependencies=[Depends(check_user), Depends(check_budget)])
def ask(question: Question):
    answer, t_in, t_out = ask_llm(question.text)
    spend["usd"] += (t_in * PRICE_IN + t_out * PRICE_OUT) / 1e6
    return {"answer": answer, "spent_today_usd": round(spend["usd"], 6)}
```

I tested it with the LLM replaced by a fixed reply, so the protection is tested but no real LLM call was made. Real output, with long error details shortened:

| Request | Status | Answer |
|---|---|---|
| `GET /health` | 200 | `{"status": "ok"}` |
| `/ask` without a key | 422 | `Field required` |
| `/ask` with a wrong key | 401 | `Wrong API key` |
| `/ask`, requests 1 to 5 | 200 | `Hello!` |
| `/ask`, request 6 in the same minute | 429 | `Too many requests` |
| `/ask` after the budget is used up | 503 | `Daily AI budget is used up. Try again tomorrow.` |
| `/ask` with 2,001 characters | 422 | `String should have at most 2000 characters` |

When the first model always answered 429, the app waited three times (0.46 s, 0.54 s and 3.34 s in this run, because the waits are random) and then used the fallback model.

What the code leaves out: it keeps its counters in memory. They disappear on restart, and two servers would each have their own. Use Redis or a database for a real product.

## Extra: where to deploy for free

> **Extra (not in the video):** He says he will try Render in a later video. These limits were checked on 1 January 2027 and change often.

| Platform | Free plan | Watch out for |
|---|---|---|
| [Render](https://render.com/docs/free) | 750 hours a month, 0.1 CPU, 512 MB RAM | Sleeps after 15 minutes without visitors. Waking takes about a minute. Local files are lost. Free Postgres expires after 30 days |
| [Railway](https://docs.railway.com/reference/pricing/plans) | $5 of usage a month, no card, up to 1 vCPU and 0.5 GB RAM | $5 is a small amount, so a busy app will need a paid plan |
| [Hugging Face Spaces](https://huggingface.co/docs/hub/spaces-overview) | Static pages, and up to 2 Gradio apps on shared GPUs (ZeroGPU) | Docker apps, such as this FastAPI one, now need a paid plan. Older tutorials say they are free |

The slow first visit after sleeping is called a **cold start**.

To deploy the example on Render:

1. Push the code to GitHub with a `requirements.txt`, but without `.env`.
2. In Render, create a **Web Service** and connect the repository.
3. Build command: `pip install -r requirements.txt`
4. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Add `GROQ_API_KEY` and `APP_KEY` on the Environment page.
6. Open `https://<your-app>.onrender.com/health`.

`0.0.0.0` means "accept visitors from outside". With the default `127.0.0.1`, only the server itself could open the app.

## Extra: releasing a new prompt or model safely

> **Extra (not in the video, listed in its description):** Changing one sentence in a prompt can break an AI app, so treat prompts like code.

| Step | What you do |
|---|---|
| Versioning | Save each prompt and model name in Git, so that you can go back |
| Evals | Run your test cases on the new version |
| Staging | Try it on a private copy of the app |
| Shadow test | Send real questions to both versions. Users see only the old answer |
| Canary release | Give the new version to a few users, perhaps 5%. Watch errors and cost |
| A/B test | Two groups get two versions. Compare which one does better |
| Rollback | Go back to the old version at once if something is wrong |

A canary asks "is it safe?". An A/B test asks "is it better?".

## Extra: why a 256-core server still struggles with an LLM

> **Extra (not in the video, listed in its description):** To write one token, the model must read nearly all its weights (its learned numbers) from memory. So the speed depends mostly on how fast memory can be read. A GPU (graphics processor) has much faster memory than a normal server's CPU. That is why most apps call an API such as Groq or Gemini instead of running a large model themselves. Your own server then only needs to be small.

## Common mistakes

- **Putting the API key in code or in GitHub.** Use environment variables.
- **Having no spending limit.** One attacker or one endless loop can empty your account.
- **Counting users instead of LLM calls** when you plan for rate limits.
- **Retrying at once after a 429.** It makes the problem worse.
- **Keeping chats in the server's memory.** They are lost on restart or with a second server.
- **Calling the LLM in the health check.** It runs all day, and you pay each time.
- **Changing a prompt directly in production** without running evals.

## Interview questions

These come from the **video description**. The answers are mine.

**1. How is deploying an AI app different from deploying a normal web app?**
Everything a web app needs is still needed: servers, scaling and security. In addition, answers are slow, each request costs money, output can change from run to run, users can attack with plain text, and you depend on an outside provider. So you add streaming, budgets, evals, guardrails and fallbacks.

**2. How do you keep chat memory when the LLM and HTTP are both stateless?**
Stateless means that each request starts fresh. Store the messages in a database under a chat ID. For each new message, load the recent history, send it with the question, and save the reply. Long chats are cut or summarised to control the cost.

**3. Why do we stream LLM responses?**
The full answer takes seconds, but the first words are ready early. Streaming shows them at once, so the user waits less before reading. The total time does not change.

**4. The provider returns a 429 error. What do you do?**
Wait for the time in `Retry-After`, or use exponential backoff with jitter, and stop after a few tries. If it still fails, use a fallback model or show a clear message. If it happens often, reduce tokens, cache, queue requests or ask for a higher limit.

**5. How would you safely roll out a new prompt or model?**
Put it under version control, run the evals, and try it in staging. Then give it to a small share of users and compare errors, cost and quality with the old version. Increase the share step by step, and keep a fast rollback ready.

**6. Where should you store your LLM API key?**
In environment variables or a secrets manager on the server. Never in the code, in Git or in the browser. Use different keys for development and production, and replace a key if it leaks.

**7. What is the difference between authentication and authorization?**
Authentication asks who you are, for example by login. Authorization asks what you are allowed to do. In a college app, a student and a teacher are both logged in, but only the teacher may change marks.

**8. Vertical or horizontal scaling: which one do you choose? (extra)**
Start with one modest server and make it bigger while that is easy. Move to several servers when you reach the limit or need the app to survive a failure. AI apps mostly wait for the LLM provider, so the provider's rate limit is often the real limit, and more servers will not help with that.

## Quick revision

| Term | Remember |
|---|---|
| Deployment | Code moves from the laptop to an always-on server |
| Server | A big computer in a data centre |
| DNS | Turns a website name into an IP address |
| Vertical scaling | A bigger server. Has a limit |
| Horizontal scaling | More servers. Needs a load balancer and shared data |
| Vending machine and chef | Normal app and AI app |
| Rate limit | Plan with the smaller one: yours or the provider's |
| 429 | Too many requests. Wait longer each time |
| Budget cap | Stop calling the LLM when the daily limit is reached |
| API key | In environment variables, never in code |

## Practice

1. Run the example and send six requests within one minute. Check that the sixth one gets a 429.
2. Your app has 500 users a day, and each one makes 8 LLM calls. The provider allows 1,000 calls a day. How many users can you serve? (Answer: 125.)
3. Calculate the monthly cost for 200 users, 5 questions a day, 2,000 input and 400 output tokens, with the prices used above. (Answer: about $14.52 for 30 days.)
4. Deploy the example on Render. Leave it alone for 20 minutes, then time the first request.

## Sources and further reading

- [Render: deploy a FastAPI app](https://render.com/docs/deploy-fastapi) and [free plan limits](https://render.com/docs/free)
- [Railway: pricing plans](https://docs.railway.com/reference/pricing/plans)
- [Hugging Face: Spaces overview](https://huggingface.co/docs/hub/spaces-overview)
- [Groq: models and prices](https://console.groq.com/docs/models) and [rate limits](https://console.groq.com/docs/rate-limits)
- [MDN: 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429)
- [AWS: exponential backoff and jitter](https://aws.amazon.com/blogs//architecture/exponential-backoff-and-jitter/)
- [AWS: compute service level agreement](https://aws.amazon.com/ec2-sla/)
- [Google SRE Workbook: canarying releases](https://sre.google/workbook/canarying-releases/)
- [AI Hardware Accelerators for LLMs: the memory wall](https://arxiv.org/pdf/2608.28048)

← [Previous: Eval, observability and guardrails practical](29-eval-observability-guardrails-practical.md) | [Next: AI security, red vs blue](31-ai-security-red-vs-blue.md) →
