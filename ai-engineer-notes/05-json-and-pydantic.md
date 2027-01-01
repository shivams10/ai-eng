# Lesson 5: Structured output with JSON and Pydantic

> **Video:** [Ep:05-Pydantic+JSON](https://www.youtube.com/watch?v=j7Re_09T-co) · 39:58 · **Code:** [week1/day4](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week1/day4)

## In one minute

An LLM normally replies with a paragraph. That is fine for a person, but in real products another *program* usually reads the reply, and programs are bad at pulling facts out of paragraphs. So we ask for **structured output**: the same information in a fixed format. The usual format is **JSON**, which is simple labelled data. **Pydantic** is a Python library where you describe exactly which fields you want. You send that description to the LLM, switch on JSON mode, and turn the reply into a Python object you can use as `ticket.email`.

## What you will learn

- Why plain text from an LLM is hard for code to use
- What JSON is, and why every language can read it
- How to describe your data with Pydantic, and what a *schema* is
- How to ask for JSON with `response_format` and a system prompt
- How to read the JSON in Python
- What JSON mode does **not** guarantee, and how to check the result

## The problem: text is for humans

*[2:01](https://www.youtube.com/watch?v=j7Re_09T-co&t=121s) to [13:05](https://www.youtube.com/watch?v=j7Re_09T-co&t=785s)*

Until now you sent a string (text), received a string, printed it and read it yourself. That works when a human is at the end.

In a company, he says, about 90% of the time the output goes into **other code**. An AI system may run a million times a day, and nobody reads a million paragraphs. Some program, in Java, Go, JavaScript or anything else, reads the reply and decides what to do next.

### His example: a customer complaint

A customer writes an email:

> Hi, my name is Pratyush and I bought an iPhone from your store. It stopped working. Please contact me at abc@gmail.com. Regards, Pratyush, 82155...

You need four things: name, email, phone and issue. A human finds them in seconds. An LLM finds them too, but replies like this:

```text
Sure, let me help you with this!
**Name:** Pratyush
**Phone number** is 82155
Email is abc@gmail.com. The issue is about electronics.
```

The information is there, but imagine writing code to pull it out. You would search for "Name", skip the stars, skip the colon or perhaps "is", and find where the value ends. Picking text apart like this is called **parsing**. And next time the model may say "Customer: Pratyush", and your code breaks.

He shows this live ([31:17](https://www.youtube.com/watch?v=j7Re_09T-co&t=1877s)). The reply begins with "Here is the personal information", with one star before each name. When he raises the temperature and runs it again, there are two stars before and after. Same prompt, different shape.

**His warning:** the developer who has to use your output will be angry with you, and will spend more than half their time on parsing.

### The watchman

*[18:09](https://www.youtube.com/watch?v=j7Re_09T-co&t=1089s)*

A watchman notes every visitor. He can write in two ways:

| Unstructured | Structured |
|---|---|
| "Pratyush came at 2 in the afternoon in a car with number DL..." | Name: Pratyush<br>Number plate: DL XE 7338 |
| Every line is different | Every line has the same shape |
| The boss must read 100 stories | The boss can scan 100 rows |

The second one is **structured output**: every entry has the same labelled parts.

## JSON

*[13:05](https://www.youtube.com/watch?v=j7Re_09T-co&t=785s)*

**JSON** stands for JavaScript Object Notation. It was not invented for LLMs. Computers in different cities, running different languages, have long needed a shared way to exchange data, and JSON became the common choice.

```json
{
  "name": "Pratyush",
  "email": "abc@gmail.com",
  "phone": "82155",
  "issue": "electronics"
}
```

The rules:

- Curly braces `{ }` around the object
- `"key": value` pairs, separated by commas
- Keys always in **double** quotes
- Text values in double quotes; numbers, `true`, `false` and `null` without quotes
- No comma after the last pair

Why it works so well: people can read it, and every popular language has a ready library for it. Instead of hunting through a paragraph, the next program asks for `phone` and gets it.

You may hear "JSON file", as he says too. JSON is a text *format*. It can be in a file, but here it is simply a string in the LLM's reply.

> **Correction: keep phone numbers as text.** He suggests storing the phone number as a number (int). In practice, use a string. A number cannot start with 0 and cannot contain `+91` or spaces. With an `int` field, Pydantic turns `"09876543210"` into `9876543210`, losing the zero, and rejects `"+91 98765"` completely (I tested both). Simple rule: if you will never do arithmetic with it, it is text. This applies to PIN codes and ID numbers too.

## Pydantic: describe what you want

*[21:11](https://www.youtube.com/watch?v=j7Re_09T-co&t=1271s)*

How do you tell a program "I need exactly these fields, and nothing else"? With **Pydantic**, a Python library that describes data and checks it.

```python
from pydantic import BaseModel


class Ticket(BaseModel):
    name: str
    email: str
    issue: str
```

Reading it:

- `class Ticket` describes one support ticket.
- `(BaseModel)` gives the class Pydantic's abilities. Without it, it is an ordinary class.
- Each line is a field and its **type**. `str` means text, `int` a whole number, `float` a decimal, `bool` true or false, `list[str]` a list of texts.

The customer may also write their father's name, their address or their Aadhaar number. None of these is in `Ticket`, so you are not asking for them.

### Schema: the same description, for the LLM

*[23:12](https://www.youtube.com/watch?v=j7Re_09T-co&t=1392s)*

The LLM cannot see your Python class. So we turn the class into a **schema**, which is a written description of the shape of the data. He calls it a framework.

```python
import json

from pydantic import BaseModel


class Ticket(BaseModel):
    name: str
    email: str
    issue: str


print(json.dumps(Ticket.model_json_schema(), indent=2))
```

Real output:

```text
{
  "properties": {
    "name": {
      "title": "Name",
      "type": "string"
    },
    "email": {
      "title": "Email",
      "type": "string"
    },
    "issue": {
      "title": "Issue",
      "type": "string"
    }
  },
  "required": [
    "name",
    "email",
    "issue"
  ],
  "title": "Ticket",
  "type": "object"
}
```

It says: an object with three text properties, all required. Think of a blank form. The schema is the empty form, and the LLM's job is to fill it in.

## Asking the LLM for JSON

*[24:13](https://www.youtube.com/watch?v=j7Re_09T-co&t=1453s)*

Two things are needed **together**.

**1. Turn on JSON mode** with the `response_format` parameter:

```python
response_format = {"type": "json_object"}
```

**2. Say it in the system prompt, and include the schema.** This uses the system role from [lesson 3](03-system-role-and-temperature.md):

```python
schema = Ticket.model_json_schema()

system_prompt = f"""
Extract the information from the ticket.
Return the output as JSON matching this schema:
{schema}
"""
```

The `f` before the quotes makes it an **f-string**: Python replaces `{schema}` with the real schema. Three quotes allow the text to run over several lines.

The full flow:

```mermaid
flowchart LR
    A[Ticket class] -->|model_json_schema| B[Schema]
    B --> C[System prompt]
    D[Customer email] --> E[User prompt]
    C --> F[LLM + JSON mode]
    E --> F
    F --> G[JSON text]
    G -->|json.loads| H[Python dictionary]
    H -->|"Ticket(**data)"| I[Checked Ticket object]
```

> **Correction: JSON mode does not guarantee your schema.** He says this system ensures that the output is JSON *and* follows your schema. Only the first part comes from JSON mode. Groq's documentation states that JSON Object Mode gives valid JSON syntax but does **not** enforce a schema, and can sometimes fail with an error ([Structured Outputs: JSON Object Mode](https://console.groq.com/docs/structured-outputs#json-object-mode)). The model follows your schema only because you asked in the prompt. It usually does, but it can miss a field or rename one. The real check happens at the end, in `Ticket(**data)`, which raises an error if something is wrong.

## Reading the JSON in Python

*[37:22](https://www.youtube.com/watch?v=j7Re_09T-co&t=2242s)*

The reply *looks* like a dictionary, but it is still a string. Two steps make it useful:

```python
import json

from pydantic import BaseModel


class Ticket(BaseModel):
    name: str
    email: str
    issue: str


# Pretend this text came back from the LLM
raw_json = '{"name": "Pratyush", "email": "abc@gmail.com", "issue": "iPhone not working"}'

data = json.loads(raw_json)  # text -> Python dictionary
print(type(raw_json).__name__, "->", type(data).__name__)
print(data["email"])

ticket = Ticket(**data)      # dictionary -> checked Ticket object
print(ticket.email)
```

Real output:

```text
str -> dict
abc@gmail.com
abc@gmail.com
```

- `json.loads` means "load from string". It turns JSON text into a Python dictionary.
- `Ticket(**data)`: the `**` opens the dictionary and passes each pair as a named argument, the same as writing `Ticket(name="Pratyush", email="abc@gmail.com", issue="...")`. Pydantic checks every field at this moment.

On the board he writes `data_file.phone` straight after loading the JSON. In Python, a dictionary needs square brackets: `data["phone"]`. The dot style works only after you create the Pydantic object, and that is what his real code does.

**Extra (not in the video):** `Ticket.model_validate_json(raw_json)` does both steps in one line.

## Two errors he meets, and what they teach

*[35:21](https://www.youtube.com/watch?v=j7Re_09T-co&t=2121s)*

**Error 1:** `type object 'Ticket' has no attribute 'model_json_schema'`

He wrote `class Ticket:` and forgot `(BaseModel)`. He had imported `BaseModel` but never used it. Without it, the class has none of Pydantic's methods.

**Error 2:** the messages must contain the word "json" in some form

JSON mode was on, but his prompt never said "JSON". The API refuses that combination. He explains the two parts well: the parameter tells the *API*, and the prompt tells the *model*. You need both.

## Full example

Based on his `json_pydantic.py`, with error handling added.

```python
import json
import os

from dotenv import load_dotenv
from groq import Groq
from pydantic import BaseModel, ValidationError

load_dotenv()
my_api_key = os.getenv("GROQ_API_KEY")
if not my_api_key:
    raise ValueError("GROQ_API_KEY not found. Check your .env file.")

client = Groq(api_key=my_api_key)
MODEL = "openai/gpt-oss-120b"  # the video uses llama-3.3-70b-versatile (retired)


# 1. The fields we want, and nothing else
class Ticket(BaseModel):
    name: str
    email: str
    issue: str


# 2. Tell the model about them (the word JSON must appear)
system_prompt = f"""
Extract the customer's information from the ticket.
Return only JSON that matches this schema:
{json.dumps(Ticket.model_json_schema())}
"""

# 3. A messy customer message, with details we did not ask for
text = (
    "Hello, my name is Pratyush. I had a bad day yesterday. I have an iPhone "
    "which is not working at all. My address is Delhi. My email is abc@gmail.com."
)

response = client.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": f"This is a customer ticket:\n{text}"},
    ],
    response_format={"type": "json_object"},  # JSON mode
    temperature=0,                            # extraction needs no creativity
)

raw_json = response.choices[0].message.content
print("Raw reply:", raw_json)

# 4. Text -> dictionary -> checked object
try:
    ticket = Ticket(**json.loads(raw_json))
except (json.JSONDecodeError, ValidationError) as error:
    print("The model's answer was not usable:", error)
else:
    print("Name: ", ticket.name)
    print("Email:", ticket.email)
    print("Issue:", ticket.issue)
```

Install with `uv add groq python-dotenv pydantic`.

Sample output (an illustration, not a real run):

```text
Raw reply: {"name": "Pratyush", "email": "abc@gmail.com", "issue": "iPhone is not working at all"}
Name:  Pratyush
Email: abc@gmail.com
Issue: iPhone is not working at all
```

The address and the bad day are gone, because `Ticket` has no field for them. In the video he adds a line about a break-up to the complaint, and it is ignored in the same way.

Differences from his code: `temperature=0` (his description recommends it for extraction, but his code does not set it), `json.dumps` so that the schema is sent as real JSON, and the `try` block.

## Going further

**Extra (not in the video).** The video description mentions `Literal` types and validation errors, but they are not shown in the video.

### Limit the allowed values

With `issue: str` the model may write "electronics", "Electronic" or "phone problem", and your code must handle all of them. `Literal` allows only the values you list. Also, a real customer may not give an email. `str | None` allows an empty value, so that the model is not pushed to **invent** one.

```python
from typing import Literal

from pydantic import BaseModel, ValidationError


class Ticket(BaseModel):
    name: str
    email: str | None  # None when the customer gave no email
    category: Literal["electronics", "food", "other"]


answers = {
    "good": '{"name": "Pratyush", "email": null, "category": "electronics"}',
    "extra field": '{"name": "Pratyush", "email": null, "category": "food", "city": "Delhi"}',
    "missing field": '{"name": "Pratyush", "category": "food"}',
    "value not allowed": '{"name": "Pratyush", "email": null, "category": "mobile"}',
    "not JSON": 'Sure! Here is the data: {"name": "Pratyush"}',
}

for label, text in answers.items():
    try:
        print(f"{label}: OK ->", Ticket.model_validate_json(text))
    except ValidationError as error:
        first = error.errors()[0]
        print(f"{label}: REJECTED -> {first['loc']} {first['msg']}")
```

Real output:

```text
good: OK -> name='Pratyush' email=None category='electronics'
extra field: OK -> name='Pratyush' email=None category='food'
missing field: REJECTED -> ('email',) Field required
value not allowed: REJECTED -> ('category',) Input should be 'electronics', 'food' or 'other'
not JSON: REJECTED -> () Invalid JSON: expected value at line 1 column 1
```

Notice "extra field": by default Pydantic **drops** unknown fields without an error. To reject them instead, set `extra="forbid"`, as in the next example.

Also know the limit of this check. Pydantic tests the *shape*, not the *truth*. If the model returns the wrong person's email in the right format, it passes.

### Strict mode: let the provider enforce the schema

Newer models support **Structured Outputs**. You send the schema as a parameter, and with `strict: True` the model cannot produce anything that breaks it. On Groq this works on a few models, including `openai/gpt-oss-120b` ([docs](https://console.groq.com/docs/structured-outputs)).

| | JSON mode (this video) | Structured Outputs, strict |
|---|---|---|
| Setting | `{"type": "json_object"}` | `{"type": "json_schema", ...}` |
| Valid JSON | Usually; sometimes an error | Always |
| Follows your schema | Not guaranteed | Guaranteed |
| Models on Groq | All | A few |
| "JSON" needed in the prompt | Yes | The schema is a parameter |

```python
import os
from typing import Literal

from dotenv import load_dotenv
from groq import Groq
from pydantic import BaseModel, ConfigDict

load_dotenv()
client = Groq(api_key=os.getenv("GROQ_API_KEY"))


class Ticket(BaseModel):
    model_config = ConfigDict(extra="forbid")  # strict mode requires this

    name: str
    email: str | None  # may be null, but must always be present
    category: Literal["electronics", "food", "other"]


response = client.chat.completions.create(
    model="openai/gpt-oss-120b",
    messages=[
        {"role": "system", "content": "Extract the ticket details. Use null if something is missing."},
        {"role": "user", "content": "I am Asha. The pizza I ordered was cold."},
    ],
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "ticket",
            "strict": True,
            "schema": Ticket.model_json_schema(),
        },
    },
)
print(Ticket.model_validate_json(response.choices[0].message.content))
```

Sample output (an illustration, not a real run):

```text
name='Asha' email=None category='food'
```

Strict mode has two rules: every field must be required (write "optional" as `str | None` with no default value), and extra fields must be forbidden.

Learn JSON mode first, because it works everywhere. Use strict mode when your model supports it.

## His homework: a resume checker

*[1:01](https://www.youtube.com/watch?v=j7Re_09T-co&t=61s) and [38:22](https://www.youtube.com/watch?v=j7Re_09T-co&t=2302s)*

Build a small tool for an HR person:

1. Read a resume (PDF or Word).
2. Take HR's requirements: experience, skills, projects.
3. Extract the same fields from the resume, using what you learned here.
4. Compare the two and give a match percentage, such as 82% (call the person) or 38% (do not).

He builds it in the next video. **Extra advice:** let the LLM only *extract* the fields, and calculate the percentage in normal Python. LLMs are unreliable at arithmetic ([lesson 17](17-why-llms-fail-at-maths.md)), and you can explain a score your own code calculated. A real hiring decision should also have a human in it.

## Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| `class Ticket:` without `(BaseModel)` | No attribute `model_json_schema` | Inherit from `BaseModel` |
| JSON mode without the word "JSON" in the prompt | The API returns an error | Say "Return JSON" in the prompt |
| Schema created but not put in the prompt | Valid JSON with fields you did not expect | Insert `{schema}` in the f-string |
| Forgetting the `f` in `f"""` | The model sees the literal text `{schema}` | Add the `f` |
| `data.name` on a dictionary | `AttributeError` | `data["name"]`, or make a `Ticket` first |
| Skipping validation | A missing field breaks something later | Always create the Pydantic object |
| Required field that the customer may not give | The model may invent a value | Use `str \| None` |
| Output limit too small | JSON cut in the middle, cannot be read | Check `finish_reason` ([lesson 4](04-tokens-explained.md)) |

## Interview questions

He does not list interview questions in this video. The first three follow directly from what he teaches; the rest are mine.

**1. Why do we need structured output from an LLM?**
Because in most products another program reads the answer. Free text changes shape every time, so parsing it is slow and breaks easily. A fixed format such as JSON lets the next program read each field directly.

**2. What is Pydantic, and how do you use it with an LLM?**
It is a Python library for describing and checking data. I write a class with typed fields, create its JSON schema and give that to the model. When the reply arrives, I load it into the same class, which checks it and gives me a normal Python object.

**3. Why must you mention JSON in the prompt when `response_format` is already set?**
The API requires it and returns an error otherwise. The parameter controls the format on the API's side, and the prompt tells the model what to write and which fields to fill.

**4. Does JSON mode guarantee that the output matches my schema?**
No. It gives valid JSON syntax, not the right fields. I validate with Pydantic, or use strict structured outputs where the schema itself is enforced.

**5. What do you do when validation fails?**
Catch the error, send the model its previous answer with the error message, and ask it to correct it, with a limit of two or three tries. If it still fails, log it and pass it to a person or a fallback. I would also check whether the output was cut off.

**6. Which temperature would you use for extraction?**
0 or close to it. There is one right answer in the text, so randomness can only hurt. It makes results more consistent, but I still validate.

## Quick revision

| Term | Remember |
|---|---|
| Unstructured output | A paragraph, good for people |
| Structured output | Fixed, labelled fields, good for code |
| JSON | `{"key": value}` text that every language can read |
| Pydantic `BaseModel` | Describes and checks your data |
| Schema | The blank form the LLM fills in |
| `response_format` | Turns on JSON mode |
| `json.loads` | JSON text → dictionary |
| `Ticket(**data)` | Dictionary → checked object |
| JSON mode | Valid JSON, but **not** your schema |
| Strict mode | Valid JSON **and** your schema |

The recipe: **class → schema → system prompt + JSON mode → `json.loads` → validate → use.**

## Practice

1. Add `phone: str | None` and `city: str | None` to `Ticket`. Test one message that has them and one that does not.
2. Cause both of his errors on purpose: remove `(BaseModel)`, then remove the word "JSON" from the prompt. Read the messages.
3. Make a `Recipe` class with `title: str`, `minutes: int` and `ingredients: list[str]`, and extract it from a recipe paragraph.
4. Write a retry: if validation fails, send the error back to the model and try again, at most two more times.

## Sources and further reading

- [His code for day 4](https://github.com/perryvegehan/padho_with_pratyush_Ai_Enginner/tree/main/week1/day4)
- [Groq: Structured Outputs and JSON Object Mode](https://console.groq.com/docs/structured-outputs)
- [Pydantic: Models](https://pydantic.dev/docs/validation/latest/concepts/models/)
- [Python `json` module](https://docs.python.org/3/library/json.html)
- [Groq deprecations](https://console.groq.com/docs/deprecations)

---

[← Previous: Tokens explained](04-tokens-explained.md) | [Next: Prompt engineering →](06-prompt-engineering.md)
