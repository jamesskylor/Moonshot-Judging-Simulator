# TKS Judging Moonshot Simulator

A high-pressure judging simulator for TKS Moonshot presentations. Built with Claude AI to simulate real judge Q&A after a Moonshot demo.

## Features

- AI judge powered by Claude (Anthropic) — adapts questions to your answers
- 45-second countdown timer per question with visual warnings
- "Time's Up" meme overlay when the clock hits zero
- Ctrl+N to skip to a new question, Enter to submit your answer
- TKS Moonshot-specific question bank: problem validation, solution depth, technical choices, business model, prototype status, economic viability, and more

## Setup

### 1. Install dependencies

```bash
pip3 install flask anthropic python-dotenv
```

### 2. Add your API key

Create a `.env` file in the project root:

```
ANTHROPIC_API_KEY=sk-ant-...your-key-here...
```

Get a key at [console.anthropic.com](https://console.anthropic.com).

### 3. Run

```bash
flask run --port 5000
```

Open [http://localhost:5000](http://localhost:5000).

## Logo

Drop your `tks-logo.png` into the `static/` folder — it loads automatically.

## Judge Photo (optional)

To add a real photo to the Time's Up meme:
1. Drop e.g. `navid.jpg` into `static/`
2. In `static/index.html`, find the `TO ADD A PHOTO` comment and swap in the `<img>` tag

---

Built by [Skylor](https://www.skylorlane.com/) with Claude Code for TKS Moonshot 2026.
