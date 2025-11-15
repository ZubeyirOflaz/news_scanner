# Logging and Error Handling Strategy

## Overview

Comprehensive logging and intelligent error handling are critical for monitoring system health, debugging issues, and maintaining reliability. This document defines the logging strategy and error handling patterns for the entire system.

## Table of Contents
1. [Logging Strategy](#logging-strategy)
2. [Log Configuration](#log-configuration)
3. [Error Handling Patterns](#error-handling-patterns)
4. [Error Notification Strategy](#error-notification-strategy)
5. [Implementation Examples](#implementation-examples)

---

## Logging Strategy

### Logging Levels

#### DEBUG
**When to use**: Detailed diagnostic information  
**Examples**:
- Function entry/exit
- Variable values during processing
- API request/response details
- Cache hits/misses

```python
logger.debug(f"Fetching news from {source_name} with params: {params}")
logger.debug(f"Cache hit for article {article_id}")
```

#### INFO
**When to use**: General informational messages  
**Examples**:
- Service startup/shutdown
- Configuration loaded
- Successful operations
- Key milestones

```python
logger.info(f"NewsMonitorService started successfully")
logger.info(f"Fetched {len(articles)} articles from {source_name}")
```

#### WARNING
**When to use**: Something unexpected but not critical  
**Examples**:
- Rate limit approaching
- Deprecated functionality used
- Recoverable errors
- Performance degradation

```python
logger.warning(f"Rate limit at 90%, slowing down requests")
logger.warning(f"Failed to parse article, skipping: {article_id}")
```

#### ERROR
**When to use**: Error that affects specific operation  
**Examples**:
- API request failure
- Processing error for single item
- Configuration error
- Recoverable component failure

```python
logger.error(f"Failed to fetch from {source_name}: {error}")
logger.error(f"LLM processing failed for article {article_id}: {error}")
```

#### CRITICAL
**When to use**: System-wide failure  
**Examples**:
- Service crash
- Database corruption
- Critical component failure
- Security breach

```python
logger.critical(f"Telegram bot connection lost, cannot send notifications")
logger.critical(f"Configuration file corrupted, system cannot start")
```

### Logging Structure

#### Standard Log Format
```
TIMESTAMP - LOGGER_NAME - LEVEL - [FILE:LINE] - FUNCTION() - MESSAGE
```

Example:
```
2025-10-15 14:32:45 - src.news_sources.AlphaVantageSource - INFO - [alphavantage_source.py:45] - fetch_news() - Fetched 20 articles from Alpha Vantage
```

#### Contextual Logging

Always include relevant context:

```python
# Good: Includes context
logger.info(
    f"Processed article {article_id} from {source} "
    f"in {processing_time:.2f}s (cost: ${cost:.4f})"
)

# Bad: Lacks context
logger.info("Processing complete")
```

### Log File Organization

```
logs/
├── info.log           # INFO and above
├── error.log          # ERROR and above
├── debug.log          # DEBUG and above (development only)
└── archived/          # Rotated logs
    ├── info.log.1
    ├── info.log.2
    └── ...
```

### Log Rotation

- **Max file size**: 10MB per log file
- **Backup count**: 5 files
- **Total log storage**: ~50MB per log type
- **Rotation trigger**: Size-based
- **Archive location**: `logs/archived/`

---

## Log Configuration

### Complete Logging Setup

File: `src/utils/logging_setup.py`

```python
"""
Centralized logging configuration.
"""

import logging
import logging.config
import yaml
from pathlib import Path
from typing import Optional


def setup_logging(config_path: Optional[str] = None, 
                 log_level: Optional[str] = None):
    """
    Set up logging configuration.
    
    Args:
        config_path: Path to logging config YAML file
        log_level: Override log level (DEBUG, INFO, WARNING, ERROR, CRITICAL)
    """
    # Default config path
    if config_path is None:
        config_path = 'config/logging_config.yaml'
    
    # Load logging configuration
    with open(config_path, 'r') as f:
        config = yaml.safe_load(f)
    
    # Override log level if specified
    if log_level:
        for logger_config in config.get('loggers', {}).values():
            logger_config['level'] = log_level
        config['root']['level'] = log_level
    
    # Create logs directory
    Path('logs').mkdir(exist_ok=True)
    
    # Apply configuration
    logging.config.dictConfig(config)
    
    # Test logging
    logger = logging.getLogger(__name__)
    logger.info("Logging system initialized")


def get_logger(name: str) -> logging.Logger:
    """
    Get logger for module.
    
    Args:
        name: Logger name (typically __name__)
        
    Returns:
        Configured logger
        
    Usage:
        logger = get_logger(__name__)
        logger.info("Message")
    """
    return logging.getLogger(name)


class LoggerMixin:
    """
    Mixin to add logging capability to classes.
    
    Usage:
        class MyClass(LoggerMixin):
            def __init__(self):
                super().__init__()
                self.logger.info("MyClass initialized")
    """
    
    @property
    def logger(self) -> logging.Logger:
        """Get logger for this class."""
        if not hasattr(self, '_logger'):
            self._logger = logging.getLogger(
                f"{self.__class__.__module__}.{self.__class__.__name__}"
            )
        return self._logger


# Performance logging decorator
def log_execution_time(func):
    """
    Decorator to log function execution time.
    
    Usage:
        @log_execution_time
        def slow_function():
            pass
    """
    import functools
    import time
    
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        logger = logging.getLogger(func.__module__)
        start_time = time.time()
        
        try:
            result = func(*args, **kwargs)
            execution_time = time.time() - start_time
            logger.debug(
                f"{func.__name__}() completed in {execution_time:.3f}s"
            )
            return result
        except Exception as e:
            execution_time = time.time() - start_time
            logger.error(
                f"{func.__name__}() failed after {execution_time:.3f}s: {e}"
            )
            raise
    
    return wrapper
```

---

## Error Handling Patterns

### Pattern 1: Try-Except with Logging

```python
def fetch_news(self, topics: List[str]) -> List[Article]:
    """Fetch news with proper error handling."""
    try:
        # Attempt operation
        articles = self._make_api_request(topics)
        self.logger.info(f"Successfully fetched {len(articles)} articles")
        return articles
        
    except requests.ConnectionError as e:
        # Log specific error type
        self.logger.error(f"Connection error while fetching news: {e}")
        # Notify if critical
        self.notification_manager.send_error_notification(
            e, "NewsSource.fetch_news", priority='high'
        )
        # Return empty list to continue execution
        return []
        
    except requests.Timeout as e:
        self.logger.warning(f"Request timeout: {e}")
        # Don't notify for timeout, just retry
        return []
        
    except Exception as e:
        # Catch-all for unexpected errors
        self.logger.error(f"Unexpected error fetching news: {e}", exc_info=True)
        self.notification_manager.send_error_notification(
            e, "NewsSource.fetch_news", priority='critical'
        )
        return []
```

### Pattern 2: Context Manager for Resources

```python
from contextlib import contextmanager

@contextmanager
def managed_cache_operation(cache_file: Path):
    """Context manager for cache operations with error handling."""
    logger = logging.getLogger(__name__)
    
    try:
        # Open resource
        f = open(cache_file, 'r')
        logger.debug(f"Opened cache file: {cache_file}")
        yield f
        
    except FileNotFoundError:
        logger.warning(f"Cache file not found: {cache_file}")
        yield None
        
    except Exception as e:
        logger.error(f"Cache operation failed: {e}")
        yield None
        
    finally:
        # Always cleanup
        if 'f' in locals() and f:
            f.close()
            logger.debug(f"Closed cache file: {cache_file}")


# Usage
with managed_cache_operation(cache_path) as f:
    if f:
        data = json.load(f)
```

### Pattern 3: Retry with Exponential Backoff

```python
from tenacity import (
    retry,
    stop_after_attempt,
    wait_exponential,
    retry_if_exception_type,
    before_log,
    after_log
)

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10),
    retry=retry_if_exception_type((requests.ConnectionError, requests.Timeout)),
    before=before_log(logger, logging.INFO),
    after=after_log(logger, logging.WARNING)
)
def make_api_request(url: str, params: dict) -> dict:
    """
    Make API request with automatic retry.
    
    Will retry 3 times with exponential backoff (2s, 4s, 8s)
    for connection errors and timeouts.
    """
    logger.info(f"Making API request to {url}")
    response = requests.get(url, params=params, timeout=30)
    response.raise_for_status()
    return response.json()
```

### Pattern 4: Graceful Degradation

```python
def process_article(self, article: Article) -> Optional[ProcessedResult]:
    """Process article with graceful degradation."""
    
    # Try primary LLM provider
    try:
        result = self.primary_llm.process_article(
            article.id, 
            article.content, 
            self.categories
        )
        self.logger.info(f"Processed with primary provider: {article.id}")
        return result
        
    except LLMProviderException as e:
        self.logger.warning(f"Primary LLM failed, trying fallback: {e}")
        
        # Try fallback provider
        try:
            result = self.fallback_llm.process_article(
                article.id,
                article.content,
                self.categories
            )
            self.logger.info(f"Processed with fallback provider: {article.id}")
            return result
            
        except LLMProviderException as e:
            self.logger.error(f"All LLM providers failed for {article.id}: {e}")
            
            # Return partial result instead of failing completely
            return ProcessedResult(
                article_id=article.id,
                summary="[Processing failed]",
                classification={},
                sentiment=Sentiment.NEUTRAL,
                sentiment_score=0.0,
                sentiment_confidence=0.0,
                processed_at=datetime.now(),
                provider="fallback",
                cost=0.0,
                tokens_used={'input': 0, 'output': 0},
                metadata={'error': str(e)}
            )
```

### Pattern 5: Error Recovery

```python
def run_monitoring_loop(self):
    """Main monitoring loop with error recovery."""
    retry_count = 0
    max_retries = 3
    
    while self.running:
        try:
            # Normal operation
            self._fetch_and_process_news()
            retry_count = 0  # Reset on success
            time.sleep(self.config['fetch_interval_minutes'] * 60)
            
        except Exception as e:
            retry_count += 1
            self.logger.error(f"Monitoring loop error (attempt {retry_count}/{max_retries}): {e}")
            
            if retry_count >= max_retries:
                # Critical error, notify and stop
                self.logger.critical("Max retries exceeded, stopping service")
                self.notification_manager.send_error_notification(
                    e, "NewsMonitorService", priority='critical'
                )
                self.running = False
            else:
                # Recoverable, wait and retry
                wait_time = 60 * retry_count  # 1min, 2min, 3min
                self.logger.info(f"Retrying in {wait_time} seconds...")
                time.sleep(wait_time)
```

---

## Error Notification Strategy

### Error Priority Matrix

| Error Type | Priority | Notify After | Suppress Duration | Max/Day |
|------------|----------|--------------|-------------------|---------|
| Service crash | Critical | Immediately | N/A | 50 |
| API auth failure | High | 1 occurrence | 2 hours | 10 |
| API rate limit | High | 3 occurrences | 2 hours | 10 |
| Single article fail | Medium | 10 occurrences | 6 hours | 3 |
| Cache miss | Low | Never | N/A | 0 |
| Config validation warning | Low | Never | N/A | 0 |

### Error Code Convention

Format: `{Component}:{ErrorType}`

Examples:
- `NewsSource:ConnectionError`
- `LLMProvider:RateLimitExceeded`
- `CacheManager:WriteFailure`
- `TelegramBot:SendFailure`

### Notification Content Template

```python
def format_error_notification(
    error_code: str,
    error: Exception,
    context: str,
    additional_info: dict = None
) -> str:
    """Format error notification message."""
    
    message = f"""
🚨 <b>Error Detected</b>

<b>Error Code:</b> <code>{error_code}</code>
<b>Component:</b> {context}
<b>Error Type:</b> {type(error).__name__}
<b>Message:</b> {str(error)}
<b>Time:</b> {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}
"""
    
    if additional_info:
        message += "\n<b>Additional Info:</b>\n"
        for key, value in additional_info.items():
            message += f"  • {key}: {value}\n"
    
    return message
```

### Error Tracking Implementation

```python
# In your service class
from src.notifications.notification_manager import NotificationManager

class MyService:
    def __init__(self, config):
        self.notification_manager = NotificationManager(config['notifications'])
    
    def handle_error(self, error: Exception, context: str, priority: str = 'medium'):
        """Centralized error handling."""
        # Log the error
        self.logger.error(f"{context}: {error}", exc_info=True)
        
        # Generate error code
        error_code = f"{context}:{type(error).__name__}"
        
        # Send notification (with intelligent deduplication)
        self.notification_manager.send_error_notification(
            error=error,
            context=context,
            priority=priority
        )
```

---

## Implementation Examples

### Complete Example: NewsSource with Logging

```python
from src.utils.logging_setup import LoggerMixin, log_execution_time

class AlphaVantageSource(NewsSource, LoggerMixin):
    """News source with comprehensive logging."""
    
    def __init__(self, config: Dict):
        super().__init__(config)
        self.logger.info(f"Initializing AlphaVantageSource")
        self.logger.debug(f"Configuration: {self._sanitize_config(config)}")
    
    @log_execution_time
    def fetch_news(self, topics: List[str], **kwargs) -> List[Article]:
        """Fetch news with detailed logging."""
        self.logger.info(f"Fetching news for topics: {topics}")
        
        try:
            # Log request details
            self.logger.debug(f"Request parameters: topics={topics}, limit={kwargs.get('limit')}")
            
            # Make request
            articles = self._make_request_with_retry(
                lambda: self._fetch_from_api(topics, **kwargs)
            )
            
            # Log success
            self.logger.info(
                f"Successfully fetched {len(articles)} articles "
                f"(request_count: {self._total_requests})"
            )
            
            return articles
            
        except NewsSourceException as e:
            self.logger.error(f"Fetch failed: {e}", exc_info=True)
            raise
    
    def _sanitize_config(self, config: Dict) -> Dict:
        """Remove sensitive data from config for logging."""
        safe_config = config.copy()
        if 'api_key' in safe_config:
            safe_config['api_key'] = '***'
        return safe_config
```

### Complete Example: Service with Error Handling

```python
from src.utils.logging_setup import get_logger, log_execution_time
from src.notifications.notification_manager import NotificationManager

class NewsMonitorService:
    """Service with comprehensive error handling."""
    
    def __init__(self, config: dict):
        self.logger = get_logger(__name__)
        self.config = config
        self.notification_manager = NotificationManager(config['notifications'])
        self.running = False
        
        self.logger.info("NewsMonitorService initialized")
    
    def start(self):
        """Start monitoring service."""
        try:
            self.logger.info("Starting NewsMonitorService")
            self.running = True
            self._monitoring_loop()
            
        except KeyboardInterrupt:
            self.logger.info("Received shutdown signal")
            self.stop()
            
        except Exception as e:
            self.logger.critical(f"Service crashed: {e}", exc_info=True)
            self.notification_manager.send_error_notification(
                error=e,
                context="NewsMonitorService.start",
                priority='critical'
            )
            raise
    
    def stop(self):
        """Stop monitoring service gracefully."""
        self.logger.info("Stopping NewsMonitorService")
        self.running = False
        self.logger.info("NewsMonitorService stopped")
    
    @log_execution_time
    def _monitoring_loop(self):
        """Main monitoring loop with error recovery."""
        consecutive_failures = 0
        max_failures = 5
        
        while self.running:
            try:
                self.logger.debug("Starting monitoring cycle")
                
                # Fetch news
                articles = self._fetch_news()
                self.logger.info(f"Fetched {len(articles)} articles")
                
                # Process articles
                for article in articles:
                    try:
                        self._process_article(article)
                    except Exception as e:
                        self.logger.error(f"Failed to process article {article.id}: {e}")
                        # Continue with next article
                
                # Reset failure counter on success
                consecutive_failures = 0
                
                # Wait for next cycle
                time.sleep(self.config['monitoring']['fetch_interval_minutes'] * 60)
                
            except Exception as e:
                consecutive_failures += 1
                self.logger.error(
                    f"Monitoring cycle failed "
                    f"({consecutive_failures}/{max_failures}): {e}",
                    exc_info=True
                )
                
                if consecutive_failures >= max_failures:
                    self.logger.critical(
                        f"Too many consecutive failures ({max_failures}), stopping service"
                    )
                    self.notification_manager.send_error_notification(
                        error=Exception(f"Service stopped after {max_failures} failures"),
                        context="NewsMonitorService._monitoring_loop",
                        priority='critical'
                    )
                    self.running = False
                else:
                    # Exponential backoff
                    wait_time = min(60 * (2 ** consecutive_failures), 600)  # Max 10 minutes
                    self.logger.info(f"Retrying in {wait_time} seconds")
                    time.sleep(wait_time)
    
    def _fetch_news(self) -> List[Article]:
        """Fetch news with error handling."""
        try:
            return self.news_aggregator.fetch_all(self.config['monitoring']['topics'])
        except Exception as e:
            self.logger.error(f"Failed to fetch news: {e}")
            self.notification_manager.send_error_notification(
                error=e,
                context="NewsMonitorService._fetch_news",
                priority='high'
            )
            return []
    
    def _process_article(self, article: Article):
        """Process article with error handling."""
        try:
            # Check cache
            if self.cache_manager.get_processed_result(article.id):
                self.logger.debug(f"Article {article.id} already processed (cache hit)")
                return
            
            # Process with LLM
            result = self.llm_processor.process_article(
                article.id,
                article.content,
                self.config['monitoring']['topics']
            )
            
            # Save to cache
            self.cache_manager.save_processed_result(article.id, result.to_dict())
            
            # Check notification triggers
            self._check_notification_triggers(article, result)
            
        except Exception as e:
            self.logger.error(f"Failed to process article {article.id}: {e}")
            # Don't re-raise, continue with next article
```

---

## Best Practices

### DO:
✅ Log at appropriate levels  
✅ Include context in log messages  
✅ Use structured logging for complex data  
✅ Handle exceptions at the right level  
✅ Provide recovery mechanisms  
✅ Test error handling paths  
✅ Document expected errors  

### DON'T:
❌ Log sensitive data (API keys, passwords)  
❌ Log in tight loops (causes performance issues)  
❌ Catch exceptions without logging  
❌ Use bare `except:` clauses  
❌ Ignore errors silently  
❌ Log and re-raise the same error multiple times  

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Implementation Guide

