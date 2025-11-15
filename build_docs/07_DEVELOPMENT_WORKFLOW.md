# Development Workflow

## Overview

This document outlines the recommended development workflow, from initial setup through iterative development to testing and debugging.

## Table of Contents
1. [Initial Setup](#initial-setup)
2. [Development Phases](#development-phases)
3. [Coding Standards](#coding-standards)
4. [Testing Strategy](#testing-strategy)
5. [Debugging Workflow](#debugging-workflow)
6. [Common Tasks](#common-tasks)

---

## Initial Setup

### Day 1: Environment Setup

**Goal**: Get development environment ready

```powershell
# 1. Clone/create project
cd C:\personal_projects
mkdir news-monitoring-system
cd news-monitoring-system

# 2. Create virtual environment
python -m venv venv
.\venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Create directory structure
# (Run setup script or create manually per setup guide)

# 5. Configure environment variables
# Create .env file with API keys

# 6. Test Telegram bot
python test_telegram.py

# 7. Verify setup
python test_config.py
python test_apis.py
```

**Success Criteria**:
- ✅ Virtual environment activated
- ✅ All dependencies installed
- ✅ Configuration files created
- ✅ Telegram bot responds
- ✅ API keys working

---

## Development Phases

### Phase 1: Core Abstractions (Week 1)

**Objective**: Implement base classes and utilities

#### Tasks:
1. Create `src/core/news_source.py` (NewsSource base class)
2. Create `src/core/llm_provider.py` (LLMProvider base class)
3. Create `src/utils/logging_setup.py` (Logging utilities)
4. Test base classes with mock implementations

#### Implementation Order:

**Day 1-2: Logging Setup**
```powershell
# Create logging utilities
code src/utils/logging_setup.py

# Test logging
python -c "from src.utils.logging_setup import setup_logging, get_logger; setup_logging(); logger = get_logger(__name__); logger.info('Test')"

# Check log files
cat logs/info.log
```

**Day 3-4: NewsSource Base Class**
```python
# src/core/news_source.py
# Implement as per Architecture documentation
```

**Day 5: LLMProvider Base Class**
```python
# src/core/llm_provider.py
# Implement as per Architecture documentation
```

#### Verification:
```python
# test_core.py
from src.core.news_source import NewsSource, Article
from src.core.llm_provider import LLMProvider

# Test that base classes can be instantiated (with implementations)
# Test that abstract methods raise NotImplementedError
```

---

### Phase 2: Notification System (Week 1-2)

**Objective**: Get notifications working end-to-end

#### Tasks:
1. Implement `TelegramBot`
2. Implement `ErrorTracker`
3. Implement `RateLimiter`
4. Implement `NotificationManager`
5. Test notification flow

#### Implementation:

**Day 6: Telegram Bot**
```python
# src/notifications/telegram_bot.py
# Implement TelegramBot class

# Test immediately
python -c "from src.notifications.telegram_bot import TelegramBot; bot = TelegramBot({'bot_token_env': 'TELEGRAM_BOT_TOKEN', 'chat_id_env': 'TELEGRAM_CHAT_ID'}); bot.send_message('Test from dev')"
```

**Day 7: Error Tracking**
```python
# src/notifications/error_tracker.py
# Implement ErrorTracker class

# Test error deduplication
```

**Day 8: Notification Manager**
```python
# src/notifications/notification_manager.py
# Integrate all notification components

# End-to-end test
python -c "from src.notifications.notification_manager import NotificationManager; nm = NotificationManager(config); nm.send_notification('Integration test')"
```

---

### Phase 3: First News Source (Week 2)

**Objective**: Get news fetching working

#### Tasks:
1. Implement `AlphaVantageSource`
2. Test news fetching
3. Verify article parsing
4. Test rate limiting

#### Implementation:

```python
# src/news_sources/alphavantage_source.py
from src.core.news_source import NewsSource, Article

class AlphaVantageSource(NewsSource):
    # Implement methods
    pass

# Test
if __name__ == "__main__":
    import yaml
    with open('config/sources.yaml') as f:
        config = yaml.safe_load(f)['alphavantage']
    
    source = AlphaVantageSource(config)
    articles = source.fetch_news(['finance'], limit=5)
    
    for article in articles:
        print(f"{article.title} - {article.source}")
```

#### Debugging:
```powershell
# Enable debug logging
$env:LOG_LEVEL="DEBUG"

# Run with verbose output
python -c "from src.utils.logging_setup import setup_logging; setup_logging(log_level='DEBUG'); from src.news_sources.alphavantage_source import AlphaVantageSource; # ... test code"

# Check debug logs
cat logs/debug.log
```

---

### Phase 4: First LLM Provider (Week 2-3)

**Objective**: Get article processing working

#### Tasks:
1. Implement `OpenAIProvider` or `GeminiProvider`
2. Test summarization
3. Test classification
4. Test sentiment analysis
5. Verify cost tracking

#### Implementation:

```python
# src/llm_providers/openai_provider.py
from src.core.llm_provider import LLMProvider

class OpenAIProvider(LLMProvider):
    # Implement methods
    pass

# Test each function separately
if __name__ == "__main__":
    provider = OpenAIProvider(config)
    
    # Test summarization
    summary = provider.summarize("Long article text here...")
    print(f"Summary: {summary}")
    
    # Test classification
    categories = provider.classify("Article text", ['politics', 'economics', 'finance'])
    print(f"Categories: {categories}")
    
    # Test sentiment
    sentiment = provider.analyze_sentiment("Article text")
    print(f"Sentiment: {sentiment}")
    
    # Check cost
    print(f"Total cost: ${provider.get_total_cost()}")
```

---

### Phase 5: Service Layer (Week 3)

**Objective**: Orchestrate components

#### Tasks:
1. Implement `CacheManager`
2. Implement `NewsAggregator`
3. Implement `LLMProcessor`
4. Implement `NewsMonitorService`
5. Test end-to-end flow

#### Implementation Order:

**1. Cache Manager**
```python
# src/services/cache_manager.py
# Test caching
cache = CacheManager(config)
cache.cache_article("test123", {"title": "Test"})
assert cache.is_article_cached("test123")
data = cache.get_cached_article("test123")
```

**2. News Aggregator**
```python
# src/services/news_aggregator.py
aggregator = NewsAggregator([alpha_vantage_source])
articles = aggregator.fetch_all(['finance'])
```

**3. LLM Processor**
```python
# src/services/llm_processor.py
processor = LLMProcessor([openai_provider])
result = processor.process_article(article.id, article.content, ['finance'])
```

**4. Monitor Service**
```python
# src/services/news_monitor_service.py
service = NewsMonitorService(config)
# Test one cycle
service._fetch_and_process_news()
```

---

### Phase 6: Dashboard (Week 4)

**Objective**: Create web interface

#### Tasks:
1. Create dashboard app skeleton
2. Implement authentication
3. Implement health panel
4. Implement news feed skeleton
5. Implement notification log skeleton

#### Development:

```powershell
# Run dashboard in development mode
streamlit run src/dashboard/app.py

# The dashboard will auto-reload on file changes
```

#### Testing:
- Test authentication with correct/incorrect passwords
- Verify health panel displays component status
- Check responsive design on phone

---

## Coding Standards

### Python Style Guide

Follow PEP 8 with these specifics:

#### Imports
```python
# Standard library
import os
import sys
from datetime import datetime
from typing import List, Dict, Optional

# Third-party
import requests
import yaml
from openai import OpenAI

# Local
from src.core.news_source import NewsSource
from src.utils.logging_setup import get_logger
```

#### Type Hints
```python
# Always use type hints
def fetch_news(self, 
               topics: List[str], 
               limit: int = 50) -> List[Article]:
    pass

# Use Optional for nullable types
def get_cached_article(self, article_id: str) -> Optional[Dict]:
    pass
```

#### Docstrings
```python
def process_article(self, article: Article) -> ProcessedResult:
    """
    Process article with LLM provider.
    
    Performs summarization, classification, and sentiment analysis.
    
    Args:
        article: Article object to process
        
    Returns:
        ProcessedResult with all analyses
        
    Raises:
        LLMProviderException: If processing fails after retries
        
    Example:
        result = processor.process_article(article)
        print(result.summary)
    """
    pass
```

#### Error Handling
```python
# Specific exceptions first
try:
    result = api_call()
except requests.ConnectionError as e:
    logger.error(f"Connection failed: {e}")
    return None
except requests.Timeout as e:
    logger.warning(f"Request timeout: {e}")
    return None
except Exception as e:
    logger.error(f"Unexpected error: {e}", exc_info=True)
    raise
```

### File Organization

```python
# File header
"""
Module description.

This module provides...
"""

# Imports
import ...

# Constants
DEFAULT_TIMEOUT = 30
MAX_RETRIES = 3

# Module-level logger
logger = logging.getLogger(__name__)

# Classes
class MyClass:
    """Class docstring."""
    pass

# Functions
def my_function():
    """Function docstring."""
    pass

# Main execution (if script)
if __name__ == "__main__":
    main()
```

---

## Testing Strategy

### Manual Testing

#### Test Scripts Location
```
tests/manual/
├── test_telegram.py
├── test_news_sources.py
├── test_llm_providers.py
├── test_cache.py
└── test_end_to_end.py
```

#### Example Test Script

```python
# tests/manual/test_news_sources.py
"""Manual test script for news sources."""

import yaml
from src.news_sources.alphavantage_source import AlphaVantageSource
from src.utils.logging_setup import setup_logging

def test_alpha_vantage():
    """Test Alpha Vantage source."""
    print("Testing Alpha Vantage Source...")
    
    # Setup
    setup_logging(log_level='DEBUG')
    with open('config/sources.yaml') as f:
        config = yaml.safe_load(f)['alphavantage']
    
    # Test
    source = AlphaVantageSource(config)
    articles = source.fetch_news(['finance'], limit=5)
    
    # Verify
    assert len(articles) > 0, "No articles fetched"
    assert articles[0].title, "Article missing title"
    
    print(f"✅ Fetched {len(articles)} articles")
    print(f"Health: {source.get_health_status()}")
    
    # Print sample article
    article = articles[0]
    print(f"\nSample Article:")
    print(f"Title: {article.title}")
    print(f"Source: {article.source}")
    print(f"Published: {article.published_at}")
    print(f"URL: {article.url}")

if __name__ == "__main__":
    test_alpha_vantage()
```

### Automated Testing (Future)

```python
# tests/test_news_source.py
import pytest
from src.core.news_source import NewsSource, Article

def test_news_source_abstract():
    """Test that NewsSource cannot be instantiated directly."""
    with pytest.raises(TypeError):
        NewsSource({})

def test_article_serialization():
    """Test Article to_dict and from_dict."""
    article = Article(
        id="test123",
        title="Test",
        content="Content",
        source="Test Source",
        url="http://test.com",
        published_at=datetime.now(),
        topics=["test"]
    )
    
    # Serialize
    data = article.to_dict()
    
    # Deserialize
    restored = Article.from_dict(data)
    
    assert restored.id == article.id
    assert restored.title == article.title
```

---

## Debugging Workflow

### Enable Debug Mode

```powershell
# Set environment variable
$env:LOG_LEVEL = "DEBUG"

# Or modify config/logging_config.yaml temporarily
# Change root level to DEBUG
```

### Common Debugging Scenarios

#### 1. News Fetching Fails

**Check:**
```powershell
# Test API key
python -c "import os; from dotenv import load_dotenv; load_dotenv(); print(os.getenv('ALPHAVANTAGE_API_KEY'))"

# Test API directly
python -c "import requests; response = requests.get('https://www.alphavantage.co/query?function=NEWS_SENTIMENT&apikey=YOUR_KEY&limit=1'); print(response.json())"

# Check logs
cat logs/debug.log | Select-String "AlphaVantage"
```

#### 2. LLM Processing Fails

**Check:**
```powershell
# Test LLM API
python -c "from openai import OpenAI; client = OpenAI(); response = client.chat.completions.create(model='gpt-4o-mini', messages=[{'role': 'user', 'content': 'test'}]); print(response.choices[0].message.content)"

# Check token usage
python -c "# ... get last response; print(response.usage)"

# Check cost
# Look in logs for cost tracking
```

#### 3. Telegram Not Receiving

**Check:**
```powershell
# Test bot token
curl.exe https://api.telegram.org/bot<YOUR_TOKEN>/getMe

# Test sending
curl.exe -X POST https://api.telegram.org/bot<YOUR_TOKEN>/sendMessage -d "chat_id=<YOUR_CHAT_ID>&text=test"

# Check chat ID
curl.exe https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
```

#### 4. Cache Issues

**Check:**
```powershell
# List cache files
ls data/cache/articles/
ls data/cache/processed/

# Check cache size
python -c "from src.services.cache_manager import CacheManager; cm = CacheManager({'directory': 'data/cache'}); print(f'Cache size: {cm.get_cache_size_mb():.2f} MB')"

# Clear cache
rm -r data/cache/articles/*
rm -r data/cache/processed/*
```

### Interactive Debugging

```python
# Add breakpoint in code
import pdb; pdb.set_trace()

# Or use iPython
from IPython import embed; embed()

# Common pdb commands:
# n - next line
# s - step into
# c - continue
# p variable - print variable
# l - list code
# q - quit
```

---

## Common Tasks

### Adding a New News Source

1. Create file: `src/news_sources/new_source.py`
2. Inherit from `NewsSource`
3. Implement abstract methods
4. Add configuration to `config/sources.yaml`
5. Add API key to `.env`
6. Test with manual script
7. Add to active sources in `config/config.yaml`

### Adding a New LLM Provider

1. Create file: `src/llm_providers/new_provider.py`
2. Inherit from `LLMProvider`
3. Implement abstract methods
4. Add configuration to `config/llm_providers.yaml`
5. Add API key to `.env`
6. Test with manual script
7. Add to active providers or fallback chain

### Updating Configuration

```powershell
# Edit config
code config/config.yaml

# No restart needed for some changes (if implemented dynamic reload)
# Otherwise restart service
```

### Checking System Health

```powershell
# Check logs
cat logs/info.log -Tail 50

# Check error log
cat logs/error.log

# Check notification history
# View in dashboard or check data/state/notification_history.json

# Check cache status
python -c "from src.services.cache_manager import CacheManager; cm = CacheManager({'directory': 'data/cache'}); print(f'Size: {cm.get_cache_size_mb():.2f} MB')"
```

### Clearing Data

```powershell
# Clear cache
rm -r data/cache/*

# Clear state
rm -r data/state/*

# Clear logs
rm logs/*.log

# Careful! This will require re-fetching and re-processing
```

---

## Daily Development Routine

### Morning Checklist
1. Activate virtual environment
2. Pull latest changes (if using git)
3. Check logs for overnight errors
4. Review notification history
5. Plan today's tasks

### Development Session
1. Create feature branch (if using git)
2. Implement feature
3. Test manually
4. Check logs for errors
5. Commit changes

### End of Day
1. Run full test suite (when available)
2. Check system health
3. Review logs
4. Push changes (if using git)
5. Document any issues

---

## Git Workflow (If Using Git)

```powershell
# Initial setup
git init
git add .
git commit -m "Initial commit"

# Daily workflow
git checkout -b feature/news-source-finnhub
# ... make changes ...
git add src/news_sources/finnhub_source.py
git commit -m "Add Finnhub news source"
git checkout main
git merge feature/news-source-finnhub

# View history
git log --oneline --graph
```

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Development Guide

