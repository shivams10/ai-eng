# Lesson 32: Multimodal AI

> **Video:** [Inside The Scenes: MultiModal AI](https://www.youtube.com/watch?v=v9HOIdSYLD0) · 24:45 · **Code:** none (this is a concept lesson)

## In one minute

Until now we only sent text to the LLM. **Multimodal AI** can also take images, documents, audio and video. The LLM itself still works only with numbers, so the whole question is: how do we turn a picture, a sound or a video into numbers that keep the meaning? An image becomes pixels and goes through a **vision encoder**. A sound becomes thousands of measurements per second. A video becomes a set of images, and the model looks at only some of them because each one costs tokens.

## What you will learn

- What a modality is, and why text alone is not enough
- How an image becomes numbers: pixels, RGB and the vision encoder
- When OCR is enough, and when it fails
- How sound becomes numbers, and why the tone of voice can get lost
- Why video is expensive, and how frame sampling helps

## What is a modality? [[0:00]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=0s)

Humans have five senses. Each one tells us something the others cannot. You see what food looks like, but you must touch it to know whether it is hot. A **modality** is one such form of information.

An AI with only text misses a lot in the same way. Today you can give a model:

| Modality | Example | The problem to solve |
|---|---|---|
| Text | A question | Already solved with tokens and embeddings |
| Image | A photo | Turn pixels into meaning |
| Document | PDF, scanned notes | Text, plus drawings and charts |
| Audio | A voice message | Words, and the tone of voice |
| Video | A screen recording | Many images and sound, in order |

There is no touch or smell in LLMs. He jokes that touch will come when somebody builds a robot.

### The one idea behind everything [[3:03]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=183s)

```mermaid
flowchart LR
    T[Text] --> E1[Tokens and embeddings]
    I[Image] --> E2[Vision encoder]
    A[Audio] --> E3[Audio encoder]
    V[Video] --> E4[Chosen frames + sound]
    E1 --> L[LLM: only sees numbers]
    E2 --> L
    E3 --> L
    E4 --> L
    L --> O[Answer]
```

He compares it to your brain. Light, sound and smell never enter the brain. Only electrical signals do. In the same way, only numbers enter an LLM. What changes between modalities is **how you turn them into numbers**. For text, see [Lesson 11: embeddings](11-embeddings.md).

## Images [[4:05]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=245s)

### Pixels and RGB

A computer cuts an image into a grid of tiny squares. Each square is a **pixel**. Each pixel has three numbers from 0 to 255, for **red, green and blue** (RGB):

| Colour | Red | Green | Blue |
|---|---|---|---|
| Black | 0 | 0 | 0 |
| White | 255 | 255 | 255 |
| Pure red | 255 | 0 | 0 |
| Yellow | 255 | 255 | 0 |

Every colour on the screen is a mix of these three.

How many numbers is one image? For 224 × 224 pixels [[7:07]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=427s):

```text
224 x 224     = 50,176 pixels
50,176 x 3    = 150,528 numbers
```

> **Correction:** He calls 224 × 224 a "standard image". It is a common **input size for vision models**, not the size of normal photos. A Full HD picture is 1920 × 1080, which is 6,220,800 numbers. Large pictures are made smaller or cut into tiles before the model reads them.

### The vision encoder [[8:09]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=489s)

150,528 numbers do not say "dog". A **vision encoder** is a model that has seen a huge number of images and has learned which patterns matter. It turns pixels into a form that carries meaning, and then the LLM can answer questions about the picture.

He explains the training like teaching a child. Show many pictures. A right answer earns a chocolate, and a wrong answer gets a scolding.

> **Correction:** He calls this reinforcement learning and says that all machine learning works this way today. Reinforcement learning (learning from rewards) is only **one** kind. Learning from pictures with the right label is **supervised learning**. Many vision encoders, such as CLIP, learn by **matching pictures with their captions**. CLIP used 400 million image and text pairs. ([CLIP paper](https://arxiv.org/abs/2103.00020)) The idea of "guess, compare with the right answer, improve" is still a fair picture of training.

> **Correction:** He says the encoder produces **text** that describes the image, and that this text goes to the LLM. In common designs such as LLaVA, it produces **embeddings** (lists of numbers). A small connecting layer turns them into a form the LLM can read, next to your text tokens. ([LLaVA-1.5 paper](https://arxiv.org/html/2310.03744)) Why it matters: a text description loses detail, while embeddings keep much more. His own main idea, "only numbers reach the LLM", is the correct one.

### Try it: an image is only numbers

> **Extra (not in the video):** Many vision encoders do not read single pixels. They cut the image into small squares called **patches**, for example 16 × 16 pixels, and treat each patch a little like a word. Run with `uv run --with numpy pixels.py`.

```python
import math
import numpy as np

photo = np.zeros((224, 224, 3), dtype=np.uint8)     # height, width, 3 colours: all black
photo[:, :112] = [255, 0, 0]                        # paint the left half red
print(photo.shape, "=", photo.size, "numbers")
print("top-left pixel:", photo[0, 0], " top-right pixel:", photo[0, 223])

patches = photo.reshape(14, 16, 14, 16, 3).swapaxes(1, 2).reshape(196, -1)   # cut into 16x16 squares
print("patches:", patches.shape[0], " numbers in each patch:", patches.shape[1])

def claude_tokens(width, height):                   # one token per 28x28 block, before any resizing
    return math.ceil(width / 28) * math.ceil(height / 28)

print("1000x1000 image:", claude_tokens(1000, 1000), "tokens")
```

Real output:

```text
(224, 224, 3) = 150528 numbers
top-left pixel: [255   0   0]  top-right pixel: [0 0 0]
patches: 196  numbers in each patch: 768
1000x1000 image: 1296 tokens
```

> **Extra (not in the video): what an image costs.** Each provider counts differently (checked 1 January 2027).
>
> | Provider | Rule | Example |
> |---|---|---|
> | Claude | 1 token per 28 × 28 block. Large images are made smaller first | 1000 × 1000 = 1,296 tokens |
> | Gemini | 258 tokens if both sides are at most 384 pixels. Larger images are cut into tiles of 258 tokens each | 960 × 540 = 6 tiles = 1,548 tokens |
> | Groq, `qwen/qwen3.8-27b` | 2,048 tokens per image, at most 3 images per request | 3 images = 6,144 tokens |
>
> So one picture can cost as much as about 1,000 words. Make images smaller when you do not need fine detail.

## Documents [[9:11]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=551s)

There are two kinds:

1. **Normal PDF or Word files.** The text is stored inside. A parser (a program that reads the file) takes it out, as in the resume project. Easy.
2. **A photo or scan**, such as a page from your notebook. It looks like a document, but it is an image. There is no text inside to copy.

### OCR [[10:13]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=613s)

**OCR** (Optical Character Recognition) reads the letters in a picture and gives you text. It is an old technology and works well for plain pages.

It fails when the meaning is in the **drawing**. His example is a sales chart:

```text
        40%
 30%    ███
 ███    ███    20%
 ███    ███    ███
 2024   2025   2026
```

OCR returns only the words it finds:

```text
30 2024 40 2025 20 2026
```

Is this sales? Is it a bar chart? Which number belongs to which year? The LLM has to guess. A vision encoder sees the bars **and** the labels, so the model understands "sales were highest in 2025".

| | OCR | Vision encoder |
|---|---|---|
| Output | Text only | The meaning of the whole picture |
| Good for | Printed pages, receipts | Charts, diagrams, photos, layout |
| Weak at | Drawings, arrows, charts | Can misread small text or exact numbers |

He says that advanced models use a **combined approach**. A page of plain text is quick, while notes with graphs take longer and can contain small mistakes.

> **Extra (not in the video):** A practical order for your projects: first try to extract the text. If almost nothing comes out, the page is a scan, so use OCR or a vision model. For charts, use a vision model, and check important numbers yourself.

## Audio [[13:13]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=793s)

### Sound becomes numbers

Sound is vibration in the air. The vibration reaches your ear, and your brain gets an electrical signal. A microphone does a similar thing: it measures the vibration again and again and writes down a number each time.

At 16 kHz it writes **16,000 numbers per second**. One minute is 16,000 × 60 = 960,000 numbers.

> **Correction:** He describes 16 kHz as the sound's **frequency**. It is the **sampling rate**: how often the microphone measures. The frequency of a sound is how fast the air vibrates, which we hear as high or low. Speech has most of its energy between about 100 and 4,000 Hz. A sampling rate of 16,000 per second can capture frequencies up to half of that, 8,000 Hz, so it is enough for speech. ([Sampling](https://en.wikipedia.org/wiki/Sampling_(signal_processing)))

### Speech to text, and the lost tone [[15:13]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=913s)

A speech recognition model has learned from a very large number of recordings. **Whisper** from OpenAI is a well-known free one: audio in, text out.

But the words are not everything. Say "get lost, crazy" playfully to your girlfriend, or angrily to an enemy. The words are the same, and the meaning is the opposite. Whisper writes the same text for both, so the emotion is gone.

### The spectrogram [[16:13]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=973s)

A **spectrogram** is a picture of sound. Time goes from left to right, and frequency goes from bottom to top. It shows where the voice went up or down. A model that reads it can notice the tone as well as the words.

> **Correction:** He presents the spectrogram as a different technique from Whisper. In fact, Whisper **also** turns the sound into a spectrogram first. ([Whisper on GitHub](https://github.com/openai/whisper)) The tone gets lost at the other end, because Whisper's **output** is only text. To keep the tone, use a model that takes the audio itself and can answer questions about it. Gemini's documentation, for example, lists emotion detection and non-speech sounds such as sirens. ([Gemini audio docs](https://aistudio.google.com/docs/audio))

```text
Route 1:  audio -> Whisper -> text -> LLM        cheap and simple, tone is lost
Route 2:  audio -> multimodal model -> answer    the tone can be used
```

### Try it: a tiny spectrogram

> **Extra (not in the video):** This code makes one second of sound: first a low tone, then a higher one. Then it finds the loudest frequency in each tenth of a second. Run with `uv run --with numpy sound.py`.

```python
import numpy as np

RATE = 16_000                                        # samples per second
t = np.arange(RATE) / RATE                           # the times in one second
voice = np.sin(2 * np.pi * 200 * t)                  # first half: a low 200 Hz tone
voice[RATE // 2:] = np.sin(2 * np.pi * 800 * t[RATE // 2:])   # second half: a higher 800 Hz tone
print("numbers in 1 second:", len(voice))

WINDOW = 1600                                        # look at 0.1 second at a time
for start in range(0, RATE, WINDOW):                 # this loop is a tiny spectrogram
    strength = np.abs(np.fft.rfft(voice[start:start + WINDOW]))
    loudest = np.argmax(strength) * RATE / WINDOW
    print(f"{start / RATE:.1f} s: {loudest:.0f} Hz")
```

Real output:

```text
numbers in 1 second: 16000
0.0 s: 200 Hz
0.1 s: 200 Hz
0.2 s: 200 Hz
0.3 s: 200 Hz
0.4 s: 200 Hz
0.5 s: 800 Hz
0.6 s: 800 Hz
0.7 s: 800 Hz
0.8 s: 800 Hz
0.9 s: 800 Hz
```

The raw 16,000 numbers look like noise to us. The spectrogram shows at once that the sound went up in the middle.

## Video [[17:13]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=1033s)

### A video is a stack of images

A video is many still images, called **frames**, shown quickly one after another. **FPS** means frames per second. At 30 fps you see 30 images in a second, and your brain sees movement. At 60 fps it looks smoother.

### Looking at every frame is too expensive [[20:15]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=1215s)

```text
10 seconds x 30 fps = 300 images
```

Each image goes through the vision encoder and costs tokens. But neighbouring frames are almost the same, so reading all of them is a waste.

**Frame sampling** means looking at only some frames, for example every 10th one. Then 300 images become 30. To see that a hand goes up, a few pictures are enough.

> **Extra (not in the video):** He says the next frame is a millisecond later. At 30 fps it is 1,000 / 30 = about 33 milliseconds. That is still so short that little changes.

### Putting the frames in order [[22:16]](https://www.youtube.com/watch?v=v9HOIdSYLD0&t=1336s)

Each chosen frame gives one small fact: hand down, hand in the middle, hand up. Only **together and in order** do they tell the story "the hand is going up". Connecting information over time is called **temporal** understanding. (He says "temporal learning". *Temporal* means "related to time".)

If you mixed up the order, the same frames could mean that the hand goes down.

### Try it: sample a video

> **Extra (not in the video):** The code makes a 10-second test video of a white "hand" that moves up, keeps every 10th frame, and finds the hand in a few of them. Run with `uv run --with numpy --with opencv-python-headless frames.py`.

```python
import cv2                                           # pip package: opencv-python-headless
import numpy as np

FPS, SECONDS = 30, 10

# Make a 10-second test video: a white "hand" that moves up
video = cv2.VideoWriter("hand.mp4", cv2.VideoWriter_fourcc(*"mp4v"), FPS, (160, 120))
for i in range(FPS * SECONDS):
    frame = np.zeros((120, 160, 3), dtype=np.uint8)
    y = int(100 - 90 * i / (FPS * SECONDS))          # a smaller y is higher on the screen
    cv2.rectangle(frame, (70, y), (90, y + 10), (255, 255, 255), -1)
    video.write(frame)
video.release()

def sample(path, every):
    """Keep one frame out of `every` frames."""
    reader, kept, i = cv2.VideoCapture(path), [], 0
    while True:
        ok, frame = reader.read()
        if not ok:
            return i, kept
        if i % every == 0:
            kept.append((i, frame))
        i += 1

total, kept = sample("hand.mp4", every=10)
print("frames in the video:", total, " frames kept:", len(kept))
for i, frame in kept[::7]:                           # print a few of them
    rows = np.where(frame.max(axis=(1, 2)) > 128)[0]
    print(f"frame {i:>3}: hand is {120 - rows.mean():.0f} pixels above the floor")
for every in (1, 10, 30):
    n = len(range(0, total, every))
    print(f"every {every:>2} frames: {n:>3} images x 258 tokens = {n * 258:,} tokens")
```

Real output:

```text
frames in the video: 300  frames kept: 30
frame   0: hand is 15 pixels above the floor
frame  70: hand is 36 pixels above the floor
frame 140: hand is 57 pixels above the floor
frame 210: hand is 78 pixels above the floor
frame 280: hand is 99 pixels above the floor
every  1 frames: 300 images x 258 tokens = 77,400 tokens
every 10 frames:  30 images x 258 tokens = 7,740 tokens
every 30 frames:  10 images x 258 tokens = 2,580 tokens
```

The last three lines use Gemini's 258 tokens per frame. Sampling every 10th frame costs 10 times less, and the movement is still clear.

> **Correction:** He says that you cannot give a one-hour video to ChatGPT or Claude, and that a three-hour film would crash. Limits depend on the product, and some models accept long videos. Gemini's documentation says that models with a 1-million-token window handle up to **1 hour** at high resolution or **3 hours** at low resolution. It reads **1 frame per second** by default. ([Gemini video docs](https://aistudio.google.com/docs/video-understanding)) The reason he gives is right: video is expensive. At about 300 tokens per second, one hour needs 3,600 × 300 = 1,080,000 tokens, about the whole window.

> **Extra (not in the video):** Sampling can miss things. At 1 frame per second, an event that lasts 0.2 seconds may fall between two frames. For fast action, such as sport, use more frames on a short clip.

## Full example

> **Extra (not in the video):** He promises a project for a later video. This is a small start with Groq: one function for images and one for speech. Setup: `uv add groq python-dotenv`, and `GROQ_API_KEY=...` in `.env`. Use your own two files.

```python
"""Ask about an image, or turn speech into text. Needs GROQ_API_KEY in .env"""
import base64
from dotenv import load_dotenv
from groq import Groq

load_dotenv()
client = Groq()

def ask_image(path, question):
    with open(path, "rb") as f:
        data = base64.b64encode(f.read()).decode()        # image bytes written as plain text
    r = client.chat.completions.create(
        model="qwen/qwen3.8-27b",                         # a model that accepts images
        messages=[{"role": "user", "content": [           # content is a LIST: text + image
            {"type": "text", "text": question},
            {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{data}"}},
        ]}],
    )
    return r.choices[0].message.content

def speech_to_text(path):
    with open(path, "rb") as f:
        r = client.audio.transcriptions.create(model="whisper-large-v3-turbo", file=f)
    return r.text

if __name__ == "__main__":
    print(ask_image("sales_chart.jpg", "Which year had the highest sales? Give the number."))
    print(speech_to_text("voice_note.mp3"))
```

I had no API key here, so I checked only the code and the format of the request, not a real answer. Sample output for the chart above and a short voice note:

```text
2025 had the highest sales, with 40%.
Hi, please send me the report by evening.
```

What to notice:

- `content` is now a **list** with a text part and an image part. Before, it was one string.
- **Base64** writes the bytes of a file as plain letters, so that they fit into a JSON request.
- For a short video, take two or three frames with `sample()`, save them as images and send them in order in the same list. This model accepts at most 3 images per request.
- Groq bills at least 10 seconds for each audio request, and free accounts can send files of up to 25 MB.

## Common mistakes

- **Using OCR for everything.** It loses charts, arrows and layout.
- **Using a vision model for a normal PDF.** Extract the text instead. It is cheaper and exact.
- **Sending a huge photo** when a small one is enough.
- **Trusting numbers read from a chart.** Check them.
- **Judging emotion from a transcript.** The tone is already gone.
- **Sending every frame of a video.**
- **Forgetting that files can attack.** An image or PDF may contain hidden instructions. See [Lesson 31](31-ai-security-red-vs-blue.md).

## Interview questions

He asks no interview questions in this video, so these are mine.

**1. What is multimodal AI?**
AI that works with more than one kind of input, such as text, images, audio and video. Each kind is turned into numbers by its own encoder, and then one model can use them together. Example: you upload a photo of a broken part and ask how to repair it.

**2. How does an LLM "see" an image?**
The image is a grid of pixels with RGB values. A vision encoder cuts it into patches and turns them into embeddings. A connecting layer makes these fit the LLM, which reads them together with your text.

**3. When do you use OCR, and when a vision model?**
Use OCR for pages that are mainly text, because it is cheap and simple. Use a vision model when layout or drawings carry the meaning, as in charts and diagrams. Many systems use both.

**4. Why is video so expensive for a model?**
It contains many images, and each one costs tokens. Ten seconds at 30 fps is 300 images, or 77,400 tokens at 258 tokens each. So systems sample frames, for example one per second.

**5. A customer support system turns calls into text and misses angry callers. Why?**
Text keeps the words but not the tone. Use a model that takes the audio itself, or add a separate emotion check on the sound. The text is still useful for search.

**6. What is a sampling rate?**
It is the number of measurements per second when sound is recorded. At 16 kHz there are 16,000 numbers each second. It can capture frequencies up to half that value, which is enough for speech.

**7. How would you build a chatbot for scanned college notes?**
Turn each page into text with OCR or a vision model, and ask the vision model for a short description of each diagram. Store the text and descriptions in a RAG system with the page number. Show the original page next to the answer, so that the student can check it.

## Quick revision

| Modality | Becomes numbers by | Main problem | Common tool |
|---|---|---|---|
| Text | Tokens, embeddings | None new | Any LLM |
| Image | Pixels (RGB), then vision encoder | Token cost | Vision model |
| Scanned document | OCR, or vision encoder | Charts and drawings | OCR + vision model |
| Audio | Samples, then spectrogram | Tone is lost in plain text | Whisper, or an audio model |
| Video | Chosen frames + sound | Very expensive | Frame sampling |

- RGB: three numbers from 0 to 255. All 0 is black. All 255 is white.
- 224 × 224 × 3 = 150,528 numbers.
- 16 kHz = 16,000 measurements per second.
- 10 seconds at 30 fps = 300 frames. Every 10th = 30 frames.
- Temporal = related to time. The order of the frames matters.

## Practice

1. How many numbers are in a 100 × 50 colour image? (Answer: 15,000.)
2. A 20-second video has 60 fps. How many frames does it have, and how many remain if you keep every 30th? (Answer: 1,200 and 40.)
3. Take a photo of a page with text and one of a hand-drawn chart. Try a free OCR website and a chatbot with image upload on both. Compare the results.
4. Say one sentence in two different tones, and turn both recordings into text with Whisper. What is missing?
5. Change `frames.py` so that the hand goes up and then down. How many frames do you need to notice it?

## Sources and further reading

- [CLIP: Learning Transferable Visual Models From Natural Language Supervision](https://arxiv.org/abs/2103.00020)
- [Vision Transformer: An Image is Worth 16x16 Words](https://arxiv.org/abs/2010.11929)
- [LLaVA-1.5: how a vision encoder connects to an LLM](https://arxiv.org/html/2310.03744)
- [OpenAI Whisper on GitHub](https://github.com/openai/whisper)
- [Gemini docs: images](https://aistudio.google.com/docs/image-understanding), [audio](https://aistudio.google.com/docs/audio), [video](https://aistudio.google.com/docs/video-understanding)
- [Claude docs: vision](https://platform.claude.com/docs/en/build-with-claude/vision)
- [Groq docs: vision](https://console.groq.com/docs/vision), [speech to text](https://console.groq.com/docs/speech-to-text)

← [Previous: AI security, red vs blue](31-ai-security-red-vs-blue.md)
