# Lesson 8: Prompt chaining

> **Video:** [Free AI Engineer Course | 8 Weeks | Episode 09: Prompt Chaining](https://www.youtube.com/watch?v=-aOdRksvZSo) · 41:00 · **Code:** [week2/day8](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week2/day8)

## In one minute

Prompt chaining means splitting one big task into small steps. Each step gets its own short prompt and its own LLM call, and the output of one step becomes input for a later one. You can then check every step separately, fix only the broken one, and use a cheap model for the easy steps. It differs from ReAct in who decides: in a chain **you** fix the steps in advance, while in ReAct the **LLM** chooses them. In the video he builds a three-step chain that compares a resume with a job description, and a real bug during the recording shows why separate steps help.

## What you will learn

- What prompt chaining is, and the "build a house" way to picture it
- Four reasons to use it: debugging, modularity, different models, re-running steps
- How chaining differs from ReAct
- How to code a resume-matching chain
- How his live bug (a missing `f`) was found
- When *not* to chain

## Before the topic: his answers to comments [[0:00]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=0s)

- **"Where did we implement ReAct?"** ReAct is the name of a concept: the LLM decides the next step itself. There is nothing separate called ReAct to install. See [Lesson 7](07-react-and-intro-to-agents.md).
- **"The code feels hard. How do I practise?"** [[1:02]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=62s) Watch, then close the video and write the code yourself, line by line. When you forget some syntax, look it up, come back and *type* it instead of pasting. There is no shortcut, and Python is not his main language either.

## What prompt chaining is [[4:03]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=243s)

So far, each lesson used one prompt and got one output. Work in a company is rarely that small. The resume project, for example, had to read a resume, extract skills, compare them with a job description and give a score.

There are two ways to handle a big task. His example is building a house [[6:04]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=364s).

**Way 1: one giant prompt.** "Buy land, draw the plan, get the permit, dig, build the rooms, paint." Send everything and hope a finished house comes back.

**Way 2: a chain.** One prompt for buying land. Its result (the location and size of the plot) goes into the prompt for drawing the plan. The plan goes into the next prompt, and so on.

Way 2 is **prompt chaining** [[8:06]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=486s): one prompt does one job, and its answer is used in a later prompt, until you reach the final answer.

## The resume example as a chain [[9:06]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=546s)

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

> **Extra (not in the video):** Step 4 needs no LLM. "Is the score above 60?" is an exact rule, and a normal `if` in Python is free, instant and never wrong. Use LLM calls for language, and code for rules and maths. Also, for a real hiring tool, let a person review rejections.

## Why not one big prompt? [[13:08]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=788s)

### 1. Debugging

**Debugging** means finding and fixing the cause of a wrong result. This is his main reason.

His story [[14:10]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=850s): a candidate named Pratyush Narayan gets a score of 30 and a rejection email. He calls HR: "My resume matches this job. Why 30?" HR comes running to you. What went wrong?

- The PDF was not read properly.
- His skills were not extracted.
- The JD's skills were not extracted.
- The matching or the scoring was wrong.
- The final condition was reversed.

With one giant prompt you see only "30", and any of these could be the cause. With a chain you print each step's output and check in order: step 1 fine, step 2 fine, step 3 wrong. Now you know where to work.

The house version [[17:14]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1034s): if one person bought the land, drew the plan and built everything, and the house is bad, what exactly do you blame them for? With separate specialists you can check each person's work.

### 2. Modularity [[18:15]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1095s)

**Modularity** means the system is made of separate parts that can be changed separately. If step 3 has a bug, you change only the prompt or function of step 3. The steps that work stay untouched, so you don't break them by accident.

### 3. Different models for different steps [[19:16]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1156s)

Companies pay per token, and a strong model costs more per token whether it does hard or easy work. In one giant prompt, one model does everything. In a chain you can choose:

| Step | Difficulty (his view) | Model |
|---|---|---|
| Read a messy resume and extract skills | Harder | Strong, expensive |
| Compare two short lists | Easy | Small, cheap |
| Write a short email | Easy | Small, cheap |

His comparison [[20:16]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1216s): ask the top student your hard doubts. To find the best golgappas near college, ask anyone. Don't spend the expert's time on it.

### 4. Re-run and improve one step [[21:18]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1278s)

If extraction is weak, you can run only that step again and again while you improve its prompt. The rest of the chain does not have to run.

## Chaining vs ReAct [[22:20]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1340s)

Both pass results from one step to the next, so they look alike. The difference is **who decides the steps**.

| | Prompt chaining | ReAct |
|---|---|---|
| Who decides the next step | You, the developer, in code | The LLM, while running |
| Order of steps | Fixed in advance | Can change for every request |
| What you write | One prompt per step | Tools, plus one prompt with the rules |
| House example | "Today, only buy the land. Then bring me the plan." | "Here are the tools. Build a house." |
| Easier to | Predict, test and debug | Use on open-ended requests |
| Choose it when | You know the steps | The steps depend on the question |

> **Extra (not in the video):** Anthropic uses the words **workflow** for systems where the steps follow fixed code paths, and **agent** for systems where the LLM directs its own steps ([Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)). Prompt chaining is a workflow. Their advice is to find the simplest solution that works and add complexity only when needed.

## Building it: `chain.py` [[24:21]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1461s)

His design:

- `RESUME` and `JD` are plain text in the file. The made-up candidate is Rahul Sharma, a developer with 3 years of experience.
- `ask_llm(system_prompt, user_prompt)` is one helper function that every step uses [[25:23]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1523s).
- `step1_res_extract`, `step2_JD_extract` and `step3_match` [[26:24]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1584s) each hold their own system prompt and call `ask_llm`.
- A short `sleep(2)` between calls helps to avoid the rate limit [[31:28]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1888s).

One good line in his extraction prompts is "Do not invent any skills by yourself". Without it, the model may add skills that usually go together, such as AWS next to Docker.

### The live bug, step by step [[32:29]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=1949s)

His first run failed: step 3 asked him to please provide the job description and the candidate's details. This is how he found the cause:

1. Print a message at the start of each step. All three steps ran [[33:31]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=2011s).
2. Print the output of step 1. It said that no resume was provided [[34:36]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=2076s). So the problem was in step 1, not step 3, where the error showed up.
3. Look at step 1's prompt. The variable was inside a normal string, not an **f-string** [[35:39]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=2139s).
4. Add the `f`. It still failed, because the file had not been saved [[36:39]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=2199s). He saved it, and it worked.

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

> **Correction:** While debugging, he wonders whether the cause is that Python functions cannot see global variables (variables defined outside any function), and he starts passing the values in as parameters. Python functions *can* read global variables. The only cause was the missing `f`. Passing values as parameters is still the better style, because each step then shows clearly what it needs ([Python FAQ](https://docs.python.org/3/faq/programming.html#what-are-the-rules-for-local-and-global-variables-in-python)).

### Improving one step [[37:42]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=2262s)

After the fix, the chain ran, but the comparison was confusing: Git was listed as "non-matching" although Rahul knows Git. The extraction steps were also returning extra sentences.

He did not touch step 3. He added an output format to steps 1 and 2: "Return only comma-separated skills, no other filler information". The next result was clear [[38:44]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=2324s):

| Skill in the JD | Rahul has it? |
|---|---|
| Python | Yes |
| FastAPI | Yes |
| Django | No |
| PostgreSQL | No (he knows MySQL) |
| Docker | Yes |
| AWS | No |
| REST APIs | Yes |

That is 4 of 7, plus Git as an extra skill. The model gave a final score of **60** and called him a fair fit [[39:44]](https://www.youtube.com/watch?v=-aOdRksvZSo&t=2384s). The lesson: step 3 looked wrong, but the repair belonged in steps 1 and 2.

### Extra (not in the video): what this chain still gets wrong

Look at the JD again. It says "FastAPI **or** Django" and "2+ years of experience".

- Step 2 turned this into a flat list: `..., FastAPI, Django, ...`. The word "or" was lost, so Rahul lost marks for Django although FastAPI is enough. Counted correctly, he matches 4 of **6** requirements (67%), not 4 of 7 (57%).
- Step 1 returns only skills, so his 3 years of experience never reached step 3, although the JD asks for it.
- The score of 60 came from a model "adding a few points". Run it again and you may get another number. And with the rule "above 60", a score of exactly 60 is a rejection.

This is the main risk of chaining: **a later step can only use what the earlier step passed on.** When you design a chain, ask for each arrow: does this output keep everything the next step needs?

## Extra (not in the video): the costs, and when not to chain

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

The video's description also mentions a support router, which he doesn't build in the recording. The idea: the first call classifies the message, and then code picks a specialist prompt.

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

Based on his `chain.py`, with the weak points above repaired: steps 1 and 2 return JSON, alternatives such as "FastAPI or Django" stay together, experience is passed on, there is a gate, and Python calculates the score.

> **Model note:** He uses `llama-3.3-70b-versatile`. Groq switched it off for normal accounts on 16 August 2026 and recommends `openai/gpt-oss-120b` ([Groq deprecations](https://console.groq.com/docs/deprecations)), so the code uses that.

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

I ran this without an API key, using a stand-in client. The outputs of steps 1, 2 and 4 were prepared in advance, while the gate, step 3 and the decision really ran:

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

**1. What is prompt chaining?** (from the video)
It means breaking a complex task into smaller steps, where each step is its own LLM call with one clear job. The output of one step is used as input for a later one. The developer decides the steps and their order.

**2. Why use a chain and not one large prompt?** (from the video)
You can see and check each step's output, so debugging is much easier. You can change one step without touching the others, use cheaper models for easy steps, and re-run only the step that failed.

**3. What is the difference between prompt chaining and ReAct?** (from the video)
In chaining, the developer fixes the steps in advance. In ReAct, the LLM gets tools and decides the next step at run time. Chaining is more predictable, and ReAct is more flexible.

**4. A candidate who should score about 90 gets 30. How do you debug it?** (from his story)
Look at each step's output in order: PDF text, candidate skills, JD skills, matching, scoring, and the final condition. The first wrong output shows the broken step. Fix only that one, then re-run with the same resume to confirm.

**5. What are the disadvantages of prompt chaining?** (extra)
Several calls in a row take longer, and the total cost may be higher. Errors in early steps move forward, and information can get lost between steps. Gates, parallel calls and careful output formats reduce these problems.

**6. Which steps should not be LLM calls?** (extra)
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
