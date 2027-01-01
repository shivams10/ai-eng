# Lesson 9: Streaming LLM responses

> **Video:** [Ep 10: Streaming (Like ChatGPT) | Free AI Engineer Course | 8 Weeks](https://www.youtube.com/watch?v=U9za_updCsw) · 18:36 · **Code:** [week2/day9](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week2/day9)

## In one minute

**Streaming** means the LLM sends its answer in small pieces while it is still writing, so you don't wait for the full answer. This is why ChatGPT seems to type. The total time stays about the same, but the app *feels* faster, because people judge speed by when the first thing appears. In code, you add `stream=True` and loop over the pieces, which are called chunks. Use it when a person reads the output. Don't use it when other code needs the complete output, such as JSON.

## What you will learn

- What streaming and chunks are
- Why it feels faster without being faster
- When to use it and when not to
- The code change, and what `delta`, `end=""` and `flush=True` mean
- Extra: a small streaming chatbot with memory, first-token time and token counts

## What streaming is [[2:01]](https://www.youtube.com/watch?v=U9za_updCsw&t=121s)

Ask ChatGPT to "explain the internet". The answer does not appear all at once. It grows on the screen, piece by piece. Very short answers arrive so quickly that you don't notice, but with 50 lines of code it is easy to see.

His comparisons [[3:01]](https://www.youtube.com/watch?v=U9za_updCsw&t=181s):

- **Netflix and YouTube.** When you press play, the full 3-hour film or 1 GB video is not sent first. Your device gets a small part, plays it, and receives the next part in the meantime.
- **Playing catch with 10 balls.** You throw them one at a time. Nobody can catch ten balls thrown together.

Each small part is a **chunk**, which simply means "piece" [[6:04]](https://www.youtube.com/watch?v=U9za_updCsw&t=364s).

> **Correction:** He describes a chunk as roughly one line, or a few lines. LLM chunks are usually much smaller, often one token or a few characters. Groq's documentation calls them "deltas", meaning only the new part since the last piece ([Groq text chat docs](https://console.groq.com/docs/text-chat)). Don't rely on any chunk size in your code: a chunk can end in the middle of a word.

## The `stream` setting [[5:03]](https://www.youtube.com/watch?v=U9za_updCsw&t=303s)

| | `stream=False` (default) | `stream=True` |
|---|---|---|
| What the API does | Writes the full answer, then sends it once | Sends each piece as soon as it is ready |
| What you receive | One response object | Many chunks that you loop over |
| What the user sees | Nothing, then everything | Text appearing straight away |
| Total time | About the same | About the same |

## Why use it: the restaurant example [[7:04]](https://www.youtube.com/watch?v=U9za_updCsw&t=424s)

You order three dishes. The kitchen works on all of them at the same time:

| Dish | Ready after |
|---|---|
| Dessert (already made) | 5 minutes |
| Starter (paneer chilli) | 10 minutes |
| Main course (paneer butter masala) | 30 minutes |

**Restaurant A, no streaming.** It brings everything together. The slowest dish takes 30 minutes, so you sit with an empty table for 30 minutes and think the service is terrible.

**Restaurant B, streaming.** The starter comes after 10 minutes. You eat it, and the main course arrives at 30 minutes, followed by the dessert. You think the service is great.

The kitchen was equally fast both times. Only the wait for the **first** item changed, from 30 minutes to 10.

His main point: people rate a service by when the first item arrives, not the last [[9:04]](https://www.youtube.com/watch?v=U9za_updCsw&t=544s).

```text
No streaming:  [......... waiting .........][full answer]
Streaming:     [wait][text text text text text text text]
                     ^ the user starts reading here
```

The same idea with an LLM [[10:05]](https://www.youtube.com/watch?v=U9za_updCsw&t=605s): suppose 1,000 lines of code take 5 minutes to generate. Without streaming you look at an empty screen for 5 minutes. With streaming, one line is ready about every 0.3 seconds (300 seconds / 1,000 lines), so you start reading immediately. It still finishes after 5 minutes. (He says 10 seconds per line as a quick example, but 1,000 lines at that speed would take almost 3 hours.)

> **Extra (not in the video):** There are names for these two times.
> - **Latency** is the total waiting time for the full answer.
> - **TTFT (time to first token)** is the time until the first piece of text appears. Streaming improves what the user feels by showing the text at TTFT.
>
> Usability research gives useful limits: about 1 second keeps a person's flow of thought, and about 10 seconds is the limit for keeping their attention ([Nielsen Norman Group](https://www.nngroup.com/articles/response-times-3-important-limits/)).

## When to use it, and when not [[11:06]](https://www.youtube.com/watch?v=U9za_updCsw&t=666s)

If streaming is so good, why is it off by default? Because the reader is not always a person.

| Who reads the output? | Stream? | Examples |
|---|---|---|
| A person, live | Yes | Chatbot, writing assistant, code assistant |
| Another piece of code | No | JSON for a resume parser, a label for a router |

### Why JSON and streaming don't mix [[12:07]](https://www.youtube.com/watch?v=U9za_updCsw&t=727s)

Say the full answer is:

```json
{"name": "Pratyush", "email": "abc@mail.com"}
```

With streaming, the first piece might be `{"name": "Pratyush",`. The bracket is not closed, so this is not valid JSON, and the code that tries to read it fails.

You can see this without an API key:

```python
import json

chunks = ['{"name": "Pra', 'tyush", "email"', ': "abc@mail.com"}']

for chunk in chunks:
    try:
        print("parsed:", json.loads(chunk))
    except json.JSONDecodeError:
        print("broken JSON:", chunk)

print("joined:", json.loads("".join(chunks)))
```

Real output:

```text
broken JSON: {"name": "Pra
broken JSON: tyush", "email"
broken JSON: : "abc@mail.com"}
joined: {'name': 'Pratyush', 'email': 'abc@mail.com'}
```

> **Correction:** He says to never ever use streaming when code reads the output. As a beginner's rule this is good. The precise version: each *chunk* is not valid JSON, but the *joined text* is the same as without streaming. So code can read a streamed answer if it collects all the chunks first, and the example above does this. There is normally no benefit, so keep streaming off. Also, Groq does not support streaming together with its Structured Outputs feature ([Groq docs](https://console.groq.com/docs/structured-outputs)).

> **Correction:** At [[13:08]](https://www.youtube.com/watch?v=U9za_updCsw&t=788s) he says user experience is all there is to it, with no other technical reason. It is the main reason, but there are others. For long answers, a connection that stays silent for minutes can be cut off, and streaming keeps it active. Anthropic's SDK requires streaming for very long outputs for this reason ([Anthropic streaming docs](https://platform.claude.com/docs/en/build-with-claude/streaming)). Streaming also lets a user press Stop on a wrong answer, and lets a voice bot start speaking the first sentence early.

## The code [[14:08]](https://www.youtube.com/watch?v=U9za_updCsw&t=848s)

He starts from the first-lesson program with the prompt "Explain how internet works", because a long answer makes the effect visible. He uses `llama-3.3-70b-versatile`.

### Without streaming

The program waits two or three seconds, and then the whole answer appears at once.

```python
# client, model and messages are set up as in Lesson 2
response = client.chat.completions.create(model=model, messages=messages)
print(response.choices[0].message.content)
```

### With streaming [[15:08]](https://www.youtube.com/watch?v=U9za_updCsw&t=908s)

```python
stream = client.chat.completions.create(model=model, messages=messages, stream=True)

for chunk in stream:
    content = chunk.choices[0].delta.content
    if content:
        print(content, end="", flush=True)
```

Each change explained [[16:08]](https://www.youtube.com/watch?v=U9za_updCsw&t=968s):

| Code | Meaning |
|---|---|
| `stream=True` | Ask the API for pieces. The result is now something you loop over |
| `for chunk in stream` | Runs once for each piece, as soon as it arrives |
| `.delta.content` in place of `.message.content` | `message` is the full message. `delta` is only the new text in this chunk |
| `if content:` | Some chunks have no text, for example the last one, where `content` is `None`. Without this check you would print "None" |
| `end=""` | `print` normally adds a new line each time. This joins the pieces into normal text |
| `flush=True` | Show it on the screen now. Python may otherwise hold output back and show it in bigger blocks |

He then points out that neither the model nor the prompt changed [[17:08]](https://www.youtube.com/watch?v=U9za_updCsw&t=1028s). Only the way of sending the answer changed, and the app feels much faster.

> **Extra (not in the video):** The current model in these notes, `openai/gpt-oss-120b`, is a **reasoning model**: it thinks before it answers. During that time, chunks arrive with the thinking in `delta.reasoning` and nothing in `delta.content`. So a short pause before the first visible word is normal. `reasoning_effort="low"` makes it shorter.

## Full example: a streaming chatbot (extra)

The video stops at the loop above. Its description also promises a chatbot with memory, TTFT and token counts, which he doesn't build in this recording. This version puts them together.

> **Model note:** Groq switched off his `llama-3.3-70b-versatile` for normal accounts on 16 August 2026 and recommends `openai/gpt-oss-120b` ([Groq deprecations](https://console.groq.com/docs/deprecations)), so the code uses that.

```python
import os
import time

from dotenv import load_dotenv
from groq import Groq

MODEL = "openai/gpt-oss-120b"


def stream_reply(client, messages):
    """Print the answer live. Return the full text and some numbers."""
    start = time.perf_counter()
    first_token_at = None
    usage = None
    parts = []

    stream = client.chat.completions.create(
        model=MODEL,
        messages=messages,
        stream=True,
        reasoning_effort="low",  # shorter thinking, so text starts sooner
    )
    for chunk in stream:
        # Groq puts the token counts in the final chunk
        if chunk.x_groq and chunk.x_groq.usage:
            usage = chunk.x_groq.usage
        if not chunk.choices:
            continue
        content = chunk.choices[0].delta.content
        if content:
            if first_token_at is None:
                first_token_at = time.perf_counter() - start
            parts.append(content)
            print(content, end="", flush=True)
    print()

    return "".join(parts), {
        "ttft": first_token_at,
        "total": time.perf_counter() - start,
        "tokens": usage.total_tokens if usage else None,
    }


def chat(client):
    messages = [{"role": "system", "content": "You are a friendly tutor. Be brief."}]
    print("Type 'exit' to stop.")
    while True:
        question = input("\nYou: ").strip()
        if question.lower() == "exit":
            break
        if not question:
            continue
        messages.append({"role": "user", "content": question})
        print("Bot: ", end="", flush=True)
        answer, stats = stream_reply(client, messages)
        # Memory: save the joined answer, so the next turn can use it
        messages.append({"role": "assistant", "content": answer})
        ttft = f"{stats['ttft']:.2f}s" if stats["ttft"] is not None else "no text"
        print(f"[first text: {ttft} | total: {stats['total']:.2f}s "
              f"| tokens: {stats['tokens']}]")


if __name__ == "__main__":
    load_dotenv()
    api_key = os.getenv("GROQ_API_KEY")
    if not api_key:
        raise ValueError("GROQ_API_KEY is missing from .env")
    chat(Groq(api_key=api_key))
```

Sample output (written by hand; your times and words will differ):

```text
You: My name is Asha. What is an API?
Bot: Hi Asha! An API is a way for one program to ask another for something...
[first text: 0.40s | total: 1.10s | tokens: 190]

You: What is my name?
Bot: Your name is Asha.
[first text: 0.35s | total: 0.45s | tokens: 230]
```

Two things to notice:

- **The pieces are collected in `parts`.** You need the complete text afterwards, for memory, for logging or for saving to a database.
- **Tokens grow every turn**, because the whole conversation is sent again with each question. [Lesson 4](04-tokens-explained.md) explains tokens.

### See the effect without an API key

This small simulation makes a fake "model" that needs 0.1 seconds per word:

```python
import time


def fake_model(words, delay=0.1):
    for word in words:
        time.sleep(delay)
        yield word + " "


words = "Streaming does not make the model faster it only feels faster".split()

start = time.perf_counter()
full = "".join(fake_model(words))           # wait for everything
print(f"No streaming: first text after {time.perf_counter() - start:.1f}s")

start = time.perf_counter()
first = None
for piece in fake_model(words):             # use each piece as it comes
    if first is None:
        first = time.perf_counter() - start
total = time.perf_counter() - start
print(f"Streaming:    first text after {first:.1f}s, finished after {total:.1f}s")
```

Real output:

```text
No streaming: first text after 1.1s
Streaming:    first text after 0.1s, finished after 1.1s
```

The finishing time is the same. The first text comes about 11 times sooner.

## Common mistakes

- **Using `.message.content` on a chunk.** Chunks have `.delta.content`.
- **Forgetting `if content:`.** You will see `None` in the output.
- **Forgetting `end=""`.** Every piece lands on its own line.
- **Parsing JSON chunk by chunk.** Join first, or turn streaming off.
- **Not saving the joined answer.** The chatbot then forgets what it said.
- **Saying that streaming makes the model faster.** It improves the time to first text, not the total time.
- **Ignoring errors in the middle.** The connection can fail after half an answer is on the screen. Catch the error and tell the user that the answer is incomplete.

> **Extra (not in the video):** It is harder to check streamed text for harmful content, because the user sees the beginning before the whole answer exists. OpenAI's guide warns about this for production apps ([OpenAI streaming guide](https://developers.openai.com/api/docs/guides/streaming-responses)). If every answer must be checked first, don't stream it.

## Interview questions

**1. What is streaming, and why do AI apps use it?** (from the video)
The model's answer is sent in small chunks while it is being generated. People judge speed by when the first thing appears, so the app feels faster even though the total time is about the same.

**2. When should you not use streaming?** (from the video)
When the reader is code and not a person, for example when the output is JSON for another function. A part of a JSON object is not valid JSON, so the reader fails. Background jobs, which nobody watches, don't need it either.

**3. Why is `stream` false by default?** (from the video)
Many LLM calls feed other code, which needs the complete answer. One full response is also simpler to handle. You turn streaming on when a person is watching.

**4. What is TTFT?** (from the description)
Time to first token: the time from sending the request until the first piece of the answer arrives. It is the main number behind how fast a chat app feels. Long prompts and long thinking increase it, and streaming lets the user benefit from a low one.

**5. What is the difference between `message` and `delta`?** (extra)
A normal response has `message`, which holds the complete answer. A streamed chunk has `delta`, which holds only the newly generated part. To get the full answer, you join all the deltas in order.

**6. How do you track token usage when streaming?** (extra)
Usage is known only at the end, so it comes in the final chunk. In Groq's Python SDK, read `chunk.x_groq.usage`. Other providers have their own way, so check their docs.

## Quick revision

| Term | Meaning |
|---|---|
| Streaming | Sending the answer in pieces while it is generated |
| Chunk | One piece |
| Delta | The new text inside a chunk |
| TTFT | Time until the first text appears |
| `flush=True` | Show the text immediately |

- A person reads it → stream. Code reads it → don't stream.
- It *feels* faster. The total time is about the same.
- Code change: `stream=True`, loop, `.delta.content`, `end=""`, `flush=True`.

## Practice

1. Run the same long prompt with and without streaming. Measure the time to first text and the total time for both.
2. Remove `end=""`, then `flush=True`, then `if content:`, one at a time. Describe what changes.
3. Add a `/clear` command to the chatbot that empties the memory but keeps the system message.
4. Stream or not? (a) a WhatsApp-style tutor, (b) tagging 5,000 support emails overnight, (c) a voice assistant, (d) a resume parser that returns JSON. Give one reason for each.

## Sources and further reading

- [Groq: text chat and streaming](https://console.groq.com/docs/text-chat)
- [Groq: structured outputs](https://console.groq.com/docs/structured-outputs) and [model deprecations](https://console.groq.com/docs/deprecations)
- [Anthropic: streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)
- [OpenAI: streaming responses](https://developers.openai.com/api/docs/guides/streaming-responses)
- [Nielsen Norman Group: response time limits](https://www.nngroup.com/articles/response-times-3-important-limits/)

← [Previous: Prompt chaining](08-prompt-chaining.md) | [Next: What is RAG?](10-what-is-rag.md) →
