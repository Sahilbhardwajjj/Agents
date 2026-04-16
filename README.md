# Weather Agent

A simple Python CLI agent that uses the OpenAI API to plan actions and call local tools.

## What It Does

- Accepts a user query from the terminal
- Uses an OpenAI chat completion to decide the next step
- Supports `get_weather` to fetch current weather for a city using `wttr.in`
- Supports `run_command` to run a shell command on the local system
- Prints step-by-step planning and the final response in the terminal

## Project Files

- `weather-agent.py`: main application
- `requirements.txt`: Python dependencies
- `.env-example`: example environment variables
- `.gitignore`: git ignore rules for local files and Python artifacts

## Requirements

- Python 3.10+
- OpenAI API key
- Internet access for OpenAI API and `wttr.in`

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env-example .env
```

Add your API key to `.env`:

```env
OPENAI_API_KEY=your_openai_api_key_here
```

## Run

```bash
python3 weather-agent.py
```

Then enter a prompt in the terminal, for example:

```text
What is the weather in Mumbai?
```

## How It Works

1. The script loads environment variables from `.env`.
2. It sends the user query and system prompt to the OpenAI API.
3. The model returns a JSON step such as `plan`, `action`, or `output`.
4. If the model selects a tool, the script executes it.
5. The tool result is sent back into the conversation until a final answer is produced.

## Tools

### `get_weather(city)`

- Input: city name
- Source: `https://wttr.in`
- Returns a short current weather string

### `run_command(cmd)`

- Input: shell command
- Executes the command locally with `os.system`
- Intended for local command execution

## Notes

- The model is currently hardcoded in `weather-agent.py` as `gpt-4o`.
- The script expects the OpenAI client to read `OPENAI_API_KEY` from environment variables.
- `run_command` executes local shell commands, so use this project only in a trusted environment.
