# Virtual Assistant using ChatGPT with Speech-to-Text and Text-to-Speech

A voice assistant: ask ChatGPT a question out loud and hear the answer spoken back.

This project was inspired by [this Google Colab notebook.](https://colab.research.google.com/github/bhattbhavesh91/voice-assistant-whisper-chatgpt/blob/main/OpenAI-Whisper-ChatGPT-Notebook.ipynb)

## Installation

Use `pip install -r requirements.txt` to install the libraries needed. You may need to install chromium browser and xvfb (virtual framebuffer) to run it on a linux server.

See [here](https://github.com/terry3041/pyChatGPT#obtaining-session_token) for instructions on obtaining your ChatGPT session token. You can set the token as the environment variable `$CHATGPT_SESSION_TOKEN` or paste it in manually when prompted.

Set `share=True` within the `launch()` function within main.py to host the gradio app publically.
 

## How it works

A [Gradio](https://www.gradio.app/) web app: you record a question, [Whisper](https://github.com/openai/whisper)
(`base` model) transcribes it, the text is sent to ChatGPT through the unofficial
[pyChatGPT](https://github.com/terry3041/pyChatGPT) library, and the answer is spoken back with
Google Text-to-Speech (`gTTS`).

## Running

```sh
python3 main.py
```

Then open the local URL Gradio prints.

## Status

Archived. pyChatGPT drives the ChatGPT website with a session token, and the website has changed
since 2023, so this is unlikely to work without switching to the official OpenAI API.
