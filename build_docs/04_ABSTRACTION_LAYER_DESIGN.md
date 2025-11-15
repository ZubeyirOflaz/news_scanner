# Abstraction Layer Design

## Overview

The abstraction layer is the foundation of the system's extensibility. It defines clear contracts that all implementations must follow, enabling easy addition of new news sources and LLM providers without modifying existing code.

## Design Principles

### 1. Contract-Based Programming
- Base classes define what operations are required
- Implementations promise to fulfill these contracts
- Type hints ensure compile-time checking

### 2. Dependency Inversion
- High-level modules depend on abstractions, not implementations
- Services use interfaces, not concrete classes
- Easy to swap implementations

### 3. Open/Closed Principle
- Open for extension (add new providers)
- Closed for modification (don't change base classes)

### 4. Single Responsibility
- Each provider handles one source/service
- Base classes provide shared functionality
- Clear separation of concerns

---

## NewsSource Abstract Base Class

### Complete Implementation

```python
"""
src/core/news_source.py

Abstract base class for all news source providers.
"""

from abc import ABC, abstractmethod
from typing import List, Dict, Optional, Any
from datetime import datetime, timedelta
from dataclasses import dataclass
import time
import logging

logger = logging.getLogger(__name__)


@dataclass
class Article:
    """Standardized article data structure."""
    id: str
    title: str
    content: str
    source: str
    url: str
    published_at: datetime
    topics: List[str]
    author: Optional[str] = None
    image_url: Optional[str] = None
    metadata: Dict[str, Any] = None
    
    def to_dict(self) -> Dict:
        """Convert to dictionary for caching."""
        return {
            'id': self.id,
            'title': self.title,
            'content': self.content,
            'source': self.source,
            'url': self.url,
            'published_at': self.published_at.isoformat(),
            'topics': self.topics,
            'author': self.author,
            'image_url': self.image_url,
            'metadata': self.metadata or {}
        }
    
    @classmethod
    def from_dict(cls, data: Dict) -> 'Article':
        """Create from dictionary (e.g., from cache)."""
        data['published_at'] = datetime.fromisoformat(data['published_at'])
        return cls(**data)


class NewsSourceException(Exception):
    """Base exception for news source errors."""
    pass


class RateLimitException(NewsSourceException):
    """Raised when rate limit is exceeded."""
    pass


class NewsSource(ABC):
    """
    Abstract base class for all news source providers.
    
    All news source implementations must inherit from this class
    and implement the abstract methods.
    
    Features provided by base class:
    - Rate limiting
    - Request tracking
    - Health monitoring
    - Configuration validation
    - Common error handling
    
    Usage:
        class AlphaVantageSource(NewsSource):
            def fetch_news(self, topics, from_date, to_date, limit):
                # Implementation
                pass
            
            def validate_config(self):
                # Validation
                pass
    """
    
    def __init__(self, config: Dict):
        """
        Initialize news source with configuration.
        
        Args:
            config: Dictionary containing:
                - api_key: API authentication key
                - base_url: API endpoint URL
                - rate_limit_per_minute: Max requests per minute
                - timeout_seconds: Request timeout
                - retry_attempts: Number of retry attempts
                - retry_delay_seconds: Delay between retries
        """
        self.config = config
        self.name = self.__class__.__name__
        self.logger = logging.getLogger(f"src.news_sources.{self.name}")
        
        # Rate limiting
        self._rate_limit_per_minute = config.get('rate_limit_per_minute', 60)
        self._request_times: List[float] = []
        
        # Request tracking
        self._total_requests = 0
        self._successful_requests = 0
        self._failed_requests = 0
        self._last_request_time: Optional[datetime] = None
        self._last_error: Optional[str] = None
        
        # Validate configuration
        if not self.validate_config():
            raise ValueError(f"Invalid configuration for {self.name}")
        
        self.logger.info(f"{self.name} initialized successfully")
    
    @abstractmethod
    def fetch_news(self, 
                   topics: List[str], 
                   from_date: Optional[datetime] = None,
                   to_date: Optional[datetime] = None,
                   limit: int = 50) -> List[Article]:
        """
        Fetch news articles from the source.
        
        Args:
            topics: List of topics/categories to fetch (e.g., ['politics', 'finance'])
            from_date: Start date for news (default: last 24 hours)
            to_date: End date for news (default: now)
            limit: Maximum number of articles to fetch
            
        Returns:
            List of Article objects in standardized format
            
        Raises:
            NewsSourceException: If fetch fails after retries
            RateLimitException: If rate limit is exceeded
            
        Example:
            articles = source.fetch_news(
                topics=['economics', 'finance'],
                from_date=datetime.now() - timedelta(days=1),
                limit=20
            )
        """
        pass
    
    @abstractmethod
    def validate_config(self) -> bool:
        """
        Validate that configuration is complete and correct.
        
        Should check:
        - Required fields present
        - API key format valid
        - URLs accessible
        - Rate limits reasonable
        
        Returns:
            True if configuration is valid
            
        Raises:
            ValueError: If configuration is invalid
        """
        pass
    
    @abstractmethod
    def _parse_response(self, raw_response: Dict) -> List[Article]:
        """
        Convert provider-specific response to standardized Article objects.
        
        This method handles the provider-specific data format and
        converts it to our standard Article format.
        
        Args:
            raw_response: Raw API response from the provider
            
        Returns:
            List of Article objects
            
        Raises:
            NewsSourceException: If parsing fails
        """
        pass
    
    def _apply_rate_limit(self):
        """
        Ensure rate limit is respected.
        
        Tracks request times and delays if necessary to stay
        within configured rate limit.
        
        Raises:
            RateLimitException: If rate limit would be exceeded
        """
        current_time = time.time()
        
        # Remove request times older than 1 minute
        self._request_times = [
            t for t in self._request_times 
            if current_time - t < 60
        ]
        
        # Check if we're at the limit
        if len(self._request_times) >= self._rate_limit_per_minute:
            oldest_request = self._request_times[0]
            wait_time = 60 - (current_time - oldest_request)
            
            if wait_time > 0:
                self.logger.warning(
                    f"Rate limit reached. Waiting {wait_time:.2f} seconds"
                )
                time.sleep(wait_time)
        
        # Record this request
        self._request_times.append(current_time)
    
    def _make_request_with_retry(self, 
                                  request_func, 
                                  *args, 
                                  **kwargs) -> Any:
        """
        Execute request with retry logic.
        
        Args:
            request_func: Function to call for the request
            *args, **kwargs: Arguments to pass to request_func
            
        Returns:
            Response from request_func
            
        Raises:
            NewsSourceException: If all retries fail
        """
        retry_attempts = self.config.get('retry_attempts', 3)
        retry_delay = self.config.get('retry_delay_seconds', 5)
        
        for attempt in range(retry_attempts):
            try:
                self._apply_rate_limit()
                self._total_requests += 1
                self._last_request_time = datetime.now()
                
                response = request_func(*args, **kwargs)
                
                self._successful_requests += 1
                self._last_error = None
                
                return response
                
            except Exception as e:
                self._failed_requests += 1
                self._last_error = str(e)
                
                self.logger.warning(
                    f"Request failed (attempt {attempt + 1}/{retry_attempts}): {e}"
                )
                
                if attempt < retry_attempts - 1:
                    time.sleep(retry_delay * (attempt + 1))  # Exponential backoff
                else:
                    raise NewsSourceException(
                        f"Failed after {retry_attempts} attempts: {e}"
                    )
    
    def get_health_status(self) -> Dict:
        """
        Return health status of this source.
        
        Returns:
            Dictionary with health metrics:
            {
                'name': str,
                'status': 'healthy' | 'degraded' | 'down',
                'total_requests': int,
                'successful_requests': int,
                'failed_requests': int,
                'success_rate': float,
                'last_request': datetime,
                'last_error': str
            }
        """
        if self._total_requests == 0:
            status = 'healthy'
            success_rate = 1.0
        else:
            success_rate = self._successful_requests / self._total_requests
            
            if success_rate >= 0.9:
                status = 'healthy'
            elif success_rate >= 0.5:
                status = 'degraded'
            else:
                status = 'down'
        
        return {
            'name': self.name,
            'status': status,
            'total_requests': self._total_requests,
            'successful_requests': self._successful_requests,
            'failed_requests': self._failed_requests,
            'success_rate': success_rate,
            'last_request': self._last_request_time,
            'last_error': self._last_error
        }
    
    def __repr__(self) -> str:
        return f"{self.name}(status={self.get_health_status()['status']})"
```

---

## LLMProvider Abstract Base Class

### Complete Implementation

```python
"""
src/core/llm_provider.py

Abstract base class for all LLM providers.
"""

from abc import ABC, abstractmethod
from typing import List, Dict, Optional, Any
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
import time
import logging

logger = logging.getLogger(__name__)


class Sentiment(Enum):
    """Sentiment categories."""
    POSITIVE = "positive"
    NEGATIVE = "negative"
    NEUTRAL = "neutral"


@dataclass
class ProcessedResult:
    """Standardized LLM processing result."""
    article_id: str
    summary: str
    classification: Dict[str, float]  # category -> confidence
    sentiment: Sentiment
    sentiment_score: float  # -1.0 to 1.0
    sentiment_confidence: float  # 0.0 to 1.0
    processed_at: datetime
    provider: str
    cost: float
    tokens_used: Dict[str, int]  # input/output tokens
    metadata: Dict[str, Any] = None
    
    def to_dict(self) -> Dict:
        """Convert to dictionary for caching."""
        return {
            'article_id': self.article_id,
            'summary': self.summary,
            'classification': self.classification,
            'sentiment': self.sentiment.value,
            'sentiment_score': self.sentiment_score,
            'sentiment_confidence': self.sentiment_confidence,
            'processed_at': self.processed_at.isoformat(),
            'provider': self.provider,
            'cost': self.cost,
            'tokens_used': self.tokens_used,
            'metadata': self.metadata or {}
        }
    
    @classmethod
    def from_dict(cls, data: Dict) -> 'ProcessedResult':
        """Create from dictionary (e.g., from cache)."""
        data['sentiment'] = Sentiment(data['sentiment'])
        data['processed_at'] = datetime.fromisoformat(data['processed_at'])
        return cls(**data)


class LLMProviderException(Exception):
    """Base exception for LLM provider errors."""
    pass


class LLMProvider(ABC):
    """
    Abstract base class for all LLM providers.
    
    All LLM provider implementations must inherit from this class
    and implement the abstract methods.
    
    Features provided by base class:
    - Retry logic with exponential backoff
    - Cost tracking
    - Request tracking
    - Health monitoring
    - Configuration validation
    
    Usage:
        class OpenAIProvider(LLMProvider):
            def summarize(self, text, max_length, style):
                # Implementation
                pass
            
            def classify(self, text, categories):
                # Implementation
                pass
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
                - timeout_seconds: Request timeout
                - retry_attempts: Number of retry attempts
                - cost_per_1m_input_tokens: Cost per million input tokens
                - cost_per_1m_output_tokens: Cost per million output tokens
        """
        self.config = config
        self.name = self.__class__.__name__
        self.logger = logging.getLogger(f"src.llm_providers.{self.name}")
        
        # Cost tracking
        self._total_cost = 0.0
        self._total_input_tokens = 0
        self._total_output_tokens = 0
        
        # Request tracking
        self._total_requests = 0
        self._successful_requests = 0
        self._failed_requests = 0
        self._last_request_time: Optional[datetime] = None
        self._last_error: Optional[str] = None
        
        # Validate configuration
        if not self.validate_config():
            raise ValueError(f"Invalid configuration for {self.name}")
        
        self.logger.info(f"{self.name} initialized successfully")
    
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
            style: Summary style (concise, detailed, bullet_points)
            
        Returns:
            Summary text
            
        Raises:
            LLMProviderException: If summarization fails
            
        Example:
            summary = provider.summarize(
                article.content,
                max_length=50,
                style="concise"
            )
        """
        pass
    
    @abstractmethod
    def classify(self, 
                 text: str, 
                 categories: List[str]) -> Dict[str, float]:
        """
        Classify text into categories with confidence scores.
        
        Args:
            text: Article text to classify
            categories: List of possible categories
            
        Returns:
            Dictionary mapping category to confidence score (0.0-1.0)
            
        Raises:
            LLMProviderException: If classification fails
            
        Example:
            classification = provider.classify(
                article.content,
                categories=['politics', 'economics', 'finance']
            )
            # Returns: {'politics': 0.1, 'economics': 0.7, 'finance': 0.2}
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
                'sentiment': Sentiment,
                'score': float,  # -1.0 (negative) to 1.0 (positive)
                'confidence': float  # 0.0 to 1.0
            }
            
        Raises:
            LLMProviderException: If analysis fails
            
        Example:
            sentiment = provider.analyze_sentiment(article.content)
            # Returns: {
            #     'sentiment': Sentiment.POSITIVE,
            #     'score': 0.75,
            #     'confidence': 0.9
            # }
        """
        pass
    
    @abstractmethod
    def validate_config(self) -> bool:
        """
        Validate that configuration is complete and correct.
        
        Returns:
            True if configuration is valid
            
        Raises:
            ValueError: If configuration is invalid
        """
        pass
    
    def process_article(self, 
                       article_id: str,
                       text: str, 
                       categories: List[str]) -> ProcessedResult:
        """
        Complete processing pipeline for an article.
        
        Performs summarization, classification, and sentiment analysis
        in a single call. This is the main method services should use.
        
        Args:
            article_id: Unique article identifier
            text: Article text to process
            categories: Categories for classification
            
        Returns:
            ProcessedResult object with all analysis
            
        Raises:
            LLMProviderException: If processing fails
        """
        start_time = time.time()
        
        try:
            # Perform all analyses
            summary = self.summarize(text)
            classification = self.classify(text, categories)
            sentiment_data = self.analyze_sentiment(text)
            
            # Calculate cost (implemented by subclass)
            tokens_used = self._get_tokens_used()
            cost = self._calculate_cost(tokens_used)
            
            result = ProcessedResult(
                article_id=article_id,
                summary=summary,
                classification=classification,
                sentiment=sentiment_data['sentiment'],
                sentiment_score=sentiment_data['score'],
                sentiment_confidence=sentiment_data['confidence'],
                processed_at=datetime.now(),
                provider=self.name,
                cost=cost,
                tokens_used=tokens_used
            )
            
            # Update tracking
            self._total_cost += cost
            self._total_input_tokens += tokens_used['input']
            self._total_output_tokens += tokens_used['output']
            
            processing_time = time.time() - start_time
            self.logger.info(
                f"Processed article {article_id} in {processing_time:.2f}s "
                f"(cost: ${cost:.4f})"
            )
            
            return result
            
        except Exception as e:
            self.logger.error(f"Failed to process article {article_id}: {e}")
            raise LLMProviderException(f"Processing failed: {e}")
    
    def _retry_with_backoff(self, func, *args, max_retries: int = 3, **kwargs):
        """
        Retry failed requests with exponential backoff.
        
        Args:
            func: Function to retry
            *args, **kwargs: Arguments for func
            max_retries: Maximum retry attempts
            
        Returns:
            Result from func
            
        Raises:
            LLMProviderException: If all retries fail
        """
        retry_delay = self.config.get('retry_delay_seconds', 2)
        
        for attempt in range(max_retries):
            try:
                self._total_requests += 1
                self._last_request_time = datetime.now()
                
                result = func(*args, **kwargs)
                
                self._successful_requests += 1
                self._last_error = None
                
                return result
                
            except Exception as e:
                self._failed_requests += 1
                self._last_error = str(e)
                
                self.logger.warning(
                    f"Request failed (attempt {attempt + 1}/{max_retries}): {e}"
                )
                
                if attempt < max_retries - 1:
                    wait_time = retry_delay * (2 ** attempt)  # Exponential backoff
                    time.sleep(wait_time)
                else:
                    raise LLMProviderException(
                        f"Failed after {max_retries} attempts: {e}"
                    )
    
    @abstractmethod
    def _get_tokens_used(self) -> Dict[str, int]:
        """Get tokens used in last request."""
        pass
    
    def _calculate_cost(self, tokens: Dict[str, int]) -> float:
        """Calculate cost based on tokens used."""
        input_cost_per_token = self.config.get('cost_per_1m_input_tokens', 0) / 1_000_000
        output_cost_per_token = self.config.get('cost_per_1m_output_tokens', 0) / 1_000_000
        
        return (
            tokens['input'] * input_cost_per_token +
            tokens['output'] * output_cost_per_token
        )
    
    def get_total_cost(self) -> float:
        """Get total cost incurred by this provider."""
        return self._total_cost
    
    def get_health_status(self) -> Dict:
        """
        Return health status of this provider.
        
        Returns:
            Dictionary with health metrics
        """
        if self._total_requests == 0:
            status = 'healthy'
            success_rate = 1.0
        else:
            success_rate = self._successful_requests / self._total_requests
            
            if success_rate >= 0.9:
                status = 'healthy'
            elif success_rate >= 0.5:
                status = 'degraded'
            else:
                status = 'down'
        
        return {
            'name': self.name,
            'status': status,
            'total_requests': self._total_requests,
            'successful_requests': self._successful_requests,
            'failed_requests': self._failed_requests,
            'success_rate': success_rate,
            'total_cost': self._total_cost,
            'total_input_tokens': self._total_input_tokens,
            'total_output_tokens': self._total_output_tokens,
            'last_request': self._last_request_time,
            'last_error': self._last_error
        }
    
    def __repr__(self) -> str:
        return f"{self.name}(status={self.get_health_status()['status']}, cost=${self._total_cost:.2f})"
```

---

## Usage Examples

### Implementing a News Source

```python
"""
src/news_sources/alphavantage_source.py

Example implementation of NewsSource for Alpha Vantage.
"""

from src.core.news_source import NewsSource, Article, NewsSourceException
import requests
import os
from typing import List, Dict, Optional
from datetime import datetime

class AlphaVantageSource(NewsSource):
    """Alpha Vantage news source implementation."""
    
    def validate_config(self) -> bool:
        """Validate Alpha Vantage configuration."""
        required_fields = ['api_key_env', 'base_url']
        
        for field in required_fields:
            if field not in self.config:
                raise ValueError(f"Missing required field: {field}")
        
        # Check API key exists in environment
        api_key = os.getenv(self.config['api_key_env'])
        if not api_key:
            raise ValueError(
                f"API key not found in environment: {self.config['api_key_env']}"
            )
        
        return True
    
    def fetch_news(self, 
                   topics: List[str],
                   from_date: Optional[datetime] = None,
                   to_date: Optional[datetime] = None,
                   limit: int = 50) -> List[Article]:
        """Fetch news from Alpha Vantage."""
        
        def make_request():
            api_key = os.getenv(self.config['api_key_env'])
            url = self.config['base_url']
            
            params = {
                'function': 'NEWS_SENTIMENT',
                'apikey': api_key,
                'topics': ','.join(topics),
                'limit': limit
            }
            
            response = requests.get(
                url,
                params=params,
                timeout=self.config.get('timeout_seconds', 30)
            )
            response.raise_for_status()
            return response.json()
        
        # Use retry logic from base class
        raw_response = self._make_request_with_retry(make_request)
        
        # Parse response using abstract method
        articles = self._parse_response(raw_response)
        
        self.logger.info(f"Fetched {len(articles)} articles from Alpha Vantage")
        return articles
    
    def _parse_response(self, raw_response: Dict) -> List[Article]:
        """Parse Alpha Vantage response format."""
        articles = []
        
        for item in raw_response.get('feed', []):
            try:
                article = Article(
                    id=f"av_{item['url'].split('/')[-1]}",
                    title=item['title'],
                    content=item.get('summary', ''),
                    source='AlphaVantage',
                    url=item['url'],
                    published_at=datetime.strptime(
                        item['time_published'],
                        '%Y%m%dT%H%M%S'
                    ),
                    topics=item.get('topics', []),
                    author=item.get('authors', [None])[0],
                    image_url=item.get('banner_image'),
                    metadata={
                        'sentiment_score': item.get('overall_sentiment_score'),
                        'sentiment_label': item.get('overall_sentiment_label')
                    }
                )
                articles.append(article)
            except Exception as e:
                self.logger.warning(f"Failed to parse article: {e}")
                continue
        
        return articles
```

### Implementing an LLM Provider

```python
"""
src/llm_providers/openai_provider.py

Example implementation of LLMProvider for OpenAI.
"""

from src.core.llm_provider import LLMProvider, Sentiment, LLMProviderException
from openai import OpenAI
import os
from typing import List, Dict

class OpenAIProvider(LLMProvider):
    """OpenAI LLM provider implementation."""
    
    def __init__(self, config: Dict):
        super().__init__(config)
        api_key = os.getenv(config['api_key_env'])
        self.client = OpenAI(api_key=api_key)
        self._last_tokens_used = {'input': 0, 'output': 0}
    
    def validate_config(self) -> bool:
        """Validate OpenAI configuration."""
        required_fields = ['api_key_env', 'model']
        
        for field in required_fields:
            if field not in self.config:
                raise ValueError(f"Missing required field: {field}")
        
        api_key = os.getenv(self.config['api_key_env'])
        if not api_key:
            raise ValueError(
                f"API key not found: {self.config['api_key_env']}"
            )
        
        return True
    
    def summarize(self, text: str, max_length: int = 100, style: str = "concise") -> str:
        """Summarize text using OpenAI."""
        
        def make_request():
            response = self.client.chat.completions.create(
                model=self.config['model'],
                messages=[
                    {"role": "system", "content": f"Summarize the following text in a {style} style, maximum {max_length} words."},
                    {"role": "user", "content": text}
                ],
                temperature=self.config.get('temperature', 0.3),
                max_tokens=self.config.get('max_tokens', 200)
            )
            
            self._last_tokens_used = {
                'input': response.usage.prompt_tokens,
                'output': response.usage.completion_tokens
            }
            
            return response.choices[0].message.content
        
        return self._retry_with_backoff(make_request)
    
    def classify(self, text: str, categories: List[str]) -> Dict[str, float]:
        """Classify text using OpenAI."""
        
        def make_request():
            prompt = f"Classify this text into these categories: {', '.join(categories)}. Return JSON with category names as keys and confidence scores (0.0-1.0) as values."
            
            response = self.client.chat.completions.create(
                model=self.config['model'],
                messages=[
                    {"role": "system", "content": "You are a text classifier. Return only JSON."},
                    {"role": "user", "content": f"{prompt}\n\nText: {text}"}
                ],
                temperature=0.0,
                max_tokens=100
            )
            
            self._last_tokens_used = {
                'input': response.usage.prompt_tokens,
                'output': response.usage.completion_tokens
            }
            
            # Parse JSON response
            import json
            return json.loads(response.choices[0].message.content)
        
        return self._retry_with_backoff(make_request)
    
    def analyze_sentiment(self, text: str) -> Dict:
        """Analyze sentiment using OpenAI."""
        
        def make_request():
            response = self.client.chat.completions.create(
                model=self.config['model'],
                messages=[
                    {"role": "system", "content": "Analyze sentiment. Return JSON with: sentiment (positive/negative/neutral), score (-1.0 to 1.0), confidence (0.0 to 1.0)"},
                    {"role": "user", "content": text}
                ],
                temperature=0.0,
                max_tokens=50
            )
            
            self._last_tokens_used = {
                'input': response.usage.prompt_tokens,
                'output': response.usage.completion_tokens
            }
            
            import json
            result = json.loads(response.choices[0].message.content)
            result['sentiment'] = Sentiment(result['sentiment'])
            return result
        
        return self._retry_with_backoff(make_request)
    
    def _get_tokens_used(self) -> Dict[str, int]:
        """Get tokens from last request."""
        return self._last_tokens_used
```

---

## Integration with Services

### Using Abstract Classes in Services

```python
"""
src/services/news_aggregator.py

Service that uses multiple NewsSource implementations.
"""

from typing import List, Dict
from src.core.news_source import NewsSource, Article
import logging

class NewsAggregator:
    """Aggregates news from multiple sources."""
    
    def __init__(self, sources: List[NewsSource]):
        self.sources = sources
        self.logger = logging.getLogger("src.services.NewsAggregator")
    
    def fetch_all(self, topics: List[str], limit: int = 50) -> List[Article]:
        """Fetch from all sources and deduplicate."""
        all_articles = []
        
        for source in self.sources:
            try:
                articles = source.fetch_news(topics, limit=limit)
                all_articles.extend(articles)
                self.logger.info(f"Fetched {len(articles)} from {source.name}")
            except Exception as e:
                self.logger.error(f"Failed to fetch from {source.name}: {e}")
                continue
        
        # Deduplicate by URL
        unique_articles = {article.url: article for article in all_articles}
        
        return list(unique_articles.values())
```

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Ready for Implementation

