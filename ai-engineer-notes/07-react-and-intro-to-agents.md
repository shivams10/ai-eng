# Lesson 7: ReAct and your first look at AI agents

> **Video:** [Episode 08: ReAct Intro to AI Agents | Free AI Engineer Course | 8 Weeks](https://www.youtube.com/watch?v=solZdnrrtG4) · 37:47 · **Code:** [week2/day7](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week2/day7)

## In one minute

An LLM on its own only knows what was in its training data, so it cannot tell you today's temperature or today's hotel price. The fix is to give it **tools**: functions it can ask your program to run. With many tools, a new problem appears: which tool, in what order, and with what input? **ReAct** (Reasoning + Acting) solves this with a loop. The model thinks, picks one tool, sees the result, thinks again, and continues until it has the final answer. In the video he builds this loop in plain Python with two tools, a price lookup and a calculator.

## What you will learn

- Why an LLM needs tools
- Why if-else code cannot decide which tool to use
- The Thought → Action → Observation loop
- How to write the system prompt and the Python loop for a small agent
- How the agent "remembers" earlier steps
- How modern agents do the same thing with built-in tool calling

## ReAct is not React.js [[0:00]](https://www.youtube.com/watch?v=solZdnrrtG4&t=0s)

**React** is a JavaScript library for building web pages. **ReAct** in AI stands for **Reasoning + Acting**. They have nothing in common except the name.

This lesson is the step from LLMs to agents:

| | Simple LLM | AI agent |
|---|---|---|
| What you do | Ask a question | Give a goal |
| What it does | Returns text | Takes steps: looks things up, calculates, books, then answers |
| Example | "How do I book a flight?" | "Find me a flight to Dubai" |

## The first problem: the model is stuck in the past [[1:01]](https://www.youtube.com/watch?v=solZdnrrtG4&t=61s)

An LLM learns from a huge amount of text collected up to some date. It can answer "How do you play cricket?" because that was in the text.

Now ask: "What is the temperature in Indore today?" The model's data was collected before today, so the answer cannot be in it. The same goes for today's hotel price in Dubai, or who won today's match.

| Question | Can training data answer it? |
|---|---|
| How many players are in a cricket team? | Yes, 11, and it does not change |
| How do I build a website? | Yes |
| What is the temperature in Indore right now? | No |
| What does a hotel in Dubai cost today? | No |
| Who is the PM, if it changed today? | No |

> **Correction:** To explain this, he imagines a ChatGPT model released on 21 July that was trained on the whole internet up to 20 July. The idea is right, but the real gap is much longer. The last date a model has data for is its **knowledge cutoff**, and it is usually months before release, because training and testing take time. For example, GPT-5 was released on 7 August 2025 with a knowledge cutoff of 30 September 2024 ([OpenAI model page](https://developers.openai.com/api/docs/models/gpt-5), [release date](https://en.wikipedia.org/wiki/GPT-5)). Also, the training data is a large selection of text, not literally the entire internet.

## The fix: tools [[4:02]](https://www.youtube.com/watch?v=solZdnrrtG4&t=242s)

A **tool** is a function that the model can ask for. An **API** (Application Programming Interface) is a way for one program to ask another for something. In his words, a travel company's API says: "If you want hotel prices, ask me and I will tell you."

So we give the model access to a weather API, a hotel API, a news API and so on. It now has two sources [[5:03]](https://www.youtube.com/watch?v=solZdnrrtG4&t=303s):

1. **Training data**, for things that don't change from day to day.
2. **Tools**, for live or private information and for actions.

> **Extra (not in the video):** The model never runs a tool itself. It only writes text that means "please run `get_price` with iPhone 17". **Your Python code** reads that, runs the function, and sends the result back. This is important for safety, because your code decides what really gets executed.

## The second problem: which tool, and when? [[6:04]](https://www.youtube.com/watch?v=solZdnrrtG4&t=364s)

With one tool there is nothing to decide. But think of a shopping company's support agent with these tools [[7:05]](https://www.youtube.com/watch?v=solZdnrrtG4&t=425s):

`order_status` · `track_delivery` · `return_item` · `refund` · `search_product` · `update_address`

| The user says | Tools needed |
|---|---|
| "Where is my order?" | `order_status`, then `track_delivery` |
| "Refund my order" | `order_status`, then `track_delivery` (was it delivered? is a refund allowed?), then maybe `refund` |
| "My comb never came" | `order_status`, `track_delivery`, check the address, and then maybe `update_address` |

Could you write this with if-else? No, for three reasons [[9:08]](https://www.youtube.com/watch?v=solZdnrrtG4&t=548s):

- Users write free, everyday language, so you cannot list every sentence.
- Even seven tools can be combined in thousands of ways.
- The output of one tool is often the input of the next. You need the order ID before you can track the order [[11:09]](https://www.youtube.com/watch?v=solZdnrrtG4&t=669s).

The decision has to be made **while running**, by something that understands language. That is the LLM's job.

## The ReAct loop [[12:10]](https://www.youtube.com/watch?v=solZdnrrtG4&t=730s)

His example prompt:

> I want to buy an iPhone 17. I have 5,000 rupees. If I buy it, how much money will I have left?

It looks simple, but it has layers. In his explanation he assumes a price of ₹2,000:

1. **Think:** I need today's price of an iPhone 17. **Act:** use the price tool. **Result:** 2000.
2. **Think:** the user has 5000, so I need 5000 - 2000. **Act:** use the calculator. **Result:** 3000.
3. **Think:** I have everything. **Answer:** you will have ₹3,000 left.

Each step has a name:

| Name | Meaning | Who produces it |
|---|---|---|
| **Thought** | What do I need right now? | The LLM |
| **Action** | Which tool, with what input? | The LLM writes it, your code runs it |
| **Observation** | What the tool returned | Your code |
| **Final Answer** | The reply to the user | The LLM |

```mermaid
flowchart TD
    Q[User question] --> T[Thought: what do I need next?]
    T --> D{Is the task complete?}
    D -- no --> A[Action: one tool call]
    A --> P[Python runs the tool]
    P --> O[Observation: the result]
    O --> T
    D -- yes --> F[Final Answer]
```

### A second example: the Dubai trip [[16:13]](https://www.youtube.com/watch?v=solZdnrrtG4&t=973s)

"I want to go to Dubai, stay in a three-star hotel, and fly non-stop from Delhi. How much will it cost?"

- Thought: find the hotel price → Action: hotel tool → Observation: price 1
- Thought: find the flight price → Action: flight tool → Observation: price 2
- Thought: add them → Action: calculator → Observation: total
- Final Answer

You only supplied the list of tools. You never wrote "for Dubai questions, do hotel first". The model worked out the order from the question.

> **Extra (not in the video):** ReAct comes from a 2022 paper by Shunyu Yao and others ([arXiv 2210.03629](https://arxiv.org/abs/2210.03629)). Its main idea is that reasoning and acting help each other: reasoning plans and adjusts the actions, and actions bring in real facts, so the reasoning is less likely to drift into made-up information. The paper used a Wikipedia API as the tool for its question-answering tests.

## How do you add ReAct to a program? [[18:13]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1093s)

There is no special package to install. You need three things:

1. **Tools:** ordinary Python functions.
2. **A system prompt** that describes the tools and the rules of the loop.
3. **A Python loop** that runs the requested tool and sends the result back.

Writing "use ReAct" in the prompt is not enough, he says. ReAct is *our* name for the idea, so you have to spell out the steps [[23:14]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1394s).

### Part 1: the tools [[21:14]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1274s)

Real tools call APIs. For learning, he uses two small functions:

- `get_product_price(product)` returns 1000 for iPhone 17, 500 for iPhone 15, and 0 for anything else.
- `calculator(expression)` takes text like `"5000 - 1000"` and returns the result, using Python's `eval`.

Both go into a dictionary, so the code can find a function by its name: `tools["calculator"]`.

### Part 2: the system prompt [[22:14]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1334s)

His prompt contains:

- **Role:** you are a shopping assistant.
- **Tool list:** the two functions and their inputs.
- **Exact call examples:** `Action: get_product_price("iPhone 17")`. Also what not to write: `get_product_price(product="iPhone 17")`. The free model needs this much detail, he says, and a stronger one would need less.
- **Rules:** decide the next step, call only one tool, stop after writing an Action, never invent a tool result, wait for the Observation, then decide again, and give a Final Answer when done.
- **Output format:** `Thought:`, `Action:` and `Final Answer:`.

Why two of these rules matter:

- **"Stop after the Action" and "never invent a result" [[24:15]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1455s).** The model predicts text. After writing an Action, the most natural next text is an Observation, so it may make one up, for example "the iPhone 17 costs 2 lakh". The price must come from your tool.
- **"Show your Thought" [[26:16]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1576s).** If the agent uses the calculator to find a price, the Thought tells you why, and you know which part of the prompt to fix.

### Part 3: the loop [[28:17]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1697s)

1. Start `messages` with the system prompt and the user's question.
2. Call the LLM and print its reply.
3. If the reply contains `Final Answer:`, stop.
4. Otherwise find the line `Action: tool_name(input)` and pull out the name and the input.
5. Run that tool, or set the observation to "Tool not found".
6. Add the model's reply and the observation to `messages`. Go back to step 2.

**Why `range(5)`?** [[28:17]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1697s) It is a limit on the number of turns. You choose it from how complex your product is: 2, 5, 20 or 100. Be careful when counting: it limits *LLM calls*, and the last call is needed for the Final Answer. So 5 turns allow at most 4 useful tool calls.

> **Extra (not in the video):** The limit is also a safety net. Without it, a confused agent can repeat the same step forever while you pay for every call.

**Finding the action with a regular expression** [[30:18]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1818s). The model's reply is plain text, and a **regular expression** (regex) is a pattern used to find and extract parts of text.

> **Correction:** He explains regex as understanding the general meaning without an exact match, like catching the word "toilet" in an English sentence and guessing the question. A regex does not understand meaning. It is a precise pattern, and text either fits it or does not ([Python docs](https://docs.python.org/3/library/re.html)). What is flexible is that the pattern can leave *gaps*: `Action:\s*(\w+)\((.*)\)` means "the word Action, a colon, any tool name, and anything inside brackets". If the model writes `Actoin:` or forgets a bracket, nothing is found.

**Memory** [[32:20]](https://www.youtube.com/watch?v=solZdnrrtG4&t=1940s). The API remembers nothing between calls. It sees only the `messages` you send each time. If you don't send the ₹1000 back, step 2 never sees it. So after each turn the list grows:

| After | Messages in the list |
|---|---|
| Start | system, user (question) |
| Step 1 | + assistant (Thought and Action), + user ("Observation: 1000") |
| Step 2 | + assistant (Thought and Action), + user ("Observation: 4000") |
| Step 3 | The reply contains Final Answer, so the loop stops |

> **Correction:** While walking through the output at [[34:21]](https://www.youtube.com/watch?v=solZdnrrtG4&t=2061s) he says the observation goes into the messages as the assistant. In his code, the model's own reply is added with the role `assistant`, and the observation is added with the role `user`. The code is right: the observation comes from outside the model, so it should not look like something the model said.

**Why `sleep(5)`?** [[33:20]](https://www.youtube.com/watch?v=solZdnrrtG4&t=2000s) Each step is a separate LLM call. Many calls in quick succession hit the **rate limit**, the maximum number of requests your plan allows per minute. With a limit of 30 requests a minute, the safe gap is 60 / 30 = 2 seconds. With 10 a minute it is 6 seconds. Your own limits are on your Groq account's limits page.

## Reading the output [[34:21]](https://www.youtube.com/watch?v=solZdnrrtG4&t=2061s)

His question in code: "I have 5000 rupees. What is the price of an iphone 17? and how much money will I have left?" With the tool price of 1000, the run went like this:

```text
STEP 1
Thought: I need the price of an iPhone 17
Action: get_product_price("iPhone 17")
Observation: 1000

STEP 2
Thought: now I know the price, so I need to find the money left
Action: calculator("5000 - 1000")
Observation: 4000

STEP 3
Final Answer: the iPhone 17 costs 1000 rupees and you will have 4000 left
```

(Shortened from the screen; the thoughts are not word for word.)

Notice that the user wrote "iphone" in lower case, and the model still passed `"iPhone 17"`, as in the prompt's example. The tool needs that exact spelling.

ChatGPT works in a similar way behind the scenes, but normally hides these steps. Some apps have a "show thinking" option [[36:22]](https://www.youtube.com/watch?v=solZdnrrtG4&t=2182s). He adds that this is where strong and weak models differ most: strong ones choose tools and reason better.

## "So where did we implement ReAct?" (a common doubt)

Many viewers asked this, and he answers it at the start of the next video ([0:00](https://www.youtube.com/watch?v=-aOdRksvZSo&t=0s)). ReAct is the **name of the concept**: the LLM decides by itself what to do next, which tool to use and when. The prompt and the loop you wrote are what make it happen. There is no separate "ReAct" object to look for.

He also says nobody will ask you to implement ReAct in an interview, only to explain it. Be ready for both: writing this small loop is a reasonable coding question, and you can do it in about 40 lines.

## Full example

Based on his `react_chain.py`, with four fixes:

- **A safe calculator.** `eval` runs *any* Python code, including harmful code, and here its input is written by an LLM. The new version only allows numbers and + - * /.
- **A better pattern.** His regex stops at the first `)`, so `calculator("(5000 - 1000) * 2")` is cut to `(5000 - 1000`.
- **A stop sequence.** `stop=["Observation:"]` makes the API stop before the model can invent a result.
- **A message when no Action is found.** Otherwise the next turn would send exactly the same messages again.

> **Model note:** He uses `llama-3.3-70b-versatile`. Groq switched it off for normal accounts on 16 August 2026 and recommends `openai/gpt-oss-120b` ([Groq deprecations](https://console.groq.com/docs/deprecations)). This model is trained for built-in tool calling, and users on Groq's forum have reported error 400 messages when the model tries a built-in tool call that the request did not offer. I could not test this with a real key. If you see that, use the built-in version in the next section.

```python
import ast
import operator
import os
import re
import time

from dotenv import load_dotenv
from groq import Groq

MODEL = "openai/gpt-oss-120b"
MAX_STEPS = 5

# ---------- Tools ----------
PRICES = {"iphone 17": 1000, "iphone 15": 500}


def get_product_price(product):
    price = PRICES.get(product.lower())
    return price if price is not None else f"No price found for {product}"


OPS = {
    ast.Add: operator.add, ast.Sub: operator.sub,
    ast.Mult: operator.mul, ast.Div: operator.truediv,
    ast.USub: operator.neg,
}


def calculator(expression):
    """Work out + - * / only. Anything else is refused."""
    def work(node):
        if isinstance(node, ast.Constant) and type(node.value) in (int, float):
            return node.value
        if isinstance(node, ast.BinOp) and type(node.op) in OPS:
            return OPS[type(node.op)](work(node.left), work(node.right))
        if isinstance(node, ast.UnaryOp) and type(node.op) in OPS:
            return OPS[type(node.op)](work(node.operand))
        raise ValueError("not allowed")

    try:
        return work(ast.parse(expression, mode="eval").body)
    except (ValueError, SyntaxError, ZeroDivisionError) as error:
        return f"Calculator error: {error}"


TOOLS = {"get_product_price": get_product_price, "calculator": calculator}

# ---------- Prompt ----------
SYSTEM_PROMPT = """
You are a shopping assistant. You have these tools:

get_product_price(product)
calculator(expression)

Write tool calls exactly like these examples:
Action: get_product_price("iPhone 17")
Action: calculator("5000 - 1000")

Rules:
1. Decide what you need next.
2. Call only ONE tool at a time.
3. After writing an Action, stop.
4. Never invent a tool result. Wait for the Observation.
5. Repeat until the task is complete.

Format while working:
Thought: what you need to do
Action: tool_name("input")

Format when finished:
Final Answer: your answer
"""

ACTION = re.compile(r"^Action:\s*(\w+)\((.*)\)\s*$", re.MULTILINE)


def run_action(reply):
    """Find the Action in the reply, run the tool, return the observation."""
    match = ACTION.search(reply)
    if not match:
        return 'No valid Action found. Use: Action: tool_name("input")'
    name = match.group(1)
    tool_input = match.group(2).strip().strip("\"'")
    if name not in TOOLS:
        return f"Tool not found: {name}"
    return TOOLS[name](tool_input)


# ---------- Loop ----------
def run_agent(client, question, wait=5):
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": question},
    ]
    for step in range(1, MAX_STEPS + 1):
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            temperature=0,
            stop=["Observation:"],  # don't let the model write its own result
        )
        reply = (response.choices[0].message.content or "").strip()
        print(f"\n--- STEP {step} ---\n{reply}")

        if "Final Answer:" in reply:
            return reply.split("Final Answer:", 1)[1].strip()

        observation = run_action(reply)
        print("Observation:", observation)

        # Memory: what the model said, and what the tool returned
        messages.append({"role": "assistant", "content": reply})
        messages.append({"role": "user", "content": f"Observation: {observation}"})
        time.sleep(wait)  # stay under the rate limit

    return "Stopped: no final answer within the step limit."


if __name__ == "__main__":
    load_dotenv()
    api_key = os.getenv("GROQ_API_KEY")
    if not api_key:
        raise ValueError("GROQ_API_KEY is missing from .env")
    question = (
        "I have 5000 rupees. What is the price of an iPhone 17, "
        "and how much money will I have left?"
    )
    print("\nRESULT:", run_agent(Groq(api_key=api_key), question))
```

I tested this loop without an API key, using a stand-in client that returns three prepared replies. So the tools, the parsing and the memory below really ran, but the model's words were written in advance:

```text
--- STEP 1 ---
Thought: I need the price of an iPhone 17.
Action: get_product_price("iPhone 17")
Observation: 1000

--- STEP 2 ---
Thought: The price is 1000. Now I need the money left.
Action: calculator("5000 - 1000")
Observation: 4000

--- STEP 3 ---
Final Answer: An iPhone 17 costs 1000 rupees. You will have 4000 rupees left.

RESULT: An iPhone 17 costs 1000 rupees. You will have 4000 rupees left.
```

## Extra (not in the video): the modern way, built-in tool calling

Reading actions out of plain text is fragile. Current APIs support **tool calling** (also called function calling). You describe each tool in a fixed format, and the model returns the tool name and the inputs as structured data, so no regex is needed. The loop is the same ReAct idea.

| | Text ReAct (this video) | Built-in tool calling |
|---|---|---|
| How tools are described | Inside the system prompt | In the `tools` parameter, as a JSON schema |
| How the model asks | `Action: calculator("...")` in text | A `tool_calls` field in the message |
| How you read it | Regex | `call.function.name`, and JSON for the inputs |
| How results go back | A `user` message | A `tool` message with the matching `tool_call_id` |
| Good for | Learning what happens inside | Real projects |

The code below follows [Groq's tool calling guide](https://console.groq.com/docs/tool-use/local-tool-calling). It uses `get_product_price` and `calculator` from the full example: save that one as `react_agent.py` in the same folder.

```python
import json
import os

from dotenv import load_dotenv
from groq import Groq
from react_agent import TOOLS


def describe(name, description, parameter):
    return {
        "type": "function",
        "function": {
            "name": name,
            "description": description,
            "parameters": {
                "type": "object",
                "properties": {parameter: {"type": "string"}},
                "required": [parameter],
            },
        },
    }


TOOL_SCHEMAS = [
    describe("get_product_price", "Get the price of a product in rupees", "product"),
    describe("calculator", "Work out an expression such as 5000 - 1000", "expression"),
]


def run_agent(client, question, max_steps=5):
    messages = [{"role": "user", "content": question}]
    for _ in range(max_steps):
        response = client.chat.completions.create(
            model="openai/gpt-oss-120b", messages=messages, tools=TOOL_SCHEMAS
        )
        message = response.choices[0].message
        if not message.tool_calls:
            return message.content  # no tool requested: this is the final answer

        messages.append({
            "role": "assistant",
            "content": message.content or "",
            "tool_calls": [call.model_dump() for call in message.tool_calls],
        })
        for call in message.tool_calls:
            tool = TOOLS.get(call.function.name)
            inputs = json.loads(call.function.arguments)  # e.g. {"product": "iPhone 17"}
            result = tool(**inputs) if tool else "Tool not found"
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "name": call.function.name,
                "content": str(result),
            })
    return "Stopped: step limit reached."


if __name__ == "__main__":
    load_dotenv()
    client = Groq(api_key=os.getenv("GROQ_API_KEY"))
    print(run_agent(client, "I have 5000 rupees. What will be left after buying an iPhone 17?"))
```

The course returns to this in [Lesson 18: first AI agent](18-first-ai-agent.md) and [Lesson 20: LangGraph basics](20-langgraph-basics.md).

## Common mistakes

- **Not sending the observation back.** The model then asks for the same tool again, or guesses.
- **No step limit.** One confused run can loop and cost a lot.
- **Vague tool descriptions.** The model picks tools only from their names and descriptions.
- **Using `eval` on text written by an LLM.** Treat model output as untrusted input.
- **Returning 0 for an unknown product**, as his price tool does. The agent will then say the product is free. Return "not found", so that it can tell the user.
- **Giving 20 tools when 3 would do.** More choices mean more wrong choices.
- **Letting the agent do risky actions alone.** Ask a person before refunds, payments or deletions.

## Interview questions

**1. What is ReAct?** (from the video)
It stands for Reasoning + Acting. The model reasons about what it needs, requests an action such as a tool call, reads the observation, and repeats until it can give a final answer. It decides the steps itself at run time, and this loop is the base of most AI agents.

**2. How do AI agents work internally?** (from the video's description)
An agent is an LLM, a set of tools and a loop. The LLM chooses a tool and its input, normal code runs the tool, and the result is added to the message history for the next LLM call. The loop ends with a final answer or at a step limit.

**3. Why not write if-else rules to choose the tools?** (from the video)
Users write free text, and even a few tools can be combined in very many ways. The right next step often depends on the previous result. An LLM can read the request and the results and decide at run time. If the steps are always the same, though, plain code is better.

**4. Does the LLM run the tool?** (extra)
No. It only outputs the tool name and the inputs. Your application runs the function and returns the result. That is why permissions, input checks and limits belong in your code.

**5. How do you stop an agent from looping forever or inventing results?** (extra)
Set a maximum number of steps, and return a clear message when it is reached. Use a stop sequence or built-in tool calling so that the model cannot write its own observation. Return helpful error messages from tools, so that it can correct itself.

**6. How is ReAct different from chain-of-thought?** (extra)
Chain-of-thought asks the model to reason step by step, using only what it already knows. ReAct adds actions between the reasoning steps, so new facts come in from outside. This helps when the answer depends on live or private data.

## Quick revision

- Training data answers questions about the past. Tools bring live data and actions.
- ReAct = **Thought → Action → Observation**, repeated until **Final Answer**.
- The LLM *decides*, and your code *executes*.
- You need tools, a system prompt with rules, and a loop with a step limit.
- The model's reply goes back as `assistant`, and the observation as `user` (or `tool` with built-in tool calling).
- No observation in `messages` means no memory of it.

## Practice

1. Add an `iPhone 16` at 800 and ask: "I have 3000 rupees. Can I buy one iPhone 17 and two iPhone 16s?" Work out the expected answer by hand first (1000 + 2 × 800 = 2600, so yes, with 400 left).
2. Ask for the price of a product that is not in the list. Does the agent say so, or does it invent a price?
3. Set `MAX_STEPS = 2` and run the original question. What happens, and why?
4. Write the Thought / Action / Observation steps on paper for the Dubai trip, with your own prices.

## Sources and further reading

- [Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Groq: local tool calling](https://console.groq.com/docs/tool-use/local-tool-calling) and [model deprecations](https://console.groq.com/docs/deprecations)
- [Python docs: regular expressions](https://docs.python.org/3/library/re.html)
- [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [OpenAI: GPT-5 model page (knowledge cutoff)](https://developers.openai.com/api/docs/models/gpt-5)

← [Previous: Prompt engineering](06-prompt-engineering.md) | [Next: Prompt chaining](08-prompt-chaining.md) →
