# Mood Playlist Generator

A Flask app that turns mood or artist input into song suggestions and plays available iTunes previews.

## Features

- Expand input into search queries.
- Find tracks through iTunes.
- Play available preview clips.

## Technology

Python, Flask, Requests, and HTML templates.

## Setup and usage

From the repository root, install the dependencies and start Flask. Open `http://127.0.0.1:5000`.

```sh
python -m pip install -r requirements.txt
python -m flask --app app.py run
```

Set `OPENROUTER_API_KEY` for query expansion. Enter a mood or artist and select a result with an available preview.

## Development notes

Claude assisted with styling and debugging.

## Preview

[Open the demo](https://plalistgen.vercel.app)
