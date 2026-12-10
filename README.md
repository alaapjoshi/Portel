# Portel

> A browser chatbot designed to reply in a friendly voice, keep a conversation transcript, and label the mood of each message.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) ![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

![Project cover](docs/images/cover.png)

## About

Alaap Joshi built Portel at **hackPHS 2022**, where it won **Best Domain Name** for secondmind.tech. Portel was designed for informal conversations with a chatbot that remembers earlier turns. It saves the transcript and asks the model to classify each incoming message separately. The chat page can run locally, but replies and mood labels depend on the retired `text-davinci-002` model.

[Devpost submission](https://devpost.com/software/portel-g5l0pi) | [Demo video](https://www.youtube.com/watch?v=nXT3Mnyrejg)

## Features

- Accepts messages in a browser chat window and sends them to Flask when you press Enter.
- Prompts the model to respond as a friendly, sympathetic conversation partner.
- Sends the full transcript with each reply request so earlier turns are available as context.
- Asks the model to choose from seven mood labels and appends its output to `emotions.txt`.
- Saves successful reply prompts and completions to timestamped files in `gpt3_logs/`.

## Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/gallery-1.png" alt="Portel chat page with a greeting and a message field" /><br /><sub>The local chat page</sub></td>
    <td width="50%"><img src="docs/images/gallery-2.png" alt="Diagram of a message passing from the browser through Flask to separate mood and reply calls" /><br /><sub>How Flask handles one message</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/gallery-3.png" alt="Python code that reads and updates the conversation transcript" /><br /><sub>Conversation history in a text file</sub></td>
    <td width="50%"><img src="docs/images/gallery-4.png" alt="Python code that prompts the model to classify a message's mood" /><br /><sub>The mood classification prompt</sub></td>
  </tr>
</table>

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, jQuery, Bootstrap |
| Backend | Python, Flask |
| Model | OpenAI Completions API (`text-davinci-002`) |
| Storage | Plain text files for the transcript, mood labels, and reply logs |

## Getting Started

### Prerequisites

- Python 3 with `venv` and `pip`
- A browser that can load the page's jQuery and Bootstrap assets from their CDNs

### Installation

~~~bash
git clone https://github.com/alaapjoshi/Portel.git
cd Portel
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
~~~

### Usage

~~~bash
python app.py
~~~

Open `http://127.0.0.1:5000` to see Portel's greeting and message field. This setup previews the chat page. Generating replies and mood labels requires migrating the legacy `openai.Completion` calls to a supported API and model. The server resets `prompt.txt` when it starts.

## Project Structure

~~~text
Portel/
  app.py             # Flask routes and model calls
  templates/         # chat page and styles
  pages/             # original static About and Info pages
  images/            # logos and favicon
  prompt.txt         # shared conversation transcript
  emotions.txt       # mood classification output
  requirements.txt   # Flask and OpenAI Python dependencies
  info.txt           # hackathon notes
  docs/images/       # cover, screenshots, and diagrams
~~~

## How It Works

~~~mermaid
flowchart LR
  Page[Browser chat] -->|GET /get| Flask[Flask]
  Flask -->|Classify message| Mood[OpenAI mood completion]
  Flask -->|Save mood label| Labels[(emotions.txt)]
  Flask -->|Append message and reply| Transcript[(prompt.txt)]
  Flask -->|Send full transcript| Reply[OpenAI reply completion]
  Flask -->|Log prompt and reply| Logs[(gpt3_logs/)]
  Flask -->|Return reply| Page
~~~

Flask sends each message to the mood classifier first and appends the returned label to `emotions.txt`. It then adds the message to `prompt.txt` and sends the full transcript to the model for a reply. The reply is logged, added to the transcript, and returned to the browser. All visitors share the same transcript. The `gpt3_logs/` directory must exist for reply logging to succeed.

## Future Improvements

- Migrate the two model calls to a supported API and pin the Python dependencies.
- Read the OpenAI credential from an environment variable.
- Keep a separate transcript for each session and limit how much history is sent to the model.
- Show the saved mood labels in the chat interface.

## Author

**Alaap Joshi** - Computer Science + Data Science, Rutgers University-New Brunswick
[GitHub](https://github.com/alaapjoshi) | [LinkedIn](https://linkedin.com/in/alaapjoshi)

## License

MIT. See [LICENSE](LICENSE).
