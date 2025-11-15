# System Architecture Documentation

## Table of Contents
1. [Architecture Principles](#architecture-principles)
2. [Layer Architecture](#layer-architecture)
3. [Component Design](#component-design)
4. [Data Flow](#data-flow)
5. [Error Handling Strategy](#error-handling-strategy)
6. [Scalability Considerations](#scalability-considerations)

---

## Architecture Principles

### 1. Separation of Concerns
Each component has a single, well-defined responsibility:
- **News Sources**: Only fetch and parse news data
- **LLM Providers**: Only process text with AI models
- **Notifications**: Only send messages
- **Dashboard**: Only display information
- **Services**: Only orchestrate components

### 2. Abstraction & Extensibility
- Base classes define contracts
- Implementations are pluggable
- New providers can be added without modifying existing code
- Configuration-driven behavior

### 3. Fail-Safe Design
- Graceful degradation when services fail
- Comprehensive error logging
- User notification of critical failures
- Automatic retry with exponential backoff

### 4. Configuration Over Code
- All behavior controlled by YAML files
- No hardcoded values
- Environment-specific configurations
- Runtime reconfiguration support (future)

### 5. Observability
- Comprehensive logging at all levels
- Health status monitoring
- Performance metrics (future)
- Error tracking and reporting

---

## Layer Architecture

### Layer 1: Presentation Layer (Dashboard)
**Technology**: Streamlit  
**Purpose**: User interface for monitoring and configuration

```python
┌─────────────────────────────────────────────┐
│         STREAMLIT DASHBOARD                 │
├─────────────────────────────────────────────┤
│ Components:                                 │
│ - Authentication Module                     │
│ - Health Status Panel                       │
│ - News Feed Display (Skeleton)              │
│ - Notification Log Viewer                   │
│ - Configuration Viewer (Future)             │
└─────────────────────────────────────────────┘
```

**Responsibilities**:
- Authenticate users
- Display system health
- Show processed news (skeleton)
- View notification history
- Monitor logs (future)

**Does NOT**:
- Fetch news directly
- Process data
- Send notifications
- Store data

### Layer 2: Service/Orchestration Layer
**Technology**: Python services  
**Purpose**: Coordinate between components

```python
┌─────────────────────────────────────────────┐
│      NEWS MONITORING SERVICE                │
├─────────────────────────────────────────────┤
│ - Scheduler (fetch news at intervals)       │
│ - Article Processor (coordinate LLM calls)  │
│ - Notification Dispatcher                   │
│ - Health Monitor                            │
│ - Cache Manager                             │
└─────────────────────────────────────────────┘
```

**Responsibilities**:
- Execute monitoring loop
- Coordinate component interactions
- Manage execution flow
- Handle scheduling
- Maintain system state

### Layer 3: Business Logic Layer
**Technology**: Python classes  
**Purpose**: Core functionality

```python
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ News Aggregator  │  │  LLM Processor   │  │Notification Mgr  │
├──────────────────┤  ├──────────────────┤  ├──────────────────┤
│ - Multi-source   │  │ - Summarization  │  │ - Telegram Bot   │
│   coordination   │  │ - Classification │  │ - Error tracking │
│ - Deduplication  │  │ - Fallback logic │  │ - Rate limiting  │
│ - Filtering      │  │ - Cost tracking  │  │ - Message queue  │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

### Layer 4: Integration Layer (Abstractions)
**Technology**: Abstract base classes  
**Purpose**: Define provider contracts

```python
┌──────────────────┐  ┌──────────────────┐
│ NewsSource (ABC) │  │ LLMProvider (ABC)│
├──────────────────┤  ├──────────────────┤
│ + fetch_news()   │  │ + summarize()    │
│ + parse_response│  │ + classify()     │
│ + validate_data │  │ + get_cost()     │
│ # rate_limit()   │  │ # retry_logic()  │
└──────────────────┘  └──────────────────┘
        ▲                      ▲
        │                      │
   Implementations        Implementations
```

### Layer 5: Data Layer
**Technology**: JSON files  
**Purpose**: Persist data and state

```python
┌─────────────────────────────────────────────┐
│            DATA PERSISTENCE                 │
├─────────────────────────────────────────────┤
│ Cache:                                      │
│ - articles_cache.json                       │
│ - processed_summaries.json                  │
│ - classification_results.json               │
│                                             │
│ State:                                      │
│ - last_fetch_timestamps.json                │
│ - notification_history.json                 │
│ - error_tracking.json                       │
└─────────────────────────────────────────────┘
```

---

## Component Design

### 1. Base Abstractions

#### NewsSource (Abstract Base Class)

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Optional
from datetime import datetime

class NewsSource(ABC):
    """
    Abstract base class for all news source providers.
    
    Defines the contract that all news sources must implement.
    Provides common functionality like rate limiting and error handling.
    """
    
    def __init__(self, config: Dict):
        """
        Initialize news source with configuration.
        
        Args:
            config: Dictionary containing:
                - api_key: API authentication key
                - base_url: API endpoint URL
                - rate_limit: Max requests per minute
                - timeout: Request timeout in seconds
        """
        self.config = config
        self.name = self.__class__.__name__
        self._last_request_time = None
        self._request_count = 0
        
    @abstractmethod
    def fetch_news(self, 
                   topics: List[str], 
                   from_date: Optional[datetime] = None,
                   to_date: Optional[datetime] = None,
                   limit: int = 50) -> List[Dict]:
        """
        Fetch news articles from the source.
        
        Args:
            topics: List of topics/categories to fetch
            from_date: Start date for news (default: last 24h)
            to_date: End date for news (default: now)
            limit: Maximum number of articles to fetch
            
        Returns:
            List of standardized article dictionaries
            
        Raises:
            NewsSourceException: If fetch fails
        """
        pass
    
    @abstractmethod
    def validate_config(self) -> bool:
        """Validate that configuration is complete and correct."""
        pass
    
    def _standardize_article(self, raw_article: Dict) -> Dict:
        """
        Convert provider-specific format to standard format.
        
        Standard format:
        {
            'id': str,
            'title': str,
            'content': str,
            'source': str,
            'url': str,
            'published_at': datetime,
            'topics': List[str],
            'metadata': Dict
        }
        """
        raise NotImplementedError
    
    def _apply_rate_limit(self):
        """Ensure rate limit is respected."""
        # Implementation in base class
        pass
    
    def get_health_status(self) -> Dict:
        """Return health status of this source."""
        return {
            'name': self.name,
            'status': 'healthy',  # or 'degraded', 'down'
            'last_success': self._last_request_time,
            'request_count': self._request_count
        }
```

#### LLMProvider (Abstract Base Class)

```python
from abc import ABC, abstractmethod
from typing import List, Dict, Optional
from enum import Enum

class LLMProvider(ABC):
    """
    Abstract base class for all LLM providers.
    
    Defines the contract for LLM services.
    Provides common functionality like retry logic and cost tracking.
    """
    
    def __init__(self, config: Dict):
        """
        Initialize LLM provider with configuration.
        
        Args:
            config: Dictionary containing:
                - api_key: API authentication key
                - model: Model identifier
                - max_tokens: Maximum tokens per request
                - temperature: Sampling temperature
                - timeout: Request timeout in seconds
        """
        self.config = config
        self.name = self.__class__.__name__
        self._total_cost = 0.0
        self._request_count = 0
        
    @abstractmethod
    def summarize(self, 
                  text: str, 
                  max_length: int = 100,
                  style: str = "concise") -> str:
        """
        Generate a summary of the text.
        
        Args:
            text: Article text to summarize
            max_length: Maximum words in summary
            style: Summary style (concise, detailed, bullet)
            
        Returns:
            Summary text
            
        Raises:
            LLMProviderException: If summarization fails
        """
        pass
    
    @abstractmethod
    def classify(self, 
                 text: str, 
                 categories: List[str]) -> Dict[str, float]:
        """
        Classify text into categories.
        
        Args:
            text: Article text to classify
            categories: List of possible categories
            
        Returns:
            Dictionary mapping category to confidence score
            
        Raises:
            LLMProviderException: If classification fails
        """
        pass
    
    @abstractmethod
    def analyze_sentiment(self, text: str) -> Dict:
        """
        Analyze sentiment of the text.
        
        Args:
            text: Article text to analyze
            
        Returns:
            {
                'sentiment': 'positive' | 'negative' | 'neutral',
                'score': float,  # -1.0 to 1.0
                'confidence': float  # 0.0 to 1.0
            }
        """
        pass
    
    def get_cost_estimate(self, text: str, operation: str) -> float:
        """Estimate cost for processing this text."""
        pass
    
    def get_total_cost(self) -> float:
        """Get total cost incurred by this provider."""
        return self._total_cost
    
    def _retry_with_backoff(self, func, max_retries: int = 3):
        """Retry failed requests with exponential backoff."""
        # Implementation in base class
        pass
    
    def get_health_status(self) -> Dict:
        """Return health status of this provider."""
        return {
            'name': self.name,
            'status': 'healthy',
            'total_cost': self._total_cost,
            'request_count': self._request_count
        }
```

### 2. Service Components

#### NewsMonitorService

```python
class NewsMonitorService:
    """
    Main orchestration service that coordinates all components.
    
    Responsibilities:
    - Run monitoring loop at configured intervals
    - Coordinate news fetching from multiple sources
    - Dispatch articles for LLM processing
    - Trigger notifications based on rules
    - Manage system health
    """
    
    def __init__(self, config: Dict):
        self.config = config
        self.news_aggregator = NewsAggregator(config['news_sources'])
        self.llm_processor = LLMProcessor(config['llm_providers'])
        self.notification_manager = NotificationManager(config['notifications'])
        self.cache_manager = CacheManager(config['cache'])
        self.health_monitor = HealthMonitor()
        self.running = False
        
    def start(self):
        """Start the monitoring service."""
        pass
    
    def stop(self):
        """Stop the monitoring service gracefully."""
        pass
    
    def _monitoring_loop(self):
        """Main monitoring loop."""
        pass
    
    def _process_articles(self, articles: List[Dict]):
        """Process fetched articles."""
        pass
    
    def _check_notification_triggers(self, processed_article: Dict):
        """Check if article should trigger notification."""
        pass
```

#### CacheManager

```python
class CacheManager:
    """
    Manages JSON-based data caching to avoid reprocessing.
    
    Features:
    - Article deduplication by ID
    - Processed results caching
    - Automatic cache expiration
    - Cache size management
    """
    
    def __init__(self, config: Dict):
        self.cache_dir = Path(config['directory'])
        self.max_age_days = config.get('max_age_days', 7)
        self.max_size_mb = config.get('max_size_mb', 100)
        
    def is_article_cached(self, article_id: str) -> bool:
        """Check if article is in cache."""
        pass
    
    def get_processed_result(self, article_id: str) -> Optional[Dict]:
        """Get cached processing result."""
        pass
    
    def save_processed_result(self, article_id: str, result: Dict):
        """Save processing result to cache."""
        pass
    
    def cleanup_old_cache(self):
        """Remove expired cache entries."""
        pass
```

### 3. Notification System

#### NotificationManager

```python
class NotificationManager:
    """
    Manages all notifications with intelligent error tracking.
    
    Features:
    - Telegram bot integration
    - Error deduplication
    - Rate limiting
    - Notification history
    - Priority levels
    """
    
    def __init__(self, config: Dict):
        self.telegram_bot = TelegramBot(config['telegram'])
        self.error_tracker = ErrorTracker(config['error_tracking'])
        self.notification_history = []
        self.rate_limiter = RateLimiter(config['rate_limit'])
        
    def send_notification(self, 
                         message: str, 
                         priority: str = 'normal',
                         error_code: Optional[str] = None):
        """
        Send notification via Telegram.
        
        Args:
            message: Notification message
            priority: low, normal, high, critical
            error_code: Optional error code for deduplication
        """
        pass
    
    def send_error_notification(self, 
                               error: Exception, 
                               context: str):
        """
        Send error notification with intelligent deduplication.
        
        Only sends if:
        - Error hasn't been reported in last N hours
        - Error count threshold not exceeded
        - Priority is high enough
        """
        pass
```

#### ErrorTracker

```python
class ErrorTracker:
    """
    Tracks errors to prevent notification spam.
    
    Maintains state in JSON file:
    {
        'error_code': {
            'count': int,
            'first_seen': datetime,
            'last_seen': datetime,
            'last_notified': datetime,
            'notification_count': int
        }
    }
    """
    
    def should_notify(self, error_code: str) -> bool:
        """Determine if error should trigger notification."""
        pass
    
    def record_notification(self, error_code: str):
        """Record that notification was sent."""
        pass
    
    def reset_error(self, error_code: str):
        """Reset tracking for resolved error."""
        pass
```

---

## Data Flow

### Primary Flow: News Monitoring

```
1. FETCH
   ├─ Timer triggers NewsMonitorService
   ├─ Service calls NewsAggregator.fetch_all()
   ├─ NewsAggregator calls each NewsSource.fetch_news()
   ├─ Each source fetches from its API
   └─ Results aggregated and deduplicated

2. FILTER
   ├─ Check articles against cache (skip if processed)
   ├─ Apply topic filters
   ├─ Apply date range filters
   └─ Return new articles only

3. PROCESS
   ├─ For each new article:
   │   ├─ LLMProcessor.summarize(article.content)
   │   ├─ LLMProcessor.classify(article.content)
   │   ├─ LLMProcessor.analyze_sentiment(article.content)
   │   └─ Combine results
   ├─ Handle LLM errors with fallback
   └─ Cache processed results

4. EVALUATE
   ├─ Check notification triggers
   ├─ Apply user-defined rules
   ├─ Determine notification priority
   └─ Queue notifications

5. NOTIFY
   ├─ Check rate limits
   ├─ Format notification message
   ├─ Send via Telegram
   ├─ Log notification
   └─ Update notification history

6. PERSIST
   ├─ Save to cache
   ├─ Update state files
   └─ Rotate logs if needed
```

### Error Flow

```
1. ERROR OCCURS
   ├─ Exception caught at component level
   ├─ Logged with full context
   └─ Error code generated

2. ERROR EVALUATION
   ├─ ErrorTracker checks if should notify
   ├─ Check against notification rules:
   │   ├─ Not notified in last N hours?
   │   ├─ Count below threshold?
   │   └─ Priority high enough?
   └─ Decision: NOTIFY or SUPPRESS

3. NOTIFICATION (if approved)
   ├─ Format error message
   ├─ Include context and stack trace
   ├─ Send to Telegram
   ├─ Record notification
   └─ Update error tracker

4. RECOVERY ATTEMPT
   ├─ Execute retry logic if applicable
   ├─ Use fallback if available
   ├─ Continue with degraded functionality
   └─ Log recovery attempt
```

---

## Error Handling Strategy

### Error Categories

1. **Critical Errors** (Always notify immediately)
   - Service startup failure
   - Configuration file corruption
   - Telegram bot connection failure
   - Database/cache corruption

2. **High Priority Errors** (Notify with deduplication)
   - News source API failure
   - LLM provider API failure
   - Authentication failure
   - Rate limit exceeded

3. **Medium Priority Errors** (Notify after threshold)
   - Individual article processing failure
   - Cache write failure
   - Temporary network issues

4. **Low Priority Errors** (Log only, no notification)
   - Article parsing warnings
   - Cache miss
   - Non-critical validation failures

### Error Notification Rules

```yaml
error_notification_rules:
  critical:
    notify_immediately: true
    retry_attempts: 0
    
  high:
    notify_after_count: 3
    suppress_duration_hours: 2
    max_notifications_per_day: 10
    
  medium:
    notify_after_count: 10
    suppress_duration_hours: 6
    max_notifications_per_day: 3
    
  low:
    notify: false
    log_only: true
```

---

## Scalability Considerations

### Current Design (Personal Use)
- Single-threaded execution
- Local file-based storage
- Simple rate limiting
- Manual configuration

### Future Scalability Options

#### Option 1: Multi-Threading
- Parallel news fetching from multiple sources
- Concurrent LLM processing
- Background notification queue

#### Option 2: Database Backend
- Replace JSON with SQLite/PostgreSQL
- Better query performance
- Relational data management
- Full-text search

#### Option 3: Message Queue
- Decouple components with RabbitMQ/Redis
- Asynchronous processing
- Better failure isolation
- Horizontal scaling

#### Option 4: Containerization
- Docker containers for each component
- Orchestration with Docker Compose
- Easy deployment and scaling
- Isolated environments

### Design Decisions for Scalability

**Current Choices**:
- JSON files: Simple, no dependencies
- Single process: Easy debugging
- Synchronous: Clear flow

**Future Migration Path**:
- JSON → SQLite → PostgreSQL
- Single-threaded → Multi-threaded → Multi-process
- Local → Containerized → Distributed

---

## Configuration Management

### Configuration Files Hierarchy

```
config/
├── config.yaml              # Main configuration
├── logging_config.yaml      # Logging configuration
├── sources.yaml            # News sources configuration
├── llm_providers.yaml      # LLM providers configuration
└── notifications.yaml      # Notification rules
```

### Configuration Loading Order

1. Load `config.yaml` (main config)
2. Load specialized configs (sources, llm, notifications)
3. Override with environment variables (if set)
4. Validate all configurations
5. Initialize components with validated config

### Configuration Validation

Each configuration file has a schema that is validated at startup:
- Required fields present
- Data types correct
- Values within acceptable ranges
- API keys exist in environment

---

## Security Architecture

### API Key Management
```
Environment Variables (.env file):
├── TELEGRAM_BOT_TOKEN=xxx
├── ALPHAVANTAGE_API_KEY=xxx
├── OPENAI_API_KEY=xxx
├── GEMINI_API_KEY=xxx
└── DASHBOARD_PASSWORD=xxx
```

### Dashboard Security
- Streamlit-authenticator for password protection
- Session management
- No API keys exposed in UI
- Audit log for access (future)

### Data Security
- All data stored locally
- No external data transmission except API calls
- HTTPS for all API requests
- Sensitive data encrypted at rest (future)

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Ready for Implementation

