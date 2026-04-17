---
description: "Add optional AI-powered features using Google Gemini — enrichment, summarization, or chat (requires API key)"
agent: "agent"
---

Add AI enrichment features to the project. Follow the guide in [ai-enrichment.md](../specs/ai-enrichment.md).

**This is optional.** Only proceed if the data has free-text columns that would benefit from AI analysis (sentiment, summarization, classification, tagging).

Steps:
1. Ask the user which text columns they want to enrich and what kind of analysis (sentiment, summary, tags, etc.).
2. Ensure the API key is configured: copy `.env.template` to `.env`, add the Gemini API key.
3. Run `uv add google-genai python-dotenv` to add AI dependencies.
4. Create an enrichment script that:
   - Reads the data file
   - Sends text to Gemini for analysis (JSON mode for structured output)
   - Saves enriched results with new columns
   - Uses checkpointing so it can resume if interrupted
5. Run the enrichment and verify the output.
6. Update the dashboard (`app.py`) to visualize the new AI-generated fields.

**Data privacy:** Warn the user about what data will be sent to Google's API before processing.
