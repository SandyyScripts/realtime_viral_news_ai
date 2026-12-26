# Real-time News Pipeline

A Python worker that reads RSS feeds, keeps the fresh stories, turns each one into a short post with an LLM, makes an image for it and emails the result.

## How it works

1. **Collect:** read RSS feeds for tech, fitness, stock market and astrology, and drop anything outside the time window. If a feed has no timestamp, the article page is checked for one.
2. **Write:** send each story to OpenAI (`gpt-4o-mini`) for a headline, a short take and hashtags. Weak stories are filtered out.
3. **Design:** generate a background with Gemini or FLUX, then render the post with an HTML template and Playwright. A gradient or fallback image is used if generation fails.
4. **Send:** email the finished posts as an HTML digest.

One run processes one batch and exits, so it can be scheduled with cron or a hosted job.

## Stack

Python, OpenAI, Gemini, FLUX, feedparser, BeautifulSoup, Jinja2, Playwright, Pillow, Docker

## Run it

```bash
git clone https://github.com/SandyyScripts/realtime_viral_news_ai.git
cd realtime_viral_news_ai
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
playwright install chromium
cp .env.example .env   # add your keys
python -m app.main
```

Or with Docker:

```bash
docker build -t news-pipeline .
docker run --env-file .env news-pipeline
```

## Configuration

| Variable | Required | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | Yes | Writes the posts |
| `GOOGLE_API_KEY` or `NEBIUS_API_KEY` | One of them | Creates background images |
| `EMAIL_USERNAME`, `EMAIL_PASSWORD` | Yes | Sender account. Use an app password for Gmail |
| `EMAIL_TO` | Yes | Comma-separated recipients |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_FROM`, `EMAIL_SUBJECT` | No | Email settings, with Gmail defaults |

## Test

```bash
python -m unittest discover tests
```
