# Lesson 4: Tokens explained

> **Video:** [Episode 04: Tokens Explained](https://www.youtube.com/watch?v=e7oU6ZCvRrw) · 40:19 · **Code:** [week1/day3](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week1/day3)
>
> This video has no English captions, so these notes come from the Hindi auto-captions.

## In one minute

Computers work with numbers, not words, so text must become numbers before an LLM can use it. Doing that letter by letter makes the input too long. Doing it word by word fails, because people keep inventing words and making spelling mistakes. The answer in between is the **token**: a common, reusable piece of text. Common words are usually one token; rare words are broken into several pieces. You pay per token, for both your question and the answer, so an engineer must know how to count them, limit them with `max_tokens`, and check `finish_reason` to see whether an answer was cut off.

## What you will learn

- Why tokens exist, and why letters and words were not good enough
- What a token is, and how a word is split
- Why "Hi" used 37 tokens in his demo
- Input, output and total tokens, and how they become money
- `max_tokens` and `finish_reason`
- Why you must never name your file `token.py`

## The food cart story

*[0:01](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=1s)*

You run a street food cart. Before customers arrive you prepare what most people order: Maggi, boiled eggs, tea, chocolate. You do this because you know those orders will come.

Then somebody asks for **chocolate egg Maggi**. Nobody prepares that in advance. But you do not refuse. You take the Maggi, add an egg, pour chocolate on top, and serve it. You built a strange order from ready-made parts.

That is the whole idea of tokens:

| Food cart | LLM |
|---|---|
| Common items kept ready | Common pieces of text, each with a ready number |
| A strange order | A rare word, such as "Pratyush" |
| Built from ready items | Built from several tokens |

His definition: tokens are **common, reusable words** or parts of words.

## Why text must become numbers

*[2:02](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=122s)*

An LLM can chat in English, Hindi or Bhojpuri, but underneath it is a computer program, and computers only handle numbers. So every chat goes through these steps:

```
"Hello"  ->  numbers  ->  [ LLM ]  ->  numbers  ->  "Hey there"
         encode                            decode
```

The question is: *how* do we turn text into numbers? He goes through three attempts.

### Attempt 1: one number per letter

*[4:03](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=243s)*

Computers already have a code for each letter, called **ASCII**: `A` is 65, `Z` is 90, `a` is 97, `z` is 122. So "hello" becomes 104, 101, 108, 108, 111. (On the board he uses made-up values and says so.)

**Problem: far too long.** Five numbers for one small word. People paste in whole essays and 5,000-line code files. If every letter were a separate input, he says, the service would have to limit you to a few words at a time.

**Extra (not in the video):** he mentions shortening this by *adding* the five numbers into one. That would also lose information: "listen" and "silent" have the same letters, so they would get the same total.

### Attempt 2: one number per word

*[8:10](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=490s)*

Take the Oxford dictionary, about 6 lakh (600,000) words by his count, and give each a number: hello = 1, the = 2, apple = 3, and so on. This is much shorter.

**Problem: people do not write only dictionary words.**

- Names: "Pratyush"
- New companies: "Zomato"
- Joined words: "Alexfin"
- Invented words and slang: he jokes about a student saying he has gone through "Pratyushification"
- Spelling mistakes: "aple" for "apple"

None of these has a number, and you cannot keep adding new ones forever, because the number of possible words is practically endless.

### Attempt 3: tokens

*[13:16](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=796s)*

Scan a huge amount of text from the internet, find the pieces that appear most often, and give *those* numbers. "the", "in" and "walk" appear constantly, so each gets its own token. "Pratyush" is rare, so it does not.

| | Letters | Words | Tokens |
|---|---|---|---|
| Length of input | Very long | Short | Short |
| Size of the list | Tiny | Endless | Fixed, chosen by the model makers |
| Handles new words? | Yes | **No** | Yes, from pieces |
| Used in LLMs? | Rarely | No | **Yes** |

## How a word is split

*[15:18](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=918s)*

**Think of a child learning English.** The child learns *play*, *walk* and *eat*. Then the child notices that adding *-ing* means "doing it now". From there, *playing*, *walking* and *eating* need no separate memorising. If you ask the meaning of a new word, the child breaks it into known parts.

In the same way, he says:

- `programming` → `program` + `ming`
- `Pratyush` → `Pr` + `aty` + `ush`, perhaps because `Pr` is common in names such as Pranay, Pranjal and Pragya
- `Bangalore` → one token, because it is common, although it has 9 letters and "Pratyush" has only 8 (the captions do not make clear whether he says Bangalore or Bengaluru; both have 9 letters)

So what decides the number of tokens is **how common the text is**, not how long it is. That is why he rejects the popular statement "four letters make one token".

### Checking it with a real tokenizer

**Extra (not in the video).** The program that splits text into tokens is called a **tokenizer**. OpenAI publishes one, `tiktoken`. It runs on your own laptop and needs no API key.

```python
import tiktoken

encoder = tiktoken.get_encoding("o200k_base")  # the tokenizer of GPT-4o


def split(text):
    """Return the text as a list of its token pieces."""
    return [encoder.decode([token_id]) for token_id in encoder.encode(text)]


for text in ["the", "walking", " programming", "Pratyush", " Bangalore",
             "Pratyushification", "apple", "aple", "I love you"]:
    pieces = split(text)
    print(f"{text!r:22} {len(pieces)}  {pieces}")

print("The numbers behind 'Pratyush':", encoder.encode("Pratyush"))
print("Vocabulary size:", encoder.n_vocab)
```

Run it with `uv run --with tiktoken count.py`. Real output:

```text
'the'                  1  ['the']
'walking'              1  ['walking']
' programming'         1  [' programming']
'Pratyush'             3  ['Pr', 'aty', 'ush']
' Bangalore'           1  [' Bangalore']
'Pratyushification'    4  ['Pr', 'aty', 'ush', 'ification']
'apple'                1  ['apple']
'aple'                 2  ['ap', 'le']
'I love you'           3  ['I', ' love', ' you']
The numbers behind 'Pratyush': [2938, 20204, 1776]
Vocabulary size: 200019
```

What this shows:

- His guess for "Pratyush" is exactly right: three tokens, `Pr`, `aty`, `ush`.
- A spelling mistake costs more: "apple" is 1 token, "aple" is 2.
- Spaces belong to tokens. `' Bangalore'` **with** a space in front is 1 token. At the very start of a text, without the space, it is 2 (`B`, `angalore`).
- Common longer forms have their own token. "walking" is a single token here, not `walk` + `ing`. The child example explains the *idea*; the exact split depends on the tokenizer.
- He guessed that "aeroplane" might be one token. In this tokenizer it is 4 (`a`, `er`, `opl`, `ane`), while `' airplane'` is 1, because American spelling is more common online.

### How the pieces are chosen

**Extra (not in the video).** The usual method is **Byte Pair Encoding (BPE)**:

1. Start with single characters.
2. Find the pair that appears together most often, for example `i` + `n`.
3. Join it into one new piece, `in`.
4. Repeat thousands of times: `in` + `g` → `ing`, and so on.
5. Stop when the list (the **vocabulary**) reaches the chosen size.

He says one company might choose 1 lakh tokens and another 1 crore. Real vocabularies are nearer the lower end: GPT-4o's tokenizer has 200,019.

> **Extra: does a token mean something to the model?** He describes a token as a piece whose *meaning* the model knows. That is a helpful picture, but the tokenizer itself only counts how often pieces appear. `aty` has no meaning in any language. The model learns meaning later, in training, from how tokens are used together. See [lesson 11](11-embeddings.md).

**Why LLMs miscount letters.** The model sees "strawberry" as `st`, `raw`, `berry`, not as ten separate letters. So "how many r's are there?" is harder than it looks. [Lesson 17](17-why-llms-fail-at-maths.md) continues this topic.

## Tokens are money

*[20:22](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=1222s)*

Providers charge per **token**, not per word. His simple picture: at ₹1 per token, "Bangalore" costs ₹1 and "Pratyush" costs ₹3, although "Bangalore" is the longer word. (₹1 is only for illustration. Real prices are far lower.)

You pay for both directions:

| Name in the API | What it is | His example |
|---|---|---|
| `prompt_tokens` (input) | Everything you send | 100 |
| `completion_tokens` (output) | What the model writes | 200 |
| `total_tokens` | The sum | 300 |

### Real prices

**Extra (not in the video).** The video description promises a price comparison, but the video does not show one, so here it is. Input and output have **different** prices, and output usually costs several times more, because the model must generate it one token at a time.

The example: each call has 500 input tokens and 300 output tokens, and your app makes 1 million calls a month.

```python
# (input price, output price) in dollars per 1 million tokens, checked 1 January 2027
PRICES = {
    "gpt-oss-20b on Groq": (0.17, 0.36),
    "gpt-oss-120b on Groq": (0.33, 0.71),
    "Gemini 3.1 Flash-Lite": (0.25, 1.50),
    "Claude Sonnet 5.6": (2.00, 10.00),
    "GPT-4o": (2.50, 10.00),
}


def cost(input_tokens, output_tokens, prices):
    input_price, output_price = prices
    return (input_tokens * input_price + output_tokens * output_price) / 1_000_000


calls_per_month = 1_000_000
for model, prices in PRICES.items():
    one_call = cost(500, 300, prices)
    print(f"{model:22} one call: ${one_call:.6f}   per month: ${one_call * calls_per_month:,.0f}")
```

Real output:

```text
gpt-oss-20b on Groq    one call: $0.000193   per month: $193
gpt-oss-120b on Groq   one call: $0.000378   per month: $378
Gemini 3.1 Flash-Lite  one call: $0.000575   per month: $575
Claude Sonnet 5.6      one call: $0.004000   per month: $4,000
GPT-4o                 one call: $0.004250   per month: $4,250
```

One call costs almost nothing. At scale, the choice of model changes the bill by more than 20 times. Look also at where the money goes. For Claude Sonnet 5.6, one call costs $0.001 for input and $0.003 for output. Output is only 300 of the 800 tokens, but **75% of the cost**. Long answers are what make bills grow.

Prices change often. Check the provider's page before planning anything.

### Hindi and Hinglish

**Extra (not in the video; the description mentions it).** Tokenizers learned mostly from English text, so other languages often need more tokens for the same meaning.

```python
import tiktoken

encoder = tiktoken.get_encoding("o200k_base")
older = tiktoken.get_encoding("cl100k_base")  # GPT-4 and GPT-3.5

sentences = {
    "English": "My order has not arrived yet. Please tell me when it will be delivered.",
    "Hinglish": "Mera order abhi tak nahi aaya hai. Please batao ki kab deliver hoga.",
    "Hindi": "मेरा ऑर्डर अभी तक नहीं आया है। कृपया बताइए कि कब डिलीवर होगा।",
}
for language, text in sentences.items():
    print(f"{language:9} newer: {len(encoder.encode(text)):3}   older: {len(older.encode(text)):3}")
```

Real output:

```text
English   newer:  16   older:  16
Hinglish  newer:  20   older:  22
Hindi     newer:  24   older:  67
```

With the older tokenizer, the Hindi sentence needed about four times as many tokens as the English one (67 against 16). The newer one brings it down to 1.5 times (24 against 16). So "Hindi is more expensive" is still true, but how much depends on the model. Measure it on your own text.

## The laptop part

### Warning: do not name your file `token.py`

*[25:24](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=1524s)*

He created `token.py`, got a "circular import" error, and spent several minutes searching before he renamed the file to `tokens.py`. He kept this in the video on purpose: everybody gets errors, and tutorials that hide them make learners think they are the only ones.

**Why it happens.** He calls `token.py` a reserved name. More exactly, Python already has a built-in module called [`token`](https://docs.python.org/3/library/token.html), and other built-in modules use it. Python looks in your script's folder first, finds *your* file, and loads the wrong one:

```
your script -> dotenv -> logging -> traceback -> linecache -> tokenize -> token
                                                                            |
                                        should be Python's own file, but it finds YOURS
```

I reproduced this. The last line of the error is:

```text
ImportError: cannot import name 'load_dotenv' from partially initialized module 'dotenv' (most likely due to a circular import)
```

- Avoid the names of built-in or installed modules: `token.py`, `json.py`, `random.py`, `logging.py`, `groq.py`.
- **Delete** or rename the bad file. In my test, a correct `tokens.py` also failed while `token.py` was still in the same folder.
- His tip: add your own name to the file name. Nobody else has a module called that.

### Three prompts, three costs

*[34:30](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=2070s)*

He sends three prompts in a loop and prints the token counts. His results:

| Prompt | Input tokens | Output tokens |
|---|---|---|
| "Hi!" | 37 | 23 |
| "Explain time travel in Detail" | 41 | 109 |
| the same + "but under 100 words" | not read out | 77 |
| "Write a 1000 word essay on Machine learning" | 45 | over 1,000 (the exact figure is unclear in the captions) |

Two lessons: a longer request does not cost much, but a longer **answer** does. And a few words in the prompt ("under 100 words") reduced the output.

### Why does "Hi!" cost 37 tokens?

*[37:32](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=2252s)*

He expected one token and got 37.

> **Correction:** he explains this as Groq's algorithm adding spaces before and after "Hi". It is not spaces. Before your text reaches the model, it is placed inside a **chat template**: special marks that show where each message starts and ends, who is speaking, and for this model a short hidden system text with dates. You pay for the template as well.

For Llama 3.3, the template looks like this (spacing simplified):

```text
<|begin_of_text|><|start_header_id|>system<|end_header_id|>
Cutting Knowledge Date: December 2023
Today Date: 10 Jul 2026
<|eot_id|><|start_header_id|>user<|end_header_id|>
Hi!<|eot_id|><|start_header_id|>assistant<|end_header_id|>
```

I counted this with the Llama 3.3 tokenizer, and the numbers match his screen exactly:

| Text | Tokens in the text | Template | Total | His screen |
|---|---|---|---|---|
| Hi! | 2 | 35 | 37 | 37 |
| Explain time travel in Detail | 6 | 35 | 41 | 41 |
| Write a 1000 word essay on Machine learning | 10 | 35 | 45 | 45 |

So it is a fixed extra of 35 tokens per call for this simple case, not a multiple of your text. Other models have different templates and different extras.

## Limiting the answer: `max_tokens`

*[22:22](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=1342s) and [38:32](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=2312s)*

Your manager says: "Answers must stay under 100 tokens, we are paying for this." You pass a limit:

```text
client.chat.completions.create(model=model, messages=messages, max_tokens=100)
```

What happens at the limit? The model does **not** write a shorter answer. It writes normally, and is **cut off** when it reaches the limit, even in the middle of a sentence or of some code.

| You want | Use |
|---|---|
| A short, complete answer | An instruction in the prompt: "in under 50 words" |
| Protection from a runaway bill | `max_tokens` |
| Both | Use both, with the limit a little above what you expect |

`max_tokens` limits only the output. To reduce the input you must send less text yourself.

> **Update:** Groq now marks `max_tokens` as deprecated (old, to be removed some day) in favour of `max_completion_tokens` ([API reference](https://console.groq.com/docs/api-reference)). The meaning is the same. The code below uses the new name.

## Was the answer cut? `finish_reason`

*[38:32](https://www.youtube.com/watch?v=e7oU6ZCvRrw&t=2312s)*

Each answer says why it ended:

- `stop`: the model finished by itself
- `length`: it hit the limit, so the answer is incomplete

His experiment:

| Limit | "Hi!" | Time travel | 1000-word essay |
|---|---|---|---|
| 50 | stop | **length** | **length** |
| 500 | stop | stop | **length** |
| 5000 | stop | stop | stop |

In a real product, always check this. Half an answer can look complete to your code, and half a JSON object will crash it ([lesson 5](05-json-and-pydantic.md)).

**Extra (not in the video): reasoning models.** The replacement model, `gpt-oss-120b`, *thinks* before it answers, and its thinking is part of the output tokens. So output counts are higher than in his video, and a very small limit such as 50 can be used up by thinking alone, leaving an **empty answer** with `finish_reason: length`. Setting `reasoning_effort="low"` reduces the thinking ([Groq reasoning docs](https://console.groq.com/docs/reasoning)).

## Full example

Based on his `tokens.py`.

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

prompts = [
    "Hi!",
    "Explain time travel in detail but under 100 words",
    "Write a 1000 word essay on machine learning",
]

for prompt in prompts:
    response = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "user", "content": prompt}],
        max_completion_tokens=500,  # try 50, 500 and 5000
        reasoning_effort="low",     # think less before answering
    )
    usage = response.usage
    reason = response.choices[0].finish_reason

    print(prompt)
    print(f"  input {usage.prompt_tokens} + output {usage.completion_tokens}"
          f" = total {usage.total_tokens}, finish_reason: {reason}")
    if reason == "length":
        print("  WARNING: the answer was cut off")
```

Sample output (an illustration, not a real run; your numbers will differ):

```text
Hi!
  input 73 + output 34 = total 107, finish_reason: stop
Explain time travel in detail but under 100 words
  input 82 + output 148 = total 230, finish_reason: stop
Write a 1000 word essay on machine learning
  input 80 + output 500 = total 580, finish_reason: length
  WARNING: the answer was cut off
```

## Extra (not in the video): the context window

The **context window** is the maximum number of tokens a model can handle in one call, input and output together. For `gpt-oss-120b` it is 131,072. By the average rule below, that is very roughly 98,000 English words.

This matters in chats, because the whole history is sent again each time ([lesson 2](02-first-llm-call.md)). If each question and each answer is 100 tokens, then message 1 sends 100 tokens, message 2 sends 300, message 3 sends 500, and message 10 sends 1,900. Long chats get slower and more expensive, and in the end they do not fit.

**A quick estimate for English:** 1 token is about 4 characters, or about three quarters of a word. This is where the "four letters" saying comes from. It is an *average* over long text and useful for planning. He is right that it is not a *definition*.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Thinking 1 word = 1 token | Wrong cost estimates | Count with a tokenizer, or read `usage` |
| Naming a file `token.py` | Circular import error | Rename it, and delete the old file |
| Using `max_tokens` to get a *short* answer | A *cut* answer | Ask for a short answer in the prompt |
| Not checking `finish_reason` | Incomplete answers reach users | Handle `length` |
| Very small limit with a reasoning model | Empty answer | Raise the limit, or lower the reasoning effort |
| Ignoring the chat history | Cost grows with every message | Trim or summarise old messages |
| Counting tokens for one model with another's tokenizer | Numbers are a little off | Trust `usage` from the real call |

## Interview questions

**1. What is a token?** *(from the video)*
A token is the unit of text an LLM reads and writes: a common, reusable piece, which can be a whole word, part of a word, a space or punctuation. Common words are usually one token, and rare words are split into several. Each token has a number, and the model works with those numbers.

**2. Why not use letters or whole words?** *(from the video)*
Letters make the input far too long. Whole words need an endless list, because of names, slang and spelling mistakes. Tokens keep the input short and can still build any new word from pieces.

**3. Is one token equal to four characters?** *(from the video)*
No, that is only an average for English. The count depends on how common the text is: " Bangalore" is one token and "Pratyush" is three, although "Pratyush" is shorter. Other languages have different averages.

**4. A user typed "Hi" and was charged 37 tokens. Why?** *(from his demo)*
The message is wrapped in a chat template with special tokens, role names and sometimes a default system text. That fixed extra is counted as input. With a real system prompt and chat history, the extra becomes much larger.

**5. How do you detect a truncated answer, and what do you do?** *(from the video)*
I check `finish_reason`. If it is `length`, the output hit the limit. Then I raise the limit, ask for a shorter answer, or split the task into parts.

**6. How would you reduce LLM cost in production?** *(from the video description)*
First, measure tokens per feature. Then: (1) use a cheaper model for easy tasks; (2) shorten the output, because it usually costs more per token; (3) send less input, by trimming history and including only relevant documents; (4) use caching for repeated prompts, and batch processing for work that is not urgent. I would check quality after each change.

## Quick revision

| Term | Remember |
|---|---|
| Token | A common, reusable piece of text |
| Tokenizer | The program that splits text into tokens |
| Vocabulary | The fixed list of all tokens |
| `prompt_tokens` | Input, including the chat template |
| `completion_tokens` | Output, usually the more expensive side |
| `max_completion_tokens` | Cuts the answer; does not make it concise |
| `finish_reason` | `stop` = finished, `length` = cut |
| Context window | Maximum tokens per call, input + output |
| English average | 1 token ≈ 4 characters ≈ ¾ word |

## Practice

1. Count the tokens in your own name, your city and your college with `tiktoken`. Which is the most "expensive" per letter?
2. Run the full example with limits of 50, 500 and 5000, and fill in your own `finish_reason` table.
3. Write one question in English, Hinglish and Hindi, and compare the token counts.
4. Your app will make 200,000 calls a month with 800 input and 200 output tokens each. Calculate the monthly cost on two models from the price list. (Check: on GPT-4o it is $800.)

## Sources and further reading

- [His code for day 3](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week1/day3)
- [tiktoken](https://github.com/openai/tiktoken), including a short explanation of BPE
- [Python `token` module](https://docs.python.org/3/library/token.html)
- [Llama 3.3 tokenizer files](https://huggingface.co/unsloth/Llama-3.3-70B-Instruct), used for the chat template count
- [Groq API reference](https://console.groq.com/docs/api-reference), [models and prices](https://console.groq.com/docs/models), [reasoning](https://console.groq.com/docs/reasoning), [prompt caching](https://console.groq.com/docs/prompt-caching)
- Prices: [OpenAI](https://developers.openai.com/api/docs/pricing), [Claude](https://platform.claude.com/docs/en/about-claude/pricing), [Gemini](https://aistudio.google.com/docs/pricing)

---

[← Previous: System role and temperature](03-system-role-and-temperature.md) | [Next: JSON and Pydantic →](05-json-and-pydantic.md)
