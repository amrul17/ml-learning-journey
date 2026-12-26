# Automation Audio Generator Using n8n and Gemini

## Business Problem

Producing short "how it works" videos requires repeatedly choosing a topic, writing a script, recording narration, and moving the files around.

---

## Objective

- Generate a narration script and its audio with one click.
- Deliver the result to Telegram.
- Understand how to chain LLM and TTS APIs in an n8n workflow.

---

## Input and Output

- **Input:** no topic needed; a field is picked at random from 8 categories
- **Batch size:** 3 items per run (configurable)
- **Script:** one English paragraph, 70-100 words requested
- **Output:** a `.wav` file with the topic and script as caption

---

## Workflow Design

![Workflow](images/workflow.png)

| Node | Configuration |
| :--- | :--- |
| One click | Manual trigger |
| CONFIG | API key, bot token, chat ID, batch size, voice |
| Setting audio | Checks that the run came from the button |
| Queue | One item per narration |
| Looping | One item at a time |
| System Prompt | Random field, excludes previously used topics |
| Script Writing | `gemini-3.8-flash`, JSON output, temperature 1 |
| Take the script | Parses and validates the JSON |
| Text to speech processing | `gemini-3.8-flash-tts`, voice Charon |
| Change format to WAV | Builds the `.wav` file |
| Send to telegram | `sendDocument` |
| Wait 30s to avoid spamming | Delay between items |

### Reliability

- Script, TTS, and Telegram requests: up to 3 tries, 5 s apart
- Script and TTS timeout: 120 s

---

## How to Run

1. Import `workflow.json` into n8n.
2. Fill in the values in **CONFIG**.
3. Send any message to your Telegram bot once.
4. Click **Execute workflow**.

---

## Result

The Workflow automation running perfectly here the result:
![results](images/results.png)

---

## Limitations

- Factual accuracy is only requested in the prompt; scripts are not verified.
- Word count is not enforced.
- Topic history is not saved during manual runs, so topics may repeat.
- Depends on Gemini API availability and quota.

---

## Future Improvements

- Add a script review step before TTS.
- Turn the audio into animated videos.
- Store credentials in n8n Credentials instead of the CONFIG node.

---

## Tech Stack

- n8n
- JavaScript
- Gemini API and Gemini TTS
- Telegram Bot API

---

## What I Learned

- How to use n8n, docker, and telegram bot.
- How to build workflow in n8n.

