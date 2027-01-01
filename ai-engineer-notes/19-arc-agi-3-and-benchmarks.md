# Lesson 19: ARC-AGI-3 and how to read benchmark claims

> **Video:** [OpenAI Is Lying to US! Full Truth About ARC AGI 3 Test](https://www.youtube.com/watch?v=shSIHIpFjZY) · 6:16 · no code

## In one minute

In September 2026 OpenAI announced its model GPT-6 Astra with a score of **99.9%** on a test called ARC-AGI-3. The test maker's own page also shows **62.7%** for the same model. Both numbers are real. They come from two different **harnesses**, meaning two different setups around the model.

Despite the video's title, his answer to "is someone lying?" is no. [[2:02]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=122s) His message is that half the story misleads people.

The scores will go out of date. The lasting skill is to ask, for any benchmark number: which setup, which test set, measured how, and by whom?

## What you will learn

- What ARC-AGI-3 tests, and why it is hard for AI
- What a harness is, and how it can change a score by more than 35 points
- What "humans score 100%" really means
- Why passing this test does not prove AGI
- A checklist for reading any benchmark claim

## What is ARC-AGI-3? [[0:00]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=0s)

**AGI** means artificial general intelligence. ARC Prize, the nonprofit behind this test, defines it as a system that can acquire any skill a human can, as efficiently as a human can. A **benchmark** is a standard test used to compare models.

ARC-AGI-3 is a set of small, turn-based puzzle games with no instructions. His comparison is GTA 5. Normally the game tells you the story, teaches the controls and explains the first mission. Now imagine being dropped into the middle of a mission with a keyboard in your hands. Nobody tells you the goal, the controls or who your character is. You press buttons, see what happens, and slowly work it out.

That is what the AI must do. It cannot rely on facts it has memorised, because each game is new to it.

| ARC Prize says it tests | In the GTA comparison |
|---|---|
| Exploration | pressing buttons to see what happens |
| Modelling | working out "Y reloads the gun" |
| Goal-setting | working out what the mission wants |
| Planning and execution | finishing the mission |

## Two scores for one model [[2:02]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=122s)

### Standard harness: 62.7%

His story goes like this. You play for 30 minutes, then you are removed from the chair. You may leave one small piece of paper, so you write "don't go to the factory" and "Y reloads the gun". A new person sits down who knows nothing except your paper. What is the factory? Why avoid it? Where do I get a gun? They must work out much of it again. Then they are removed too, and so on.

In this setup the AI is "blacked out" after every move, and only its notes carry forward.

### Provider Adapter harness: 99.9% [[4:02]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=242s)

Now nobody removes you. You play the mission from start to end, and your understanding builds up. He calls this "easy mode" or "provider mode".

"Easy" and "difficult" are his words. ARC Prize calls them the **Standard** harness and the **Provider Adapter** harness, and says they answer two different questions.

| | Standard | Provider Adapter |
|---|---|---|
| Question it answers | How do models compare under the same minimal setup? | How well does a model do with the memory features its maker designed for it? |
| What carries over between moves | A text history, plus notes the model chooses to write | The model's own hidden reasoning, plus summaries of long conversations ("compaction") |
| Astra's best score | 62.7% (max effort) | 99.9% (high effort) |
| Cost of that run | $26,098 | $18,817 |

> **Correction:** The paper story is slightly too harsh. In the Standard harness the model does not see *only* its notes. It also sees a record of its recent moves. What it loses after every action is its private **reasoning**, and in long games the oldest messages are dropped too. A closer picture: the new player gets your notes and a log of the buttons you pressed, but not your thinking. Sources: [ARC Prize's test code](https://github.com/arcprize/arc-agi-3-benchmarking) and [OpenAI's explanation](https://openai.com/index/how-two-settings-tripled-our-arc-agi-3-scores/).

> **Extra (not in the video): compare like with like.** 62.7% and 99.9% also used different effort settings, because each is the best result in its harness. With the *same* setting, ARC Prize's table shows:
>
> | Effort | Standard | Provider Adapter | Gap (points) |
> |---|---|---|---|
> | max | 62.7% | 98.6% | 35.9 |
> | high | 54.8% | 99.9% | 45.1 |

## What is a harness?

A **harness** is all the code around a model that turns it into something you can run: what it is shown, what it remembers, which tools it has, and when it stops. You built one in [Lesson 18](18-first-ai-agent.md). The loop, the `messages` list, the tools and the iteration limit are the harness. The LLM is only one part.

```
            harness
 +---------------------------------+
 |  instructions   memory rules    |
 |  tools          stop conditions |
 |          +---------+            |
 |  input ->|  MODEL  |-> action   |
 |          +---------+            |
 +---------------------------------+
   the benchmark scores ALL of this
```

So a score belongs to a *model plus harness*, not to the model alone. Two lessons follow:

- **When you read scores:** two models measured in different harnesses cannot be compared directly.
- **When you build agents:** improving memory and context can help as much as changing the model. OpenAI reported this for an earlier model, GPT-5.6 Sol, on the public games. Keeping its reasoning and adding compaction raised it from 13.3% to 38.3%, with the same model.

## Did OpenAI lie?

His opinion: no, but many people are sharing only half of it. [[2:02]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=122s) [[6:03]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=363s)

What the primary sources show:

- ARC Prize published both numbers itself and calls both state of the art.
- OpenAI's launch page shows 99.9%, with a footnote saying Astra ran with OpenAI's own harness, "which changes two settings to better match real-world performance".
- The same table lists Claude Opus 5 at 30.2%. That score came from the Standard harness, and the table's footnote does not say so.

So the number is real, and the comparison in the table is not like for like. Whether the footnote is clear enough is a judgement you can make yourself.

## What about Anthropic's models? [[4:02]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=242s)

**Claude Opus 5** scored **30.2%** in the Standard harness, at high effort. (He says "32%" aloud; his own description has 30.2%.) He explains that the easier mode did not exist when it was tested. That fits the record: Opus 5's results are dated July 2026, its Provider Adapter column is empty, and ARC Prize announced in September that it would report both harnesses "going forward".

**Mythos** was not tested, he says, because it is not publicly available. [[5:03]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=303s) Access to it was indeed limited to invited partners at the time.

> **Correction:** He says testing of **Fable** started but hit technical difficulties. The reason ARC Prize published is different. In June 2026 it said it did not run the verified tests on Fable 5 because of Anthropic's new **data-retention terms** for this class of model. ARC Prize normally requires that the provider stores none of the secret test questions. By August the two had agreed on another arrangement, and ARC-AGI-3 testing was described as ongoing. I found no ARC Prize statement about a technical fault. Sources: [ARC Prize, 9 June 2026](https://x.com/arcprize/status/2064399134099153344), [ARC Prize, 5 August 2026](https://x.com/arcprize/status/2085115254829191650), [Fable 5 results](https://arcprize.org/results/anthropic-claude-fable-5).

An empty cell means "no published result". It does not mean zero, and it does not mean the model failed.

## How do humans score 100%?

He raises this question at the start, but the video does not really answer it.

> **Extra (not in the video):** The score is not "percent of games finished" or accuracy. It is called **RHAE** (Relative Human Action Efficiency), and it asks how many *actions* you needed compared with a human:
>
> ```
> level score = (human actions / AI actions)²      capped at 1.15
> unfinished level = 0
> ```
>
> The human number is the **median** (the middle value) among people who finished that level on their first try.
>
> Example: the human baseline is 50 actions and the AI takes 100. The score is (50 / 100)² = 0.25, so 25%, even though the level was completed.
>
> Later levels count more. Take a three-level game with weights 1, 2 and 3:
>
> | Level | Human | AI | Level score | Weight × score |
> |---|---|---|---|---|
> | 1 | 10 | 10 | 1.00 | 1.00 |
> | 2 | 20 | 40 | 0.25 | 0.50 |
> | 3 | 30 | not finished | 0 | 0 |
>
> Game score = 1.50 / 6 = **25%**.
>
> So 100% means "every level finished, at least as efficiently as the median successful human". It does not mean that every person gets 100%. ARC Prize's claim is that every game *can* be solved by untrained people: at least two of about ten testers had to finish each one. OpenAI estimates that the average tester scored 48% on the public games.

## Does passing mean AGI? [[5:03]](https://www.youtube.com/watch?v=shSIHIpFjZY&t=303s)

No, and he explains why with a school comparison. If you fail the 10th class exam, you cannot go on to engineering. But passing it does not make you an engineer: there are more exams ahead. In logic terms, the test is **necessary but not sufficient**.

| Statement | True? |
|---|---|
| A system that fails is not AGI | This is the idea behind the test |
| A system that passes is AGI | No |

The test makers agree. ARC Prize wrote that filling up the benchmark would not be "proof of achieving AGI" and, about Astra, "we are not claiming that it is AGI". It also says a future AGI should be able to solve ARC-AGI-3 in the Standard harness. I did not find the exact phrase "necessary but not sufficient" in the ARC Prize pages I read, but these two statements express it.

ARC Prize also lists the limits: the games are small, closed and follow fixed rules, and the real world does not.

## A checklist for any benchmark claim

> **Extra (not in the video):**
>
> | Ask | Why | In this story |
> |---|---|---|
> | Which harness? | It can move the score more than a new model does | 62.7% or 99.9% |
> | Which settings? | More effort or more tries can raise a score | max or high effort |
> | Which test set? | Public questions may have been seen in training | Astra's scores here are on the "semi-private" set |
> | What does the number measure? | "%" is not always accuracy | action efficiency against humans |
> | Who ran it? | Companies choose what to show | ARC Prize ran and published these |
> | Are the others measured the same way? | Otherwise the ranking means little | Opus 5 had only a Standard score |
> | What did it cost? | A high score may be too expensive to use | about $19,000 to $26,000 per run |
> | Is anything missing? | A dash is not a zero | Fable, Mythos |
> | Does it match *your* task? | Puzzle games are not customer support | test on your own examples |

The last row matters most when you build something. Use public scores to choose two or three candidates, then test those on your own data. [Lesson 24](24-agent-evaluation.md) shows how to evaluate an agent.

## How quickly scores age

> **Extra (not in the video):** These are best scores from the [ARC Prize leaderboard](https://arcprize.org/leaderboard), read on 1 January 2027:
>
> | Model | Date listed | Standard | Provider Adapter |
> |---|---|---|---|
> | Claude Opus 5 | Jul 2026 | 30.2% | not reported |
> | GPT-6 Astra | Sep 2026 | 62.7% | 99.9% |
> | Claude Fable 5.2 | Nov 2026 | 81.2% | 97.7% |
> | GPT-6.3 Astra | Dec 2026 | 83.0% | 100.0% |
> | Claude Opus 5.6 | Dec 2026 | 86.6% | 100.0% |
>
> Four months after the video, several models are at or near 100% in one harness, so that column hardly separates them any more. A benchmark in this state is called **saturated**. The Standard column still shows differences.

## Common mistakes

- Quoting a score without its harness.
- Reading the percentage as accuracy. Here it is efficiency compared with humans.
- Reading a dash as a failure.
- Treating a test score as proof of AGI.
- Trusting a headline, including this video's title, without reading the content.

## Interview questions

The first three are questions he raises in the video.

**1. How can one model have two scores on the same test?**
The harness was different. One gave the model a minimal shared setup that dropped its reasoning after each move. The other used the provider's own memory features. The score describes the model and the setup together.

**2. Does passing ARC-AGI-3 make a model AGI?**
No. Failing suggests that something is missing, but passing only shows ability in small, closed puzzle games. The test's creators say so themselves.

**3. Is a company lying when it shows the higher number?**
Not if the result is real and the setup is stated. It can still mislead when the setup sits in a footnote, or when rivals are shown under different conditions. Check the source before repeating it.

**4. What is an agent harness?**
The code around the model: instructions, memory, tools, limits and the loop. Two products using the same model can perform very differently because of it.

**5. How would you choose a model for a real project?**
Use public benchmarks to make a shortlist. Then run the candidates on a set of your own real examples in the same harness, and compare quality, cost and speed.

## Quick revision

| Item | Remember |
|---|---|
| ARC-AGI-3 | Games with no instructions; the AI must discover the rules and the goal |
| 62.7% | Astra, Standard harness, max effort |
| 99.9% | Astra, Provider Adapter harness, high effort |
| 30.2% | Claude Opus 5, Standard harness, high effort |
| Harness | Everything around the model |
| RHAE | (human actions / AI actions)², so efficiency and not accuracy |
| Human 100% | Matching the median successful human on every level |
| AGI? | Necessary, not sufficient |

## Practice

1. Play one public game at [arcprize.org/tasks](https://arcprize.org/tasks?v=3) without reading any help. Write down when you understood the controls, and when you understood the goal.
2. The human baseline is 40 actions and an AI needs 50. What is its level score? (Answer: (40 / 50)² = 0.64, so 64%.)
3. Find a recent model announcement. Fill in the checklist above for one of its numbers. Which rows can you not answer?
4. Take your agent from Lesson 18. Change only the harness, for example by removing old messages from `messages`, and see how the answers change with the same model.

## Sources and further reading

- [ARC Prize: GPT-6 Astra on ARC-AGI-3](https://arcprize.org/blog/astra)
- [ARC Prize: testing policy](https://arcprize.org/policy)
- [ARC Prize: scoring method (RHAE)](https://docs.arcprize.org/methodology)
- [ARC Prize: human dataset](https://arcprize.org/blog/arc-agi-3-human-dataset) and [technical report](https://arxiv.org/abs/2603.24621)
- Results pages: [Claude Opus 5](https://arcprize.org/results/anthropic-claude-opus-5), [Claude Fable 5.1](https://arcprize.org/results/anthropic-claude-fable-5-1)
- [OpenAI: GPT-6 Astra](https://openai.com/index/gpt-6-astra/) (see footnote 1)
- [OpenAI: how two settings tripled our ARC-AGI-3 scores](https://openai.com/index/how-two-settings-tripled-our-arc-agi-3-scores/)
- [Anthropic: Claude Mythos](https://www.anthropic.com/claude/mythos)

← Previous: [Lesson 18: Your first AI agent](18-first-ai-agent.md) | Next: [Lesson 20: LangGraph basics](20-langgraph-basics.md) →
