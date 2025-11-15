# Quick Reference Guide

## Essential Commands

### Environment Management

```powershell
# Activate virtual environment
.\venv\Scripts\activate

# Deactivate
deactivate

# Install/update dependencies
pip install -r requirements.txt

# Add new package
pip install package_name
pip freeze > requirements.txt
```

### Running the System

```powershell
# Start dashboard
streamlit run src/dashboard/app.py

# Run with custom port
streamlit run src/dashboard/app.py --server.port 8502

# Run monitoring service (once implemented)
python -m src.services.news_monitor_service
```

### Configuration

```powershell
# Edit main config
code config/config.yaml

# Edit logging config
code config/logging_config.yaml

# Edit news sources
code config/sources.yaml

# Edit LLM providers
code config/llm_providers.yaml

# Edit environment variables
code .env
```

### Logging

```powershell
# View recent logs
cat logs/info.log -Tail 50

# View errors only
cat logs/error.log

# Search logs
cat logs/info.log | Select-String "AlphaVantage"

# Clear logs
rm logs/*.log

# Set debug mode
$env:LOG_LEVEL = "DEBUG"
```

### Data Management

```powershell
# Check cache size
python -c "from src.services.cache_manager import CacheManager; cm = CacheManager({'directory': 'data/cache'}); print(f'{cm.get_cache_size_mb():.2f} MB')"

# Clear cache
rm -r data/cache/articles/*
rm -r data/cache/processed/*

# Clear state
rm -r data/state/*

# View cache contents
ls data/cache/articles/
ls data/cache/processed/
```

### Testing

```powershell
# Test Telegram bot
python -c "from dotenv import load_dotenv; import os, requests; load_dotenv(); requests.post(f'https://api.telegram.org/bot{os.getenv(\"TELEGRAM_BOT_TOKEN\")}/sendMessage', json={'chat_id': os.getenv('TELEGRAM_CHAT_ID'), 'text': 'Test'})"

# Test API keys
python test_apis.py

# Test configuration loading
python test_config.py

# Run manual tests
python tests/manual/test_news_sources.py
python tests/manual/test_llm_providers.py
```

---

## File Locations

### Source Code
- Base abstractions: `src/core/`
- News sources: `src/news_sources/`
- LLM providers: `src/llm_providers/`
- Notifications: `src/notifications/`
- Dashboard: `src/dashboard/`
- Services: `src/services/`
- Utilities: `src/utils/`

### Configuration
- Main config: `config/config.yaml`
- Logging: `config/logging_config.yaml`
- News sources: `config/sources.yaml`
- LLM providers: `config/llm_providers.yaml`
- Notifications: `config/notifications.yaml`
- Environment variables: `.env`

### Data
- Article cache: `data/cache/articles/`
- Processed cache: `data/cache/processed/`
- Application state: `data/state/`
- Logs: `logs/`

### Documentation
- Build docs: `build_docs/`
- Main README: `README.md`
- API docs: (future)

---

## Configuration Quick Reference

### Main Config (`config/config.yaml`)

```yaml
monitoring:
  fetch_interval_minutes: 30      # How often to fetch news
  max_articles_per_fetch: 50      # Max articles per fetch
  topics: ["politics", "economics", "finance"]

news_sources:
  active_sources: ["alphavantage"]

cache:
  max_age_days: 7                 # Cache expiration
  max_size_mb: 100                # Max cache size

dashboard:
  port: 8501
  auth_required: true
```

### Logging Config (`config/logging_config.yaml`)

```yaml
root:
  level: INFO  # DEBUG, INFO, WARNING, ERROR, CRITICAL

# Change per-module levels
loggers:
  src.news_sources:
    level: DEBUG
  src.llm_providers:
    level: INFO
```

### News Sources (`config/sources.yaml`)

```yaml
alphavantage:
  enabled: true
  api_key_env: "ALPHAVANTAGE_API_KEY"
  rate_limit_per_minute: 5
  timeout_seconds: 30
  retry_attempts: 3
```

### Notifications (`config/notifications.yaml`)

```yaml
telegram:
  enabled: true
  bot_token_env: "TELEGRAM_BOT_TOKEN"
  chat_id_env: "TELEGRAM_CHAT_ID"

rate_limiting:
  max_notifications_per_hour: 20
  max_notifications_per_day: 100

error_notifications:
  critical:
    notify_immediately: true
  high:
    notify_after_count: 3
    suppress_duration_hours: 2
```

---

## API Quick Reference

### NewsSource Base Class

```python
from src.core.news_source import NewsSource, Article

class MySource(NewsSource):
    def fetch_news(self, topics, from_date, to_date, limit):
        # Fetch and return Article objects
        pass
    
    def validate_config(self):
        # Validate configuration
        return True
    
    def _parse_response(self, raw_response):
        # Parse provider response to Article objects
        pass
```

### LLMProvider Base Class

```python
from src.core.llm_provider import LLMProvider, Sentiment

class MyProvider(LLMProvider):
    def summarize(self, text, max_length, style):
        # Return summary string
        pass
    
    def classify(self, text, categories):
        # Return dict: {category: confidence}
        pass
    
    def analyze_sentiment(self, text):
        # Return dict with sentiment, score, confidence
        pass
    
    def validate_config(self):
        return True
```

### Telegram Bot

```python
from src.notifications.telegram_bot import TelegramBot

bot = TelegramBot(config)
bot.send_message("Hello!", priority='normal')
bot.send_error_notification("Error", "Context")
```

### Notification Manager

```python
from src.notifications.notification_manager import NotificationManager

nm = NotificationManager(config)
nm.send_notification("Message", priority='high')
nm.send_error_notification(exception, "Context", priority='critical')
```

### Cache Manager

```python
from src.services.cache_manager import CacheManager

cache = CacheManager(config)

# Check if cached
if cache.is_article_cached(article_id):
    data = cache.get_cached_article(article_id)

# Save to cache
cache.cache_article(article_id, article_data)
cache.save_processed_result(article_id, result_data)

# Cleanup
cache.cleanup_old_cache()
```

---

## Environment Variables

```bash
# Telegram
TELEGRAM_BOT_TOKEN=1234567890:ABCdefGHIjklMNOpqrSTUvwxYZ
TELEGRAM_CHAT_ID=123456789

# News APIs
ALPHAVANTAGE_API_KEY=YOURKEYHERE
FINNHUB_API_KEY=YOURKEYHERE
NEWSAPI_API_KEY=YOURKEYHERE

# LLM APIs
OPENAI_API_KEY=sk-proj-...
GEMINI_API_KEY=AIza...
GROQ_API_KEY=gsk_...

# Dashboard
DASHBOARD_PASSWORD=YourSecurePassword123
```

---

## Common Patterns

### Logging

```python
from src.utils.logging_setup import get_logger

logger = get_logger(__name__)

logger.debug("Detailed info")
logger.info("General info")
logger.warning("Warning message")
logger.error("Error occurred", exc_info=True)
logger.critical("Critical failure")
```

### Error Handling

```python
try:
    result = operation()
except SpecificError as e:
    logger.error(f"Specific error: {e}")
    notification_manager.send_error_notification(e, "Context", priority='high')
    # Handle or re-raise
except Exception as e:
    logger.error(f"Unexpected error: {e}", exc_info=True)
    raise
```

### Configuration Loading

```python
import yaml

with open('config/config.yaml', 'r') as f:
    config = yaml.safe_load(f)

# Access nested values
fetch_interval = config['monitoring']['fetch_interval_minutes']
```

### Environment Variables

```python
import os
from dotenv import load_dotenv

load_dotenv()

api_key = os.getenv('ALPHAVANTAGE_API_KEY')
if not api_key:
    raise ValueError("API key not set")
```

---

## Troubleshooting Checklist

### News Not Fetching
- [ ] API key set in `.env`
- [ ] API key valid and not expired
- [ ] Rate limit not exceeded
- [ ] Internet connection working
- [ ] News source enabled in config
- [ ] Check `logs/error.log`

### LLM Processing Fails
- [ ] API key set in `.env`
- [ ] API key valid and has credits
- [ ] Rate limit not exceeded
- [ ] Model name correct in config
- [ ] Check `logs/error.log` for details

### Telegram Not Working
- [ ] Bot token correct in `.env`
- [ ] Chat ID correct in `.env`
- [ ] Started chat with bot
- [ ] Bot not blocked
- [ ] Internet connection working
- [ ] Test with curl command

### Dashboard Won't Start
- [ ] Virtual environment activated
- [ ] Streamlit installed (`pip install streamlit`)
- [ ] Port 8501 not in use
- [ ] Config files exist and valid
- [ ] Check terminal for error messages

### High Costs
- [ ] Check LLM usage in logs
- [ ] Review rate limiting settings
- [ ] Check cache hit rate
- [ ] Consider cheaper LLM provider
- [ ] Reduce fetch frequency

---

## Performance Tips

1. **Increase cache hit rate**: Higher `max_age_days` in cache config
2. **Reduce API costs**: Use cheaper LLM models (Gemini Flash)
3. **Faster dashboard**: Enable caching in Streamlit
4. **Lower latency**: Use faster LLM providers (Groq)
5. **Reduce notifications**: Adjust rate limits and error thresholds

---

## Security Best Practices

1. **Never commit `.env` file** to git
2. **Use strong dashboard password**
3. **Rotate API keys** periodically
4. **Review logs** for unauthorized access
5. **Keep dependencies updated**: `pip list --outdated`
6. **Use HTTPS** for remote dashboard access

---

## Useful Snippets

### Test Telegram Bot
```powershell
python -c "from dotenv import load_dotenv; import os, requests; load_dotenv(); print(requests.post(f'https://api.telegram.org/bot{os.getenv(\"TELEGRAM_BOT_TOKEN\")}/sendMessage', json={'chat_id': os.getenv('TELEGRAM_CHAT_ID'), 'text': '🎉 System online!'}).json())"
```

### Check API Key
```powershell
python -c "import os; from dotenv import load_dotenv; load_dotenv(); print('Set' if os.getenv('ALPHAVANTAGE_API_KEY') else 'Missing')"
```

### View System Status
```powershell
python -c "from src.services.health_monitor import HealthMonitor; hm = HealthMonitor(); print(hm.get_system_status())"
```

### Calculate Costs
```powershell
python -c "from src.services.llm_processor import LLMProcessor; lp = LLMProcessor(config); print(f'Total cost: ${lp.get_total_cost():.2f}')"
```

---

## Documentation Index

1. [Project Overview](00_PROJECT_OVERVIEW.md) - System overview and goals
2. [Architecture](01_ARCHITECTURE.md) - Detailed architecture design
3. [Setup Guide](02_SETUP_GUIDE.md) - Step-by-step setup instructions
4. [Abstraction Layer](04_ABSTRACTION_LAYER_DESIGN.md) - Base class design
5. [Component Specs](05_COMPONENT_SPECIFICATIONS.md) - Implementation details
6. [Logging & Errors](06_LOGGING_AND_ERROR_HANDLING.md) - Error handling strategy
7. [Development Workflow](07_DEVELOPMENT_WORKFLOW.md) - Development guide
8. [Quick Reference](08_QUICK_REFERENCE.md) - This document

---

## Support Resources

- **Documentation**: `build_docs/` directory
- **Logs**: `logs/` directory
- **Configuration**: `config/` directory
- **Test Scripts**: `tests/manual/` directory

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Quick Reference

