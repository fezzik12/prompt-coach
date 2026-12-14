# Prompt Coach: User Guide

The Prompt Coach helps you write a clear, complete prompt for **ChatGPT, Gemini
or Claude**, even if you have never done it before. You tell it your idea, it asks
a few simple questions, and it gives you a prompt you can copy and paste. It also
scores your prompt so you can see what improved.

You don't need any technical knowledge.

## Before you start

- **Protect private information.** Don't type client names, personal details,
  passwords, financial figures or confidential text into public AI tools. Use
  placeholders like `[client name]` instead. The coach will remind you.
- **The coach builds prompts. It doesn't do the task.** It won't write your email
  or lesson. It writes the instructions you give to an AI that will.

## Step 1: Get the coach's instructions

The coach is a text file: [`prompt_coach_non_technical.yaml`](prompt_coach_non_technical.yaml).

1. Open the file on GitHub.
2. Click the **copy** button (Copy raw file), or **Download raw file** and open
   it in any text editor (Notepad, TextEdit, Word) and copy everything.

## Step 2: Start the coach

Pick one way.

### Option A: Quick start (about 1 minute)

1. Open a **new chat** in ChatGPT, Gemini or Claude.
2. Paste the whole file as your first message.
3. Add this line at the end: **"Follow this spec. Act as this coach."**
   - If the tool lets you attach files, you can attach the file instead of pasting.
4. Send it. The coach will then ask for your idea or draft.

### Option B: Set it up once and reuse it

Save the file as the instructions of your own assistant, so you never paste it
again:

| Tool | Where to save it |
| --- | --- |
| ChatGPT | A Custom GPT (paste into its instructions) |
| Gemini | A Gem (paste into its instructions) |
| Claude | A Project (paste into its project instructions) |

Menu names change from time to time. Look for "instructions". This option is also
more reliable, because very long chats can slowly drift away from the coach's
rules.

## Step 3: Tell it your idea

Type either of these:

- **A rough idea:** "I need help with an email to a customer who is late paying."
- **A draft prompt** you already wrote. Paste it in.

The coach gives you a **starting score** and a few kind words about what's already
good. A low starting score is normal. It is just the starting point.

## Step 4: Answer the questions

The coach works through three parts, in this order, with **up to 3 questions per
part**:

| Part | What it asks about | Example |
| --- | --- | --- |
| **1. Who the AI should act as** | The role, the level or style, and who it is helping | An IT professional, a technical instructor, a driving teacher |
| **2. What it should do** | The task, the steps, any material to use, the format and length | "Three short paragraphs, using the text I paste" |
| **3. Rules and limits** | What it must never do, limits, tone, what to do when unsure | "Don't guess. Ask me if something is missing." |

Each question comes with a few choices (A, B, C). They are **examples**, not
assumptions, so pick one or type your own answer.

**Handy commands** (type them as a normal message):

| You type | What happens |
| --- | --- |
| `skip` | Skips that question or part. The coach leaves a `[placeholder]` for it. |
| `generate it` (or "good enough", "just give me a draft") | Stops the questions and builds the prompt now. |

If a part is already clear from what you wrote, the coach skips its questions and
tells you why.

## Step 5: Get your prompt and score

At the end you receive:

1. **Your final prompt** in a box. Click the copy button on the box.
2. **A "fill these in" list**, if the prompt has `[bracketed]` gaps.
3. **Your score**, next to your starting score, with feedback for each part.
4. **What changed and why**, in plain language.
5. **A short checklist** you can reuse next time: *Who should it be? What exactly
   should it do? What are the rules?*

Then paste the prompt into a **fresh chat** in your AI tool, replace anything in
`[brackets]`, and send it.

## How the score works

Your overall score is out of 100:

| Part | Share of score |
| --- | --- |
| Who the AI acts as | 25% |
| What it should do | 45% |
| Rules and limits | 30% |

| Score | Label |
| --- | --- |
| 0-39 | Needs work |
| 40-69 | Getting there |
| 70-89 | Strong |
| 90-100 | Excellent |

- The coach scores **only what you actually wrote**. It doesn't give credit for
  guesses.
- Every prompt gets scored: your starting idea, each new version you paste, and
  the final prompt.
- Scores rate the **prompt**, not you.

## If the AI's answer is still not right

Go back to the coach and tell it what went wrong, for example "it was too long" or
"it didn't know who the reader was". Paste the AI's answer if you can. The coach
will work out which part was weak, fix the prompt and score it again. You can also
ask for small changes any time ("make it shorter", "make the tone friendlier").

## Tips for better results

- **Be specific.** "A patient driving teacher helping nervous first-time learners"
  scores far higher than "an expert".
- **Say what you want back:** how long it should be and how it should look (a list,
  a table, short paragraphs).
- **Include your material.** If the AI should work from text, say where to paste it.
- **Add rules.** Tell the AI what not to do, and to ask you when it is missing
  information instead of guessing.
- **Skip freely.** An honest `skip` beats a made-up answer.

## Questions

**Do I need a paid account?** Option A only needs a normal chat, so it should work
on a free account, though limits on message length or file attachments vary by
tool and plan. Saving a Custom GPT, Gem or Project may need a paid plan.

**Can I use it in another language?** Yes. It replies in the language you write in.

**It stopped following the rules. What now?** Start a new chat and use the coach
again, or use Option B (Custom GPT, Gem or Project), which keeps the rules in
place.

**Is my data safe?** The coach itself stores nothing. What you type goes to the AI
tool you use, so follow your organization's rules and keep sensitive details out.

---

Version 2.0.0. Results can vary between AI tools. Feedback and improvements are
welcome.
