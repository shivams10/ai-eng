# Lesson 3: System role and temperature

> **Video:** [Ep 03: I Love You! System Role + Temperature](https://www.youtube.com/watch?v=aF0IK2sIQyY) · 27:21 · **Code:** [week1/day2](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week1/day2)

## In one minute

Two settings change how an LLM answers the same question. The **system role** tells the model *who it is* in this conversation: a strict manager, a senior architect, a doctor's assistant. **Temperature** controls *how much randomness* goes into choosing words: low means the safest, most likely words, high means more surprising ones. You set the system role with an extra message at the start of the list, and temperature with one number from 0 to 2. Interviewers often ask about both, because many people pass these values without understanding them.

## What you will learn

- Why the same message can get very different replies
- What the system role does and where to put it
- How companies use it to give each AI worker a job
- Why an LLM is a *prediction machine*, and how temperature changes its predictions
- Which temperature to choose for which task
- The real default temperature, which is not what the video says

## The two ideas, in two small stories

*[0:01](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=1s)*

**Story 1: "I love you."** Say it to your girlfriend and you hear "I love you too". Say exactly the same words to your office manager and you may face an HR complaint. The words did not change. The **relationship** did. That is the **system role**.

**Story 2: "How do I get good marks?"** Ask a sensible friend: "Study." Ask a naughty friend: "Make a cheat sheet." Ask a completely wild friend: "Kidnap the teacher." The question did not change. The friend's **personality**, safe or risk-taking, did. That is **temperature**.

| | System role | Temperature |
|---|---|---|
| Question it answers | *Who are you, and what is your job?* | *How adventurous are your word choices?* |
| You give it as | A message in words | A number |
| His comparison | Relationship or position | Personality |
| Example | "You are a strict office manager" | `temperature=0.2` |

## The system role

*[3:03](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=183s)*

A short recap from [lesson 2](02-first-llm-call.md). Each message has a role:

- `user`: you
- `assistant`: the model
- `system`: instructions on how the model must behave

### How it works

*[4:03](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=243s)*

If you send only "I love you" as `user`, no relationship has been set. The model picks a general reply, and you cannot control which kind. To control it, put a system message **before** the user message:

```python
messages = [
    {"role": "system", "content": "You are my strict manager at the office."},
    {"role": "user", "content": "I love you"},
]
```

The model reads the list from top to bottom. First it learns who it is, then it reads the question and answers as that character. He describes the system message as staying in force for the following messages until a new instruction changes it.

**Order matters** ([23:09](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=1389s)). The system message goes first. In his words, you should not say "I love you" first and only afterwards explain who the other person is.

**Extra (not in the video):** since the API is stateless (lesson 2), "stays in force" means that *your code* sends the system message again in every call. If you drop it from the list, its effect is gone.

### What happened in his demo

*[22:08](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=1328s) to [24:09](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=1449s)*

| System message | Reply to "I love you baby" |
|---|---|
| "You are my loving girlfriend." | A warm "I love you too, sweetie" style answer |
| "You are my strict office colleague, who also happens to be my manager." | "Excuse me, what did you say?", a shocked look, then company policy and harassment rules |

One line changed, and the behaviour changed completely.

### Why companies need it

*[7:03](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=423s)*

An interviewer's next question is: "Fine, but where is this used?" His answer uses a company's team:

| Role | Their job | Not their job |
|---|---|---|
| Developer | Write and test code | Design the whole system |
| Architect | Decide how parts connect; think about security and maintenance | Choose between an array and a linked list |
| Manager | Manage people | Write the code |

Suppose the company buys access to one LLM. Without a system role, everybody gets the same general answers. With it, the *same* model becomes several different workers:

```
                      +-- system: "You are a senior architect"  -> design and security advice
 one model ----------+-- system: "You are a junior developer"  -> fixes the bug in the code
 (same API)          +-- system: "You are a tester"            -> finds ways to break it
```

Ask all three about the same problem. The "architect" warns about a security hole or a crash under heavy load. The "junior developer" says the array index is off by one. Later, in multi-agent systems ([lesson 22](22-multi-agent-systems.md)), this idea becomes very important.

**Extra (not in the video): a role alone is a weak system prompt.** "You are a support agent" leaves a lot open. A useful one also gives the task, the limits and the format:

```text
You are a support agent for an online phone shop.

Task: answer questions about orders, returns and repairs.
Limits:
- If you do not know something, say so. Never invent an order status.
- Do not discuss other companies' products.
Format: at most 3 short sentences, in simple English.
```

Two warnings:

- A role changes style and focus. It does not add knowledge. "You are a doctor" does not make the model a qualified doctor.
- It is not a security wall. A clever user message can sometimes push the model to ignore it (*prompt injection*, covered in [lesson 31](31-ai-security-red-vs-blue.md)). Never put secrets in a system prompt.

## Temperature

### First: an LLM is a prediction machine

*[11:05](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=665s)*

To understand temperature you need to know what the model does inside. It does not look up a stored answer. It **predicts** what text should come next.

**His example.** A two-year-old has memorised "Sunday, Monday, Tuesday, ..." without knowing what the words mean. You say "Sunday, Monday..." and she says "Tuesday!" It looks like understanding, but she is completing a pattern. If you say "January, February...", she might answer "Friday", because the only list she knows is the days of the week.

An LLM does this on a huge scale. It predicts one token (a small piece of text), adds it, predicts the next one, and so on. That is also why it can be confidently wrong: a likely-sounding sentence is not always a true one.

He contrasts this with Google search, which he calls a truth-telling machine. Take that only as a rough contrast. A search engine finds pages that *already exist*, while an LLM *writes new text*. Pages on the internet can be wrong too.

### What temperature changes

*[13:06](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=786s)*

For every next token, the model has many candidates, each with a probability. Temperature decides how strongly it prefers the top one.

- **Temperature 0:** always take the safest choice. "Sunday, Monday" → "Tuesday".
- **Higher:** less obvious choices get a real chance. In his story the girl stops giving the expected answer and says "anda" (egg), because in Hindi it rhymes with "Sunday" and "Monday".

> **One refinement:** he says that at high temperature the model *avoids* the obvious answer. More exactly, it becomes *less strongly tied* to it. The most likely word stays the most likely; the other words just get a bigger share. The table below shows this.

**Extra (not in the video): see it with numbers.** Suppose the model is naming a food app, and it gives three candidates the raw scores 3, 2 and 1. This small program turns scores into probabilities at different temperatures. It needs no API key.

```python
import math

scores = {"Tasty": 3.0, "Zomato": 2.0, "Swiggy": 1.0}

for temperature in (0.2, 1, 2):
    # Divide each score by the temperature, then turn the results into percentages
    weights = {word: math.exp(s / temperature) for word, s in scores.items()}
    total = sum(weights.values())
    chances = {word: round(100 * w / total, 1) for word, w in weights.items()}
    print(temperature, chances)
```

Real output:

```text
0.2 {'Tasty': 99.3, 'Zomato': 0.7, 'Swiggy': 0.0}
1 {'Tasty': 66.5, 'Zomato': 24.5, 'Swiggy': 9.0}
2 {'Tasty': 50.6, 'Zomato': 30.7, 'Swiggy': 18.6}
```

At 0.2 the top word wins almost every time. At 2 it wins only about half the time. "Tasty" is the favourite in all three rows.

(You cannot divide by 0, so at temperature 0 systems simply take the top choice.)

### His food app example

*[14:06](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=846s)*

Ask for a name for a food delivery app:

| Temperature | Kind of name | Why |
|---|---|---|
| 0 | "Khana Khazana", "Mantu ka Dhaba" | Directly about food. Safe. |
| 1 | "Zomato" | A small jump: tomato with a Z |
| 2 | "Swiggy" | No clear link to food, but it sounds good |

These are his illustrations of the idea, not real model outputs.

He first calls temperature "creativity", then says **randomness** is the better word ([16:07](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=967s)). He is right, and it is a good thing to say in an interview. Temperature does not make the model cleverer. It makes its choices less predictable, which sometimes looks creative and sometimes is nonsense.

### What happened in his demo

*[24:09](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=1449s) to [26:11](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=1571s)*

The spellings come from auto-captions, so treat them as approximate.

| Setting | Food company | Clothing company |
|---|---|---|
| No temperature passed | "Savor" (an English word meaning *to enjoy the taste*) | |
| 0 | | "Vestra" (he links it to *vastra*, Hindi for clothing) |
| 1 | "Tastio" | |
| 2 | A fancier variant of "Tastio" | "Vesto" |
| 3 | **Error**: Groq rejects it | |

At first the model gave a long list of names, so he added "suggest only one name" to the system message. That is a nice reminder that the two settings work together: words control *what* you get, temperature controls *how varied* it is.

> **Correction: the default temperature is 1, not 0.** He says several times, and writes in a code comment, that temperature is 0 if you do not pass it. Groq's documentation says: optional, **defaults to 1**, range 0 to 2 ([API reference](https://console.groq.com/docs/api-reference)).
>
> This changes how to read his demo. "Savor" (nothing passed) and "Tastio" (`temperature=1`) came from the *same* temperature. The difference came from ordinary randomness, and from the changed prompt, not from raising the temperature. If you want temperature 0, you must write `temperature=0`.

### Which value should you use?

*[16:07](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=967s)*

His two examples:

- **An AI for a doctor:** low. A patient with stomach pain needs the answer closest to known medicine. Creativity is dangerous here.
- **An AI storyteller for a media company:** high. A horror story should be unusual. Repeating a textbook is a failure.

**Extra (not in the video):** a starting guide. The ranges are a rule of thumb, close to Groq's own advice of 0 to 0.3 for facts and 0.7 to 0.9 for creative work ([prompting guide](https://console.groq.com/docs/prompting)).

| Task | Start with |
|---|---|
| Extract data, classify, produce JSON | 0 |
| Answer from documents, write code | 0 to 0.3 |
| General chat, emails | 0.5 to 0.8 |
| Brainstorming, stories, names | 0.8 to 1.2 |
| Above about 1.5 | Rarely useful; text can stop making sense |

Three more things to know:

1. **Temperature 0 does not mean true.** It gives the model's most likely answer. If the model has learned something wrong, you get the same wrong answer every time.
2. **Temperature 0 is not a perfect guarantee of identical output.** Small differences can still appear between runs. Groq also has a `seed` setting, and describes that too as "best effort", not guaranteed.
3. **The range depends on the provider.** 0 to 2 is Groq's. Some providers stop at 1, and some newer reasoning models do not let you change it. Check the docs.

## Setup for this lesson

*[18:08](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=1088s)*

```bash
# from inside week1
uv init day2
cd day2
uv venv --python 3.11
# activate it: .\.venv\Scripts\Activate.ps1 on Windows, source .venv/bin/activate on Mac/Linux
uv add groq python-dotenv
```

He copies `.env` into `day2`. As [lesson 2](02-first-llm-call.md) explains, this is not necessary if `.env` is in a parent folder.

Each day's folder has its **own** environment, so packages must be added again each time. He shows this by accident: `No module named 'groq'` appears because his `uv add` line was typed wrongly ([20:08](https://www.youtube.com/watch?v=aF0IK2sIQyY&t=1208s)). His advice: be patient, read the error, then read your own command. Most of the time it is a typing mistake.

## Full example

Based on his `sys_temp.py`, with both ideas in one file.

```python
import os

from dotenv import load_dotenv
from groq import Groq

load_dotenv()
my_api_key = os.getenv("GROQ_API_KEY")
if not my_api_key:
    raise ValueError("GROQ_API_KEY not found. Check your .env file.")

client = Groq(api_key=my_api_key)
MODEL = "openai/gpt-oss-120b"  # the video uses llama-3.3-70b-versatile (retired)


def ask(system_text, user_text, temperature):
    """Send one system message and one user message, return the answer text."""
    messages = [
        {"role": "system", "content": system_text},  # who the model is: always first
        {"role": "user", "content": user_text},      # the question
    ]
    response = client.chat.completions.create(
        model=MODEL,
        messages=messages,
        temperature=temperature,
    )
    return response.choices[0].message.content


# Part 1: same question, different system role
question = "Our website is slow. What should we do?"
roles = [
    "You are a senior software architect. Answer in one sentence.",
    "You are a junior developer. Answer in one sentence.",
]
for role in roles:
    print(role, "->", ask(role, question, temperature=0.3))

# Part 2: same question, different temperature
brand_manager = "You are a brand manager. Suggest only one name, in one word."
for temperature in (0, 1, 2):
    names = [
        ask(brand_manager, "Suggest a name for my clothing company", temperature)
        for _ in range(3)  # ask three times to see how much the answer varies
    ]
    print("temperature", temperature, "->", names)
```

Sample output (an illustration, not a real run; yours will differ):

```text
You are a senior software architect. Answer in one sentence. -> Measure first to find the bottleneck, then add caching and a CDN before scaling the servers.
You are a junior developer. Answer in one sentence. -> I would check the browser's network tab and shrink the large images.
temperature 0 -> ['Vestra', 'Vestra', 'Vestra']
temperature 1 -> ['Vestra', 'Threadora', 'Velara']
temperature 2 -> ['Loomique', 'Zyvarn', 'Wovana']
```

The inner loop is my addition. One answer per temperature proves little. Ask several times, and look at how much the answers *vary*.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Assuming the default temperature is 0 | Answers change between runs and you do not know why | Always pass `temperature` yourself |
| System message after the user message | Weaker or unpredictable behaviour | Put it first |
| Creating `message_system` but not adding it to `messages` | It has no effect | `messages = [message_system, message]` |
| `temperature=3` | Error from Groq | Stay between 0 and 2 |
| High temperature for facts or JSON | Mistakes, broken format | Use 0 to 0.3 |
| Raising temperature to fix a boring answer | Random, not better | Improve the prompt first |
| Judging a temperature from a single answer | You may be looking at luck | Run it several times |

## Interview questions

**1. What is the system role?** *(from the video)*
It is a message that tells the model how to behave in the conversation: its role, rules and format. It comes before the user's message. The same question gets a very different answer when the system message changes.

**2. What is its real-world use?** *(from the video)*
One model can do several jobs in a company. With different system prompts it can act as an architect, a developer or a tester, and each gives answers from that point of view. It also keeps the developer's rules separate from the user's input.

**3. What is temperature?** *(from the video)*
It controls the randomness in choosing the next token. Low values make the model pick the most likely tokens, so answers are steady. High values give less likely tokens a bigger chance, so answers vary more.

**4. Where would you use low and high temperature?** *(from the video)*
Low for medical information, data extraction and code, where I want the most reliable answer. High for stories or brand names, where variety is useful. I then test a few values on real examples.

**5. How would you make an LLM's answers more consistent?** *(from the video description)*
Set the temperature to 0, and write a clear system prompt with a fixed format and an example. For data, use structured output with validation. I would add that even temperature 0 is not a complete guarantee, so I would still test.

**6. Does temperature 0 stop hallucinations?**
No. It removes most of the randomness, but the most likely answer can still be false. To reduce hallucinations, give the model the right information (RAG), let it say "I don't know", and check its answers.

## Quick revision

- Same message, different **relationship** → system role. Same message, different **personality** → temperature.
- System message goes **first** in the list, and is sent again in every call.
- An LLM predicts likely text. It does not look up the truth.
- Temperature 0 = safest choice. 2 = most random. Groq's default is **1**.
- The best single word for temperature is *randomness*.
- Doctor → low. Storyteller → high.
- Low temperature gives consistency, not correctness.

## Practice

1. Ask "Should I learn Java or Python first?" with three system prompts: a strict professor, a startup founder, and a friendly senior from college. Compare the answers.
2. Run a naming prompt five times at 0, 1 and 2. Count how many *different* names you get at each temperature.
3. Remove the `temperature` argument and run the same prompt five times. Do the results look like 0 or like 1? This tests the default yourself.
4. Write a system prompt for a railway enquiry helper: task, two limits and an output format. Then try to make it break its own rules.

## Sources and further reading

- [His code for day 2](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week1/day2)
- [Groq API reference](https://console.groq.com/docs/api-reference): default and range of `temperature`, and `seed`
- [Groq prompting guide](https://console.groq.com/docs/prompting): roles and suggested temperatures
- [Groq text chat guide](https://console.groq.com/docs/text-chat)
- [Groq deprecations](https://console.groq.com/docs/deprecations)

---

[← Previous: Your first LLM call](02-first-llm-call.md) | [Next: Tokens explained →](04-tokens-explained.md)
