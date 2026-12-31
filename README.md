<div align="center">

# 💬 Winny the Chatbot

**A small desktop chatbot built with Python, PyQt5 and NLTK.**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![PyQt5](https://img.shields.io/badge/GUI-PyQt5-41CD52?logo=qt&logoColor=white)
![NLTK](https://img.shields.io/badge/Chat-NLTK-F7931E)

<img src="assets/welcome.png" alt="The chatbot window with its welcome message" width="460">

[Outputs](#-outputs) · [Get started](#-get-started) · [How it works](#-how-it-works) · [Demo video](AI%20DEMO%20PROJECT.mp4)

</div>

---

## 📖 About

Winny is a beginner-friendly chatbot with its own desktop window. Type a message, press **Submit**, and the reply appears at the top.

It is **rule-based**: it compares your message with a list of patterns and answers with a matching reply. That makes it a simple way to see how early chatbots worked, and easy to extend with your own replies.

## ✨ Features

- 🖥️ Simple desktop window made with PyQt5
- 🙋 Greets you by name
- 🎲 Varies its replies to greetings
- 🧩 All replies sit in one easy-to-edit list
- 🔌 Runs offline once installed

## 📸 Outputs

| You type | Winny replies |
|---|---|
| `hello` | Hello! *or* Hi there! |
| `my name is Mujtaba` | Hello mujtaba, how can I help you today? |
| `what is your name?` | My name is Chatbot, nice to meet you! |
| `how are you?` | I'm doing good, thank you for asking! |
| `goodbye` | Goodbye! Come back soon! |

**Typing a message**

<img src="assets/name-typed.png" alt="Typing 'my name is Mujtaba' into the chatbot" width="460">

**Getting a personal reply**

<img src="assets/name.png" alt="The chatbot replies 'Hello mujtaba, how can I help you today?'" width="460">

<details>
<summary><b>More screenshots</b></summary>

<br>

**"how are you?"**

<img src="assets/how-are-you.png" alt="The chatbot replies 'I'm doing good, thank you for asking!'" width="460">

**"goodbye"**

<img src="assets/goodbye.png" alt="The chatbot replies 'Goodbye! Come back soon!'" width="460">

</details>

## 🚀 Get started

You need [Python 3](https://www.python.org/downloads/).

**1.** On this page, click **Code → Download ZIP**, unzip it and open a terminal in the folder.

**2.** Install the two libraries:

```bash
pip install PyQt5 nltk
```

**3.** Start the chatbot:

```bash
python "New ChatBot.py"
```

> [!NOTE]
> `Requirements.txt` lists the imports the project uses. It is not a pip requirements file, so use the command in step 2.

## 🧠 How it works

```mermaid
flowchart LR
    A[You type a message] --> B[Press Submit]
    B --> C{Matches a pattern?}
    C -- Yes --> D[Show a matching reply]
    C -- No --> E[Reply area goes blank]
```

Each rule is a pattern plus one or more replies. `%1` is filled in with whatever `(.*)` matched:

```python
[
    r"my name is (.*)",
    ["Hello %1, how can I help you today?"]
],
```

To teach Winny something new, add another rule like this to the `pairs` list in `New ChatBot.py`.

## 📁 What's inside

| File | What it is |
|---|---|
| `New ChatBot.py` | The chatbot itself |
| `Requirements.txt` | The imports it uses |
| `App User Manuel.pdf` | Short user manual |
| `AI DEMO PROJECT.mp4` | Demo video |
| `Readme.docx` | The original project write-up |
| `assets/` | Screenshots for this page |

## 🗺️ Limits and ideas

Winny currently knows five kinds of message, and anything else gets a blank reply. The longer-term goals for the project are:

- [ ] A friendly fallback reply for unknown messages
- [ ] Answers to frequently asked questions, to support customer service
- [ ] More natural language understanding
- [ ] Versions for websites and messaging apps

## 👤 Author

**M. Mujtaba Ali** · [Read the project article on LinkedIn](https://www.linkedin.com/pulse/meet-mmujtaba-alis-chatbot-your-go-smart-solutions-mujtaba-ali/?published=t)
