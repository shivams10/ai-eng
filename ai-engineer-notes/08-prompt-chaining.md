# Lesson 8: Prompt chaining

## In one minute

Prompt chaining means splitting one big task into small steps. Each step gets its own short prompt and its own LLM call, and the output of one step becomes input for a later one. You can then check every step separately, fix only the broken one, and use a cheap model for the easy steps. It differs from ReAct in who decides: in a chain **you** fix the steps in advance, while in ReAct the **LLM** chooses them. This lesson builds a chain that compares a resume with a job description, and a very common bug shows why separate steps help.

## What you will learn

- What prompt chaining is, and the "build a house" way to picture it
- Four reasons to use it: debugging, modularity, different models, re-running steps
- How chaining differs from ReAct
- How to code a resume-matching chain
- How to find a bug in a chain (a missing `f`)
- When *not* to chain

## What prompt chaining is

So far, each lesson used one prompt and got one output. Work in a company is rarely that small. A resume checker, for example, has to read a resume, extract skills, compare them with a job description and give a score.

There are two ways to handle a big task. Think of building a house.

**Way 1: one giant prompt.** "Buy land, draw the plan, get the permit, dig, build the rooms, paint." Send everything and hope a finished house comes back.

**Way 2: a chain.** One prompt for buying land. Its result (the location and size of the plot) goes into the prompt for drawing the plan. The plan goes into the next prompt, and so on.

Way 2 is **prompt chaining**: one prompt does one job, and its answer is used in a later prompt, until you reach the final answer.

## The resume example as a chain

A **JD** (job description) is the text that lists what a job needs.

```mermaid
flowchart LR
    R[Resume] --> A[1: extract candidate skills]
    J[JD] --> B[2: extract required skills]
    A --> C[3: match and score]
    B --> C
    C --> D{4: score above 60?}
    D -- yes --> E[Ask HR to interview]
    D -- no --> F[Send rejection email]
```

| Step | Input | Its only job | Output |
|---|---|---|---|
| 1 | Resume | Extract the candidate's skills | A skills list |
| 2 | JD | Extract the required skills | A skills list |
| 3 | Both lists | Match them and give a score | 1 to 100 |
| 4 | Score | Decide: interview or reject | An action |

Each step receives only what it needs. Step 3 never sees the full resume.

Step 4 needs no LLM. "Is the score above 60?" is an exact rule, and a normal `if` in Python is free, instant and never wrong. Use LLM calls for language, and code for rules and maths. Also, for a real hiring tool, let a person review rejections.

## Why not one big prompt?

### 1. Debugging

**Debugging** means finding and fixing the cause of a wrong result. This is the main reason to use a chain.

Suppose a candidate named Aman gets a score of 30 and a rejection email. Aman calls HR: "My resume matches this job. Why 30?" HR comes running to you. What went wrong?

- The PDF was not read properly.
- Aman's skills were not extracted.
- The JD's skills were not extracted.
- The matching or the scoring was wrong.
- The final condition was reversed.

With one giant prompt you see only "30", and any of these could be the cause. With a chain you print each step's output and check in order: step 1 fine, step 2 fine, step 3 wrong. Now you know where to work.

The house version: if one person bought the land, drew the plan and built everything, and the house is bad, what exactly do you blame them for? With separate specialists you can check each person's work.

### 2. Modularity

**Modularity** means the system is made of separate parts that can be changed separately. If step 3 has a bug, you change only the prompt or function of step 3. The steps that work stay untouched, so you don't break them by accident.

### 3. Different models for different steps

Companies pay per token, and a strong model costs more per token whether it does hard or easy work. In one giant prompt, one model does everything. In a chain you can choose:

| Step | Difficulty | Model |
|---|---|---|
| Read a messy resume and extract skills | Harder | Strong, expensive |
| Compare two short lists | Easy | Small, cheap |
| Write a short email | Easy | Small, cheap |

It is like asking for help at college. Ask the top student your hard doubts. To find the best golgappas nearby, ask anyone. Don't spend the expert's time on it.

### 4. Re-run and improve one step

If extraction is weak, you can run only that step again and again while you improve its prompt. The rest of the chain does not have to run.

## Chaining vs ReAct

Both pass results from one step to the next, so they look alike. The difference is **who decides the steps**.

| | Prompt chaining | ReAct |
|---|---|---|
| Who decides the next step | You, the developer, in code | The LLM, while running |
| Order of steps | Fixed in advance | Can change for every request |
| What you write | One prompt per step | Tools, plus one prompt with the rules |
| House example | "Today, only buy the land. Then bring me the plan." | "Here are the tools. Build a house." |
| Easier to | Predict, test and debug | Use on open-ended requests |
| Choose it when | You know the steps | The steps depend on the question |

> **Going deeper:** Anthropic uses the words **workflow** for systems where the steps follow fixed code paths, and **agent** for systems where the LLM directs its own steps ([Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)). Prompt chaining is a workflow. Their advice is to find the simplest solution that works and add complexity only when needed.

## Building it: a first version

Start with a simple design in one file, `chain.py`:

- `RESUME` and `JD` are plain text in the file. The made-up candidate is Rahul Sharma, a developer with 3 years of experience.
- `ask_llm(system_prompt, user_prompt)` is one helper function that every step uses.
- Three step functions (read the resume, read the JD, match) each hold their own system prompt and call `ask_llm`.
- A short wait of 2 seconds between calls helps to avoid the rate limit.

One good line for the extraction prompts is "Do not invent any skills by yourself". Without it, the model may add skills that usually go together, such as AWS next to Docker.

### A common bug, step by step

Suppose the first run fails: step 3 replies "please provide the job description and the candidate's details". This is how to find the cause:

1. Print a message at the start of each step. All three steps run.
2. Print the output of step 1. It says that no resume was provided. So the problem is in step 1, not in step 3, where the error showed up.
3. Look at step 1's prompt. The variable is inside a normal string, not an **f-string**.
4. Add the `f`, save the file and run again. If nothing changes, check that the file was really saved.

```python
RESUME = "Python, FastAPI"

print("Extract skills from: {RESUME}")   # normal string: the name is sent
print(f"Extract skills from: {RESUME}")  # f-string: the value is sent
```

Real output:

```text
Extract skills from: {RESUME}
Extract skills from: Python, FastAPI
```

Python gives no error here. The model simply receives the text `{RESUME}`. This mistake is very common, and printing the final prompt reveals it at once.

> **Common misconception:** If a value does not reach the prompt, it must be because Python functions cannot see global variables (variables defined outside any function). In fact, Python functions *can* read global variables. The only cause here is the missing `f`. Passing values as parameters is still the better style, because each step then shows clearly what it needs ([Python FAQ](https://docs.python.org/3/faq/programming.html#what-are-the-rules-for-local-and-global-variables-in-python)).

### Improving one step

In a test run after the fix, the chain worked, but the comparison was confusing: Git was listed as "non-matching" although Rahul knows Git. The extraction steps were also returning extra sentences.

The repair did not touch step 3. It added an output format to steps 1 and 2: "Return only comma-separated skills, no other filler information". The next result was clear:

| Skill in the JD | Rahul has it? |
|---|---|
| Python | Yes |
| FastAPI | Yes |
| Django | No |
| PostgreSQL | No (he knows MySQL) |
| Docker | Yes |
| AWS | No |
| REST APIs | Yes |

That is 4 of 7, plus Git as an extra skill. The model gave a final score of **60** and called him a fair fit. The lesson: step 3 looked wrong, but the repair belonged in steps 1 and 2.

### What this chain still gets wrong

Look at the JD again. It says "FastAPI **or** Django" and "2+ years of experience".

- Step 2 turned this into a flat list: `..., FastAPI, Django, ...`. The word "or" was lost, so Rahul lost marks for Django although FastAPI is enough. Counted correctly, he matches 4 of **6** requirements (67%), not 4 of 7 (57%).
- Step 1 returns only skills, so his 3 years of experience never reached step 3, although the JD asks for it.
- The score of 60 came from a model "adding a few points". Run it again and you may get another number. And with the rule "above 60", a score of exactly 60 is a rejection.

This is the main risk of chaining: **a later step can only use what the earlier step passed on.** When you design a chain, ask for each arrow: does this output keep everything the next step needs?

## The costs, and when not to chain

| Cost | Example |
|---|---|
| More waiting | 4 calls of 2 seconds, one after another, take 8 seconds |
| Errors add up | If each of 4 steps is right 95% of the time, all four are right 0.95⁴ ≈ 81% of the time |
| More tokens | Instructions and passed-on results are sent again in each call |

Two ways to reduce these costs:

- **Add a gate.** A gate is a check in code between steps, for example "did step 1 return at least one skill?". If not, stop or retry, so that a bad result does not travel further.
- **Run independent steps at the same time.** Steps 1 and 2 don't need each other, so they can run in parallel. Step 3 must wait for both.

Use a single prompt when the task is small, or when one call already gives good results. Use a chain when the steps are clear and fixed, and you want to check the results in between.

### Routing: a chain that branches

A chain can also branch. A support router is a good example: the first call classifies the message, and then code picks a specialist prompt.

```python
SPECIALISTS = {
    "billing": "You are a billing specialist. Explain charges clearly.",
    "technical": "You are a technical support engineer. Give numbered steps.",
    "feature": "You are a product manager. Thank the user and note the request.",
}

def route(message, ask_llm):
    label = ask_llm(
        "Classify the message. Return one word: billing, technical or feature.",
        message,
    ).strip().lower()
    specialist = SPECIALISTS.get(label, "You are a support agent. Ask one question.")
    return ask_llm(specialist, message)
```

You still decide every possible path, so this is a chain and not an agent.

## Full example

This version repairs the weak points above: steps 1 and 2 return JSON, alternatives such as "FastAPI or Django" stay together, experience is passed on, there is a gate, and Python calculates the score.

> **Model note:** Many older tutorials use `llama-3.3-70b-versatile`. Groq retired it on 16 August 2026 for free and developer accounts and recommends `openai/gpt-oss-120b` ([Groq deprecations](https://console.groq.com/docs/deprecations)), so these notes use that.

```python
import json
import os
import time

from dotenv import load_dotenv
from groq import Groq

MODEL = "openai/gpt-oss-120b"

JD = """
We are hiring a Backend Python Developer.
Requirements: strong Python, FastAPI or Django, PostgreSQL, Docker, AWS,
REST APIs, 2+ years of experience.
"""

RESUME = """
Name: Rahul Sharma
Experience: 3 years as a Software Developer.
Skills: Python, FastAPI, MySQL, Docker, REST APIs, Git
Projects: Built a food delivery backend using FastAPI and MySQL.
"""

def ask_llm(client, system_prompt, user_prompt, as_json=False):
    """One helper for every step of the chain."""
    options = {"response_format": {"type": "json_object"}} if as_json else {}
    response = client.chat.completions.create(
        model=MODEL,
        temperature=0,
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_prompt},
        ],
        **options,
    )
    return response.choices[0].message.content

def step1_read_resume(client, resume):
    text = ask_llm(
        client,
        "You are an HR assistant. Extract facts from the resume. Do not invent "
        'anything. Return JSON: {"skills": ["..."], "years": number}',
        f"Resume:\n{resume}",  # the f matters
        as_json=True,
    )
    return json.loads(text)

def step2_read_jd(client, jd):
    text = ask_llm(
        client,
        "You are an HR assistant. Extract the requirements from the job "
        "description. Do not invent anything. Each requirement is a list of "
        'alternatives, so "X or Y" becomes ["X", "Y"]. Return JSON: '
        '{"skills": [["Python"], ["X", "Y"]], "min_years": number}',
        f"Job description:\n{jd}",
        as_json=True,
    )
    return json.loads(text)

def step3_score(candidate, job):
    """No LLM here: matching and maths are exact rules."""
    have = {skill.lower() for skill in candidate["skills"]}
    matched, missing = [], []
    for options in job["skills"]:
        found = any(option.lower() in have for option in options)
        (matched if found else missing).append(" or ".join(options))
    return {
        "score": round(100 * len(matched) / len(job["skills"])),
        "matched": matched,
        "missing": missing,
        "experience_ok": candidate["years"] >= job["min_years"],
    }

def step4_verdict(client, result):
    return ask_llm(
        client,
        "You are an HR assistant. Write a two-sentence verdict for the recruiter. "
        "Use only the facts given.",
        json.dumps(result),
    )

def run_chain(client, resume, jd, wait=2):
    candidate = step1_read_resume(client, resume)
    print("STEP 1:", candidate)
    time.sleep(wait)

    job = step2_read_jd(client, jd)
    print("STEP 2:", job)
    time.sleep(wait)

    if not candidate["skills"] or not job["skills"]:  # the gate
        raise ValueError("Extraction returned no skills. Check steps 1 and 2.")

    result = step3_score(candidate, job)
    print("STEP 3:", result)

    print("STEP 4:", step4_verdict(client, result))
    print("DECISION:", "interview" if result["score"] >= 60 else "human review")
    return result

if __name__ == "__main__":
    load_dotenv()
    api_key = os.getenv("GROQ_API_KEY")
    if not api_key:
        raise ValueError("GROQ_API_KEY is missing from .env")
    run_chain(Groq(api_key=api_key), RESUME, JD)
```

This was run without an API key, using a stand-in client. The outputs of steps 1, 2 and 4 were prepared in advance, while the gate, step 3 and the decision really ran:

```text
STEP 1: {'skills': ['Python', 'FastAPI', 'MySQL', 'Docker', 'REST APIs', 'Git'], 'years': 3}
STEP 2: {'skills': [['Python'], ['FastAPI', 'Django'], ['PostgreSQL'], ['Docker'], ['AWS'], ['REST APIs']], 'min_years': 2}
STEP 3: {'score': 67, 'matched': ['Python', 'FastAPI or Django', 'Docker', 'REST APIs'], 'missing': ['PostgreSQL', 'AWS'], 'experience_ok': True}
STEP 4: Rahul meets 4 of 6 skill requirements and has enough experience. He is missing PostgreSQL and AWS.
DECISION: interview
```

**JSON mode** (`"type": "json_object"`) makes the API return valid JSON, but it does not promise your exact keys. For real projects, validate the result with Pydantic, as in [Lesson 5](05-json-and-pydantic.md).

## Common mistakes

- **Forgetting the `f`** in a string that contains `{variable}`. Print the final prompt to check.
- **Fixing the step where the error appears.** The cause is often one or two steps earlier. Check the outputs from the start.
- **Letting steps return extra talk.** "Sure! Here are the skills..." confuses the next step. Fix the output format.
- **Losing information between steps**, like the "or" and the years of experience above.
- **Using an LLM for exact rules** such as `score > 60`.
- **No gate.** An empty result travels to the end and produces a confident, wrong answer.
- **Chaining everything.** If one prompt already works well, extra steps only add waiting and cost.

## Interview questions

**1. What is prompt chaining?**
It means breaking a complex task into smaller steps, where each step is its own LLM call with one clear job. The output of one step is used as input for a later one. The developer decides the steps and their order.

**2. Why use a chain and not one large prompt?**
You can see and check each step's output, so debugging is much easier. You can change one step without touching the others, use cheaper models for easy steps, and re-run only the step that failed.

**3. What is the difference between prompt chaining and ReAct?**
In chaining, the developer fixes the steps in advance. In ReAct, the LLM gets tools and decides the next step at run time. Chaining is more predictable, and ReAct is more flexible.

**4. A candidate who should score about 90 gets 30. How do you debug it?**
Look at each step's output in order: PDF text, candidate skills, JD skills, matching, scoring, and the final condition. The first wrong output shows the broken step. Fix only that one, then re-run with the same resume to confirm.

**5. What are the disadvantages of prompt chaining?**
Several calls in a row take longer, and the total cost may be higher. Errors in early steps move forward, and information can get lost between steps. Gates, parallel calls and careful output formats reduce these problems.

**6. Which steps should not be LLM calls?**
Steps with exact rules: comparing numbers, adding, sorting, sending an email through an API, or checking that a field exists. Code does these faster, for free, and the same way every time.

## Quick revision

| Idea | Remember |
|---|---|
| Prompt chaining | One prompt = one job. The output feeds a later step |
| Why | Debugging, modularity, cheaper models, re-running one step |
| vs ReAct | Chain: you decide. ReAct: the LLM decides |
| Debug order | Print outputs from step 1 onwards |
| f-string | Without `f`, the model receives `{RESUME}` as text |
| Gate | A check in code between two steps |
| Main risk | Later steps know only what earlier steps passed on |

## Practice

To learn the code, close these notes and write it yourself, line by line. When you forget some syntax, look it up, come back and *type* it instead of pasting.

1. Remove the `f` from step 1 on purpose and run the chain. Which step shows the problem first? Does the gate catch it?
2. Draw a chain for "turn a rough topic into a blog introduction" (angle → outline → introduction). Write the input and output of every step.
3. Change the JD to "AWS or GCP or Azure" and add Azure to Rahul's skills. Work out the new score by hand, then check it with `step3_score`.
4. Which of these should be an LLM call and which should be code: detect the language of a message, check that an order is less than 30 days old, write an apology, add up a bill?

## Sources and further reading

- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (prompt chaining, gates, routing)
- [Anthropic: prompting best practices, "Chain complex prompts"](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Groq: structured outputs and JSON mode](https://console.groq.com/docs/structured-outputs)
- [Groq: model deprecations](https://console.groq.com/docs/deprecations)
- [Python FAQ: local and global variables](https://docs.python.org/3/faq/programming.html#what-are-the-rules-for-local-and-global-variables-in-python)

← [Previous: ReAct and intro to agents](07-react-and-intro-to-agents.md) | [Next: Streaming](09-streaming.md) →
