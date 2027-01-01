# Lesson 17: Why LLMs Fail at Basic Maths

> **Video:** [Why Can't LLMs Do Basic MATHS!](https://www.youtube.com/watch?v=2CJAXE2JrsI) · 21:27 · **Code:** none (concept lesson; the small scripts below are mine)

## In one minute

An LLM can write essays and code, yet it can get a plain multiplication wrong. The reason is what it is: a **text predictor**, not a calculator. It remembers very common sums such as 2 + 2, but for uncommon ones it produces something that *looks* close. Breaking the problem into steps (**chain of thought**) helps a lot, but every step is still a prediction, and in maths one wrong digit ruins everything. So ChatGPT hands the sum to a real tool, Python. That is the reason AI **agents** need tools, which is the next lesson.

## What you will learn

- Two ways people multiply: recalling a pattern, and working it out
- Why an LLM's wrong answer is often *nearly* right
- What chain of thought is and how it turns a hard sum into easy ones
- What a "reasoning model" is
- Why a tiny error rate is acceptable in a poem but not in maths
- Why LLMs are given tools

## The puzzle

[[0:00]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=0s)

He shows screenshots of a ChatGPT chat. (The exact numbers are only on screen, so they are not repeated here.)

1. He asks for a multiplication of numbers with 8 to 10 digits. ChatGPT gets it right, but it quietly **runs Python code** to do so.
2. He asks again and says: do not use Python, do it yourself. The answers are wrong, and by a lot. They stay wrong until he allows Python again.

So here is the question: if AI has read nearly every book and knows every formula, why can it not do a sum that a schoolchild can do on paper?

He says this is a real interview question. Many candidates can recite a definition of LangGraph but cannot answer this. His advice: do not chase buzzwords; look at simple things and ask why they happen.

## How people multiply: two ways

### Way 1: Recall a pattern

[[3:00]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=180s)

What is 394 × 10? You write 3940 without thinking. You do not calculate. Years of practice taught you the pattern "times 10 means add a zero". The same goes for "anything times 0 is 0".

### Way 2: No pattern, so guess cleverly

[[4:00]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=240s)

Now, what is 394 × 11? You have not memorised it. Imagine someone threatens you and demands an answer this second, so you cannot work it out properly. What would you do?

| Step | Reasoning | Confidence |
|---|---|---|
| Size | 394 is near 400 and 11 is near 10. 400 × 10 = 4000, so the answer has 4 digits | High |
| Last digit | 4 × 1 = 4, so it ends in 4 | 100% |
| First digit | Near 4000, so probably 4, but it could be 3 | About 50% |
| Middle digits | No idea. Guess 3 and 0 | 5-10% |

Your answer: **4304**. The correct answer: **4334**.

Close, sensible, and wrong. That is exactly what an LLM's wrong sum looks like.

## How early LLMs did maths

[[9:03]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=543s)

An LLM has seen a huge amount of text, including sums.

- **2 + 2** and **10 × 2** appear in it countless times, so the answer comes out correctly, like your 394 × 10.
- **394 × 11** hardly ever appears. There is nothing to recall, so the model produces a likely-looking number, like your 4304.

And it does not warn you. It gives the guess in the same confident tone as a fact.

> **Correction:** He says no LLM will ever say it does not know something ([[10:05]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=605s)). That is too strong. Models lean towards guessing because common training and tests reward a lucky guess more than "I don't know". But they can decline, and newer ones do it much more. On one factual test reported by OpenAI, gpt-5-thinking-mini declined to answer 52% of the time, against 1% for the older o4-mini. The practical warning still holds: a confident tone is not evidence. ([OpenAI: Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/))

## Chain of thought: break it into easy pieces

[[11:05]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=665s)

Researchers then found something that helps: **chain of thought (CoT)**. Instead of jumping to the answer, the model breaks a problem it does not know into smaller ones that it does know.

```text
394 x 11
= 394 x 10  +  394 x 1        split 11 into 10 + 1
=   3940    +    394          both are familiar patterns
=         4334                one addition is left
```

The hard multiplication became two easy ones and an addition. 3940 + 394 is not a common sum either, so the model can break that down too:

```text
3940 + 394
= 3940 + 300 + 94
= 4240 + 94
= 4334
```

Keep splitting until every piece is something you simply know. It is how you solve it on paper, and like the shortcuts taught in Vedic maths.

> **Correction (small slip):** As an example of an easy pattern he says 10 + 0 gives 0, and that adding zero to anything gives zero ([[13:07]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=787s)). Adding zero leaves the number **unchanged**: 10 + 0 = 10. It is *multiplying* by zero that gives zero.

> **Correction:** He describes this breaking-down as happening through the model's 28 to 30 layers until a known pattern appears. Two different things are being mixed.
> - **Layers** are the fixed stages inside the network. Every token passes through all of them once. The number depends on the model, and it does not keep looping until it is satisfied.
> - **Chain of thought** is **written out as extra tokens**: "394 × 10 = 3940", then the next line. Each written line becomes input for the next one, like rough work on paper.
>
> So a hard sum gets more "thinking" because the model **writes more steps**, not because it uses more layers. ([Chain-of-thought paper](https://arxiv.org/abs/2201.11903); [Groq: Reasoning](https://console.groq.com/docs/reasoning) describes reasoning as part of the token output)

### Reasoning models

[[17:09]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=1029s)

A **reasoning model** is one that does this by itself: it takes a big problem and keeps breaking it down before it answers. You have seen this as "Thinking..." in Claude or ChatGPT.

> **Extra (not in the video):** in the original research, people triggered chain of thought by putting worked examples in the prompt. Reasoning models are *trained* to do it without being asked. On Groq, `openai/gpt-oss-120b` is one, and you can set `reasoning_effort` to `low`, `medium` or `high`. More effort means more tokens, more time and more cost.
>
> How much does it help? A researcher at the University of Waterloo tested multiplication in 2024. GPT-4o was under 30% accurate beyond 4-digit × 4-digit problems. The reasoning model o1 got about half of the 9-digit × 9-digit problems right. Much better, and still useless for a bank. ([TechCrunch](https://techcrunch.com/2024/10/02/why-is-chatgpt-so-bad-at-math)) These are old models; newer ones do better, but the principle has not changed.

## What an LLM really is

[[14:07]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=847s)

People imagine a calculator sitting inside ChatGPT. There is none in the model. An LLM is like the auto-complete on your phone, made enormously bigger: it predicts what text comes next.

### The little girl analogy

[[15:08]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=908s)

A four-year-old hears "Sunday, Monday, Tuesday" every day for a year. A visitor says, "Sunday, Monday..." and she replies, "Tuesday!"

Does she know what a week is? No. She completes the pattern she has heard. She is a *small* language model, trained on very little data. Now imagine her listening for ten million years to everything in the world. She becomes a *large* language model. She will also say "to multiply by 10, add a zero", and she learned it the same way.

> **Extra (not in the video): what researchers saw inside a model.** He says nobody can look inside to see how the model gets its answer ([[20:13]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=1213s)). We still cannot see everything, but this is now partly possible. Anthropic traced how one Claude model computes 36 + 59. Two paths run at the same time: one estimates the **rough size** ("about 92"), and another works out the **exact last digit** (6 + 9 ends in 5). Together they give 95.
>
> That is very close to his own trick of "about 4000, and it ends in 4". Even better: asked how it did it, the model described the school method with a carry, which is **not** what it had done inside. So a model's explanation of its own working may not be true. ([On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html))

## Extra (not in the video): two more reasons

**1. The model does not see digits.** Text is cut into tokens (Lesson 4), and long numbers are cut in groups. Real output from OpenAI's `o200k_base` tokenizer:

```text
4334        ->  433 | 4
48273951    ->  482 | 739 | 51
7719364     ->  771 | 936 | 4
```

Look at 51 and 4 at the end. The groups do not line up by units, tens and hundreds, which makes column arithmetic awkward. Researchers found that forcing groups from the right, for example by adding commas (48,273,951), improved the addition accuracy of GPT-3.5 and GPT-4. ([Singh and Strouse, 2024](https://arxiv.org/abs/2402.14903))

**2. It writes from left to right.** On paper you start with the units and carry to the left. An LLM without rough work must write the *first* digits first, before it has dealt with the carries that decide them. Chain of thought fixes this by letting it do the working before the answer.

## Why "almost right" is useless in maths

[[18:10]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=1090s)

If a poem has "todey" instead of "today", you still understand it. Maths has no "nearly".

| Correct | LLM says | Digits wrong | Error |
|---|---|---|---|
| 43579 | 43**6**79 | 1 | 100 |
| 43579 | **5**3579 | 1 | 10,000 |

If that is money in a company's accounts, one digit causes damage in everything that uses the number afterwards. The model can say sorry for a bad sentence; that does not help with a wrong payment.

### Small errors add up

He says that even a 0.1% chance of error in the steps can spoil the whole result. Here is the arithmetic (my numbers). If each step is right 99.9% of the time and **all** of them must be right, multiply 0.999 by itself once for every step:

| Steps | Each step 99.9% right | Each step 99% right |
|---|---|---|
| 1 | 99.9% | 99.0% |
| 10 | 99.0% | 90.4% |
| 100 | 90.5% | 36.6% |
| 500 | 60.6% | 0.7% |

Long problems fail even when every single step is very reliable. Chain of thought makes each step easier, but it also adds steps. This also explains why long agent tasks go wrong, which you will meet in later lessons.

## The solution: give it a calculator

[[19:12]](https://www.youtube.com/watch?v=2CJAXE2JrsI&t=1152s)

A calculator does not predict. It follows fixed rules in a circuit, where a signal is either on or off, so the same sum always gives the same right answer. So let each one do what it is good at:

```mermaid
flowchart LR
    U[User: what is 394 x 11?] --> L[LLM understands the question]
    L -- "sends 394 * 11" --> T[Python / calculator]
    T -- "4334" --> L
    L --> A[Answer: 4334]
```

This is what ChatGPT did in the first screenshot. It knows it has a tool, recognises that the question is a calculation, and passes it on.

An LLM that can use tools or APIs is, in his simple definition, an **AI agent**. So this lesson answers the question behind the next one: *why does a clever AI need tools at all?* Because prediction is the wrong method when the answer must be exact.

> **Extra (not in the video): a tool does not remove every error.** The calculator is right, but the LLM still chooses **what to type into it**. If it misreads the question and sends 394 × 12, you get a perfect answer to the wrong sum. Computers have small surprises too: in Python, `0.1 + 0.2` gives `0.30000000000000004`, because of how decimals are stored. For money, use whole paise or the `decimal` module.

## Full example

### Part 1: breaking a multiplication down (no API key)

```python
def partial_products(a, b):
    """Break a x b into easy steps, the way we do it on paper."""
    total = 0
    for position, digit in enumerate(reversed(str(b))):
        part = a * int(digit) * 10 ** position
        total += part
        print(f"  {a} x {int(digit) * 10 ** position:<6} = {part:<10} running total = {total}")
    return total

print("394 x 11")
assert partial_products(394, 11) == 394 * 11
print("4827 x 396")
assert partial_products(4827, 396) == 4827 * 396

print("\nsteps   all correct at 99.9% each   at 99% each")
for steps in (1, 10, 100, 500):
    print(f"{steps:>5}   {0.999 ** steps:>25.1%}   {0.99 ** steps:>11.1%}")
```

Real output:

```text
394 x 11
  394 x 1      = 394        running total = 394
  394 x 10     = 3940       running total = 4334
4827 x 396
  4827 x 6      = 28962      running total = 28962
  4827 x 90     = 434430     running total = 463392
  4827 x 300    = 1448100    running total = 1911492

steps   all correct at 99.9% each   at 99% each
    1                       99.9%         99.0%
   10                       99.0%         90.4%
  100                       90.5%         36.6%
  500                       60.6%          0.7%
```

### Part 2: test a model yourself

This asks an LLM for products of 2-, 4- and 8-digit numbers and checks each one with Python. It needs `GROQ_API_KEY` in `.env` and makes 9 calls.

Install: `uv add groq python-dotenv`

```python
import os
import random
import re

from dotenv import load_dotenv
from groq import Groq

load_dotenv()                                        # reads GROQ_API_KEY from .env
client = Groq(api_key=os.getenv("GROQ_API_KEY"))

def ask(a, b):
    response = client.chat.completions.create(
        model="openai/gpt-oss-120b",
        reasoning_effort="low",                      # try "high" and compare
        messages=[{
            "role": "user",
            "content": f"What is {a} * {b}? Reply with only the final number.",
        }],
    )
    digits = re.sub(r"[^\d]", "", response.choices[0].message.content)
    return int(digits) if digits else None

random.seed(1)
for size in (2, 4, 8):                               # number of digits
    low, high = 10 ** (size - 1), 10 ** size - 1
    correct = 0
    for _ in range(3):
        a, b = random.randint(low, high), random.randint(low, high)
        answer, truth = ask(a, b), a * b             # Python gives the true value
        correct += answer == truth
        print(f"{a} x {b} = {truth}   model said {answer}   {'ok' if answer == truth else 'WRONG'}")
    print(f"--> {size}-digit numbers: {correct}/3 correct\n")
```

Sample output (an illustration of the format only; I tested the program with a fake model and did not call Groq, so I cannot tell you how many it gets right):

```text
27 x 82 = 2214   model said 2214   ok
--> 2-digit numbers: 3/3 correct
```

What to look for: whether accuracy drops as the numbers grow, and whether wrong answers have the right length and the right last digit, as in the 4304 example. Then change `low` to `high` and compare.

## Common mistakes

- Saying "LLMs cannot do maths" and stopping there. Explain: prediction, rare sums, and exactness.
- Thinking that ChatGPT's correct answer proves the *model* calculated it. It may have run Python.
- Letting an LLM add up invoices or marks in your app. Extract the numbers with the LLM and add them in code.
- Trusting an answer because it looks reasonable. The size and last digit are the easy parts to get right; check the middle.
- Believing the model's description of how it got the answer.

## Interview questions

**From the video**

**1. Why can't an LLM do maths reliably by itself?**
It predicts the next token from patterns; it does not run an algorithm. Common sums appear often in its training text, so they come out right. Rare ones are approximated, and maths needs every digit to be exact.

**2. Why does ChatGPT use Python for a multiplication?**
Because a program gives an exact, repeatable result, while the model gives a likely one. The LLM understands the request and writes the calculation, and the tool carries it out.

**3. What is chain of thought?**
Solving a problem through written intermediate steps instead of jumping to the answer. It turns an unfamiliar problem into familiar pieces, and each written step helps with the next.

**4. Why doesn't reasoning solve the problem completely?**
Every step is still a prediction with a small chance of error, and the chances build up over many steps. Reasoning improves accuracy but does not guarantee it.

**5. Why does an AI agent need tools?**
Some jobs need exact results, current data or real actions, which text prediction cannot provide. Tools supply those, and the LLM decides when and how to use them.

**Mine**

**6. How does tokenization make arithmetic harder?**
Numbers are split into groups of up to three digits, often not aligned with place value. The model sees 433 and 4 rather than four separate digits, so lining up columns and carries is harder.

**7. You are building an expense-report bot. Where do you use the LLM?**
To read receipts and pull out amounts as structured data (Lesson 5). Then code validates and adds the amounts. The LLM can write the summary, using the total that the code calculated.

**8. Each step of a task is 99% reliable and there are 100 steps. What is the chance that all are right?**
0.99 to the power of 100, about 37%. So long tasks need fewer steps, checks along the way, or exact tools.

## Quick revision

| Idea | Remember |
|---|---|
| LLM | A giant auto-complete: it predicts text |
| Common sum (394 × 10) | Recalled as a pattern |
| Rare sum (394 × 11) | Guessed: 4304, close to 4334 but wrong |
| Chain of thought | 394 × 10 + 394 × 1, until every piece is easy |
| Reasoning model | Trained to do that by itself |
| Maths needs exactness | One wrong digit = wrong answer |
| Errors build up | 0.999 over 500 steps ≈ 61% |
| Solution | The LLM understands, a tool calculates |

## Practice

1. Solve 47 × 12 with the "guess" method (size, last digit, first digit), then with chain of thought. (Answer: 564.)
2. Ask any chatbot to multiply two 8-digit numbers **without using tools**, then check with Python. Did it get the length and the last digit right?
3. Run Part 2 with `low` and `high` effort and write down both accuracies.
4. List three tasks in an app you use where an LLM should call a tool instead of answering directly.

## Sources and further reading

- [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903)
- [Anthropic: On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html) (see the section on addition)
- [OpenAI: Why language models hallucinate](https://openai.com/index/why-language-models-hallucinate/)
- [Tokenization counts: the impact of tokenization on arithmetic in frontier LLMs](https://arxiv.org/abs/2402.14903)
- [Faith and Fate: Limits of Transformers on Compositionality](https://arxiv.org/abs/2305.18654) (uses multi-digit multiplication as a test)
- [TechCrunch: Why is ChatGPT so bad at math?](https://techcrunch.com/2024/10/02/why-is-chatgpt-so-bad-at-math)
- [Groq: Reasoning](https://console.groq.com/docs/reasoning)
- [OpenAI: Data analysis with ChatGPT](https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt) (ChatGPT running Python)

---

← [Previous: Lesson 16](16-rag-evaluation.md) | [Next: Lesson 18](18-first-ai-agent.md) →
