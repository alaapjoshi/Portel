# Portel

> Your second mind: a friendly chatbot that keeps a conversation transcript and tags the mood of each user message.

![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-web_app-000000?style=flat&logo=flask&logoColor=white) ![OpenAI](https://img.shields.io/badge/OpenAI-GPT--3-412991?style=flat&logo=openai&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

![Project cover](docs/images/cover.png)

## About

Built by a team of four at **HackPHS 2022** (November 5, 2022), where it won the **Best Domain Name** special prize from Domain.com. Portel is a chatbot meant to feel like a kind, supportive friend. It keeps the full conversation in a running transcript so every reply has context, and it asks the model to label the mood of each user message (happy, sad, angry, calm, worried, scared, or neutral) and saves those labels for later.

[Devpost submission](https://devpost.com/software/portel-g5l0pi) | [Demo video](https://www.youtube.com/watch?v=nXT3Mnyrejg)

## Features

- Chats in a browser window through a small Flask server and a jQuery front end.
- Was designed to reply as a friendly, sympathetic persona using OpenAI's GPT-3 (`text-davinci-002`), which is now retired.
- Remembers the conversation by appending every turn to `prompt.txt` and sending the whole transcript with each request.
- Labels the mood of every user message and appends it to `emotions.txt`.
- Logs conversation prompts and replies from `bot()` to timestamped files in `gpt3_logs/`; mood classification calls are not logged there.

## Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/gallery-1.png" alt="Portel chat page with a greeting from the bot and a message box" /><br /><sub>The chat page, running locally</sub></td>
    <td width="50%"><img src="docs/images/gallery-2.png" alt="Diagram of a message going from the browser to Flask, then to two OpenAI calls and local files" /><br /><sub>How one message flows through the app</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-3.png" alt="Code from app.py that builds the running conversation transcript" /><br /><sub>Conversation memory as a running transcript</sub></td>
    <td width="50%"><img src="docs/images/gallery-4.png" alt="Code from app.py that classifies the mood of a message" /><br /><sub>Mood labeling for each user message</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-5.png" alt="Portel chat page on a pink gradient, screenshot from the Devpost submission" /><br /><sub>The chat page as submitted at HackPHS 2022</sub></td>
    <td width="50%"><img src="docs/images/gallery-6.png" alt="Portel chat page with a dark chat card, screenshot from the Devpost submission" /><br /><sub>Dark theme shown in the Devpost submission (not in this repo's code)</sub></td>
  </tr>
</table>

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, jQuery |
| Backend | Python, Flask |
| AI | OpenAI Completions API (`text-davinci-002`) |
| Storage | Plain text files (`prompt.txt`, `emotions.txt`, `gpt3_logs/`) |

## Getting Started

### Prerequisites

- Python 3.8+
- An OpenAI API key

### Installation

~~~bash
git clone https://github.com/alaapjoshi/Portel.git
cd Portel
python3 -m venv .venv
source .venv/bin/activate
pip install flask "openai==0.28"
mkdir gpt3_logs
~~~

The code uses the pre-1.0 OpenAI Python library (`openai.Completion`), so install `openai==0.28`. `requirements.txt` lists `openai` without a version, so pip installs a current version that no longer provides `openai.Completion` and fails on the first message. The `gpt3_logs/` folder must exist before chatting, because `bot()` writes successful conversation prompts and replies there.

Add your key: open `openaiapikey.txt`, replace the placeholder line with your key (no quotation marks), and do not commit that change.

**The chat cannot generate replies today:** `app.py` calls the retired `text-davinci-002` model through the legacy `openai.Completion` API. Pinning the old library does not restore the model; the code must be updated to a supported API and current model before chatting works.

### Usage

~~~bash
python app.py
~~~

Open http://127.0.0.1:5000 to view the chat page. Submitting a message currently fails at the mood classification call, so no reply is generated. Once the API and model are updated, the intended flow saves the conversation transcript to `prompt.txt` and one mood label per user message to `emotions.txt`. Restarting the server resets `prompt.txt` to the starting persona.

## Project Structure

~~~text
Portel/
  app.py             # Flask server: chat route, OpenAI calls, file memory
  templates/         # index.html, the chat page
  pages/             # static About and Info pages listing the team
  images/            # logo and favicon
  prompt.txt         # running conversation transcript (reset on start)
  emotions.txt       # mood label for each user message
  openaiapikey.txt   # placeholder for your OpenAI key
  info.txt           # hackathon notes
  docs/images/       # README cover and gallery images
~~~

## How It Works

~~~mermaid
flowchart LR
  User((User)) --> Page[Chat page<br/>jQuery]
  Page -->|GET /get?msg=| Flask[Flask app.py]
  Flask -->|classify mood| Mood[OpenAI<br/>text-davinci-002]
  Mood -->|label| Emotions[(emotions.txt)]
  Flask -->|append turn| Transcript[(prompt.txt)]
  Transcript -->|full transcript| Reply[OpenAI<br/>text-davinci-002]
  Reply -->|reply| Flask
  Reply --> Logs[(gpt3_logs/)]
  Flask -->|reply text| Page
~~~

When the server starts, it writes a short persona prompt to `prompt.txt` ("You are a friend. You are helpful, friendly, kind, sympathetic, and human."). The intended message flow requires updating the API and model. Each user message from the page goes to `/get`. The server first sends the message to the model with a classification prompt and appends the mood label to `emotions.txt`. It then appends the message to the transcript, sends the entire transcript to the model as a completion prompt, appends the reply, and returns it to the page.

## Known Limitations

- `app.py` uses the legacy `openai.Completion` API and the retired `text-davinci-002` model. The chat cannot generate replies today, even with a valid key and the old library installed; both the API calls and model need updating.
- The transcript lives in one shared file, so all users share one conversation and it grows until the server restarts.
- The Devpost submission shows a dark theme for the chat page. That version of the page is not in this repo.
- The About and Info links in `templates/index.html` point to static pages on the team's original Replit deployment, rather than pages served by the local Flask app.

## Future Improvements

- Move to the Chat Completions API with a current model and pin dependency versions in `requirements.txt`.
- Read the API key from an `OPENAI_API_KEY` environment variable instead of `openaiapikey.txt`.
- Keep a separate conversation per user session and trim old turns to fit the model's context.
- Show the saved mood labels as a simple mood history.

## Author

**Alaap Joshi** - Computer Science + Cognitive Science, Rutgers University-New Brunswick
[GitHub](https://github.com/alaapjoshi) | [LinkedIn](https://linkedin.com/in/alaapjoshi)

**Contributors:** Aditya Kalavala, Harish Anand, and Siddharth Kumar. Alaap is listed on Devpost as Fullstack / ML Dev. TODO(Alaap): add teammates' GitHub links and note which parts you built.

## License

MIT. See [LICENSE](LICENSE).
