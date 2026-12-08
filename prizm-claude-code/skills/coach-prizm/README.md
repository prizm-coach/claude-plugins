# Coach Prizm for Claude and ChatGPT

This skill tells your assistant what to ask Prizm for, how to quote your training benchmarks as
provided, and how to confirm any information with you before saving it.

For example, “What's my resting heart rate?” looks up your training benchmarks, where Prizm
provides that value. A readiness check answers a different question.

Connect Prizm to your assistant from your Prizm account before installing the skill. Choose the
card for the assistant you use. The skill uses this connection to read your data.

## Install on Claude

1. Open `claude.ai` and go to **Customize › Skills**.
2. Select **Add**, then **Upload a skill**.
3. Choose `coach-prizm.zip`.
4. Check that Coach Prizm is enabled in **Your skills**.
5. Start a new conversation and ask “How's my readiness today?”

Use the same steps on desktop and mobile.

## Install on ChatGPT

These steps were verified on Pro, Business, Enterprise and Edu on September 6, 2026. If you
can't see the **Skills** tab, use a Project as described below.

1. Open `chatgpt.com` and go to **Plugins › Skills**.
2. Select **+**, then **Upload from your computer**.
3. Choose `coach-prizm.zip`. ChatGPT scans it before enabling it.
4. Check that Coach Prizm appears in the list.
5. Start a new conversation and ask “How's my readiness today?”

## Use a ChatGPT Project if Skills are unavailable

1. Create a **Project** called Coach Prizm.
2. Paste the contents of `coach-prizm-instructions.md`, supplied alongside the ZIP, into the
   Project instructions.
3. Ask your questions in that Project.

The Project includes the coaching instructions and tool routing. With fewer detailed playbooks,
answers may be shorter.

## Try it

- “How's my readiness today?”
- “What are my running paces?”
- “What's my next workout?”
- “How did yesterday's workout go?”
- “Give me an update on my week.”
- “Help me prepare for my next race.”
- “How's my preparation going?”
- “This morning my fatigue is 6 and my mood is 8.”
- “Yesterday's workout felt hard, 8 out of 10.”
- “What can you do?”

On Claude, start your question with `/coach-prizm` to explicitly load the skill if the answer
reads like a table of numbers or overlooks your benchmarks.

Expect a coach's assessment and a next step, using your Prizm benchmarks as supplied. Before
saving feedback, a note or a plan change, the assistant reads back the proposed action and
waits for your approval.

## If Prizm seems unresponsive

- **An expected capability is missing.** The assistant may have an outdated tool list. On
  ChatGPT, go to **Plugins › Prizm › Plugin actions › Manage › Refresh**. On Claude, reconnect
  Prizm in **Settings › Connectors**. Then start a new conversation.
- **Several requests are refused immediately after a Prizm update.** Start a new conversation
  so the assistant starts with the latest information.
- **All Prizm requests are refused.** Renew your access from your Prizm account.

An illustrated walkthrough is in preparation for your [Prizm account](https://prizm-coach.com/account).
