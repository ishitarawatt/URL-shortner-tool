# 🔗 URL Shortener Tool

> A command-line take on TinyURL, written in Python.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Features

- ✂️ Shorten any URL to a short code
- 🚫 Duplicate prevention: the same URL always returns the same short code
- 🔁 Look up the original URL from a short code
- 💾 JSON file storage

## How it works

```
long URL ─▶ generate short code (UUID) ─▶ save mapping to JSON ─▶ look up later
```

## Run

```bash
git clone https://github.com/ishitarawatt/URL-shortner-tool.git
cd URL-shortner-tool
python url_shortener.py
```

## Tech stack

Python · `uuid` · file handling · JSON

## Ideas for next steps

- Custom aliases
- Click counts
- A small web interface
