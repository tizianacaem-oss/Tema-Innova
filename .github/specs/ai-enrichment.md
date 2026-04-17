# AI Enrichment (Optional)

How to add AI-powered features using Google Gemini. **This is entirely optional** — many dashboards don't need AI.

## When to Use

- Sentiment analysis on text columns (reviews, comments, feedback)
- Summarizing long text into short descriptions
- Classifying or tagging text into categories
- Extracting entities (names, topics, themes)

If your data is purely numeric/categorical and doesn't have free-text columns, you likely don't need this.

## Setup

### 1. Get an API Key

Go to https://aistudio.google.com/apikey and create a free API key.

### 2. Configure the Key

Copy `.env.template` to `.env` and add your key:
```bash
# Windows
copy .env.template .env

# macOS/Linux
cp .env.template .env
```

Edit `.env`:
```
GEMINI_API_KEY=your_key_here
```

### 3. Add Dependencies

```bash
uv add google-genai python-dotenv
```

### 4. Basic Usage

```python
import os
from dotenv import load_dotenv
from google import genai

load_dotenv()
client = genai.Client(api_key=os.getenv("GEMINI_API_KEY"))

response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents="Summarize this review: ..."
)
print(response.text)
```

## Structured Output (JSON Mode)

For enrichment, ask the model to return structured JSON:

```python
response = client.models.generate_content(
    model="gemini-2.5-flash",
    contents=prompt,
    config={"response_mime_type": "application/json"}
)
result = json.loads(response.text)
```

## Batch Processing Pattern

For enriching many rows, let Copilot generate a batch script that follows these principles:
- Use async for parallel API calls (much faster)
- Checkpoint every N rows so crashes don't lose progress
- Skip rows that already have enrichment data (idempotent)

## Data Privacy Warning

**Before using AI enrichment, consider:**

- The text you send to Gemini API leaves your machine and goes to Google's servers
- Do NOT send personally identifiable information (PII) unless absolutely necessary
- Review Google's data usage terms at https://ai.google.dev/terms
- Never commit your `.env` file or API keys to git
- The `.gitignore` should include `.env`

## Cost

- Gemini has a free tier with rate limits
- For large datasets (thousands of rows), monitor your API usage at https://aistudio.google.com
- Consider enriching a sample first to verify quality before processing everything
