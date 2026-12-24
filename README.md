# ai-research-model# 🛡️ ScamShield

A beginner-friendly AI agent that investigates suspicious messages, links, job offers,
investments, shops and phone calls.

## How it works

1. You paste the suspicious content into the Streamlit page.
2. One CrewAI agent searches DuckDuckGo (through the `ddgs` library).
3. The Groq model `openai/gpt-oss-120b` analyses the evidence.
4. You get a risk verdict, red flags, next steps and source links, ready to download.

## Deploy on Streamlit Community Cloud

1. Upload these files to a GitHub repository.
2. On share.streamlit.io, create an app with `app.py` as the main file.
3. In Advanced settings, choose Python 3.12.
4. Add this to Secrets:

```toml
GROQ_API_KEY = "your_key_here"
```

Never commit your API key to GitHub.

## Limits

ScamShield gives guidance, not proof. A lack of complaints does not mean something is
safe. Contact your bank immediately if you have sent money or shared banking details.
