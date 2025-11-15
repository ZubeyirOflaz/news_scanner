# Component Specifications

## Overview

This document provides detailed specifications for implementing each component of the system. It includes file structure, class definitions, methods, and integration points.

## Table of Contents
1. [Notification System](#notification-system)
2. [Dashboard Components](#dashboard-components)
3. [Service Layer](#service-layer)
4. [Data Management](#data-management)
5. [Utility Modules](#utility-modules)

---

## Notification System

### File: `src/notifications/telegram_bot.py`

```python
"""
Telegram bot implementation for sending notifications.
"""

import os
import requests
from typing import Optional, Dict
from datetime import datetime
import logging

logger = logging.getLogger(__name__)


class TelegramBot:
    """
    Telegram bot for sending notifications.
    
    Features:
    - Send text messages
    - Send messages with formatting (HTML/Markdown)
    - Send messages with images
    - Handle errors gracefully
    """
    
    def __init__(self, config: Dict):
        """
        Initialize Telegram bot.
        
        Args:
            config: Configuration dictionary with:
                - bot_token_env: Environment variable for bot token
                - chat_id_env: Environment variable for chat ID
                - base_url: Telegram API base URL
                - timeout_seconds: Request timeout
                - parse_mode: 'HTML' or 'Markdown'
        """
        self.config = config
        self.bot_token = os.getenv(config['bot_token_env'])
        self.chat_id = os.getenv(config['chat_id_env'])
        self.base_url = config.get('base_url', 'https://api.telegram.org')
        self.timeout = config.get('timeout_seconds', 10)
        self.parse_mode = config.get('parse_mode', 'HTML')
        
        if not self.bot_token or not self.chat_id:
            raise ValueError("Telegram bot token and chat ID must be set")
        
        logger.info("TelegramBot initialized successfully")
    
    def send_message(self, 
                    message: str, 
                    priority: str = 'normal',
                    parse_mode: Optional[str] = None) -> bool:
        """
        Send a text message via Telegram.
        
        Args:
            message: Message text
            priority: Priority level (for formatting)
            parse_mode: Override default parse mode
            
        Returns:
            True if sent successfully, False otherwise
        """
        try:
            # Add priority emoji
            emoji = self._get_priority_emoji(priority)
            formatted_message = f"{emoji} {message}"
            
            url = f"{self.base_url}/bot{self.bot_token}/sendMessage"
            payload = {
                'chat_id': self.chat_id,
                'text': formatted_message,
                'parse_mode': parse_mode or self.parse_mode
            }
            
            response = requests.post(
                url,
                json=payload,
                timeout=self.timeout
            )
            response.raise_for_status()
            
            logger.info(f"Message sent successfully (priority: {priority})")
            return True
            
        except Exception as e:
            logger.error(f"Failed to send message: {e}")
            return False
    
    def send_error_notification(self, 
                               error_message: str,
                               context: str,
                               stacktrace: Optional[str] = None) -> bool:
        """
        Send formatted error notification.
        
        Args:
            error_message: Error description
            context: Context where error occurred
            stacktrace: Optional stacktrace
            
        Returns:
            True if sent successfully
        """
        formatted_message = f"""
🚨 <b>Error Occurred</b>

<b>Context:</b> {context}
<b>Error:</b> {error_message}
<b>Time:</b> {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}
"""
        
        if stacktrace:
            formatted_message += f"\n<b>Stacktrace:</b>\n<pre>{stacktrace[:500]}</pre>"
        
        return self.send_message(formatted_message, priority='critical')
    
    def _get_priority_emoji(self, priority: str) -> str:
        """Get emoji for priority level."""
        emojis = {
            'low': 'ℹ️',
            'normal': '📢',
            'high': '⚠️',
            'critical': '🚨'
        }
        return emojis.get(priority, '📢')
    
    def test_connection(self) -> bool:
        """Test if bot can connect to Telegram."""
        try:
            url = f"{self.base_url}/bot{self.bot_token}/getMe"
            response = requests.get(url, timeout=self.timeout)
            response.raise_for_status()
            logger.info("Telegram bot connection test successful")
            return True
        except Exception as e:
            logger.error(f"Telegram bot connection test failed: {e}")
            return False
```

### File: `src/notifications/error_tracker.py`

```python
"""
Error tracking to prevent notification spam.
"""

import json
from datetime import datetime, timedelta
from pathlib import Path
from typing import Dict, Optional
import logging

logger = logging.getLogger(__name__)


class ErrorTracker:
    """
    Track errors to intelligently manage notifications.
    
    Features:
    - Track error occurrence counts
    - Track last notification time
    - Determine if error should trigger notification
    - Persist state to JSON file
    """
    
    def __init__(self, config: Dict):
        """
        Initialize error tracker.
        
        Args:
            config: Configuration with:
                - state_file: Path to state file
                - reset_interval_days: Days before resetting counts
                - max_error_types: Max error types to track
        """
        self.state_file = Path(config['state_file'])
        self.reset_interval = timedelta(days=config.get('reset_interval_days', 7))
        self.max_error_types = config.get('max_error_types', 100)
        self.notification_rules = config.get('rules', {})
        
        self.state: Dict[str, Dict] = self._load_state()
        logger.info("ErrorTracker initialized")
    
    def should_notify(self, 
                     error_code: str,
                     priority: str = 'medium') -> bool:
        """
        Determine if error should trigger notification.
        
        Args:
            error_code: Unique error identifier
            priority: Error priority level
            
        Returns:
            True if notification should be sent
        """
        # Critical errors always notify
        if priority == 'critical':
            return True
        
        # Get error state
        error_state = self.state.get(error_code, {
            'count': 0,
            'first_seen': datetime.now().isoformat(),
            'last_seen': datetime.now().isoformat(),
            'last_notified': None,
            'notification_count': 0
        })
        
        # Update error state
        error_state['count'] += 1
        error_state['last_seen'] = datetime.now().isoformat()
        
        # Get notification rules for this priority
        rules = self.notification_rules.get(priority, {})
        
        # Check if we should notify based on rules
        should_notify = self._evaluate_rules(error_state, rules)
        
        # Update state
        self.state[error_code] = error_state
        self._save_state()
        
        return should_notify
    
    def record_notification(self, error_code: str):
        """Record that notification was sent for this error."""
        if error_code in self.state:
            self.state[error_code]['last_notified'] = datetime.now().isoformat()
            self.state[error_code]['notification_count'] += 1
            self._save_state()
    
    def reset_error(self, error_code: str):
        """Reset tracking for resolved error."""
        if error_code in self.state:
            del self.state[error_code]
            self._save_state()
            logger.info(f"Reset tracking for error: {error_code}")
    
    def _evaluate_rules(self, error_state: Dict, rules: Dict) -> bool:
        """Evaluate if error should notify based on rules."""
        # Check count threshold
        notify_after_count = rules.get('notify_after_count', 1)
        if error_state['count'] < notify_after_count:
            return False
        
        # Check suppression duration
        if error_state['last_notified']:
            last_notified = datetime.fromisoformat(error_state['last_notified'])
            suppress_hours = rules.get('suppress_duration_hours', 24)
            if datetime.now() - last_notified < timedelta(hours=suppress_hours):
                return False
        
        # Check daily notification limit
        max_per_day = rules.get('max_notifications_per_day', 10)
        if error_state['notification_count'] >= max_per_day:
            return False
        
        return True
    
    def _load_state(self) -> Dict:
        """Load state from file."""
        if self.state_file.exists():
            try:
                with open(self.state_file, 'r') as f:
                    return json.load(f)
            except Exception as e:
                logger.error(f"Failed to load error tracker state: {e}")
                return {}
        return {}
    
    def _save_state(self):
        """Save state to file."""
        try:
            self.state_file.parent.mkdir(parents=True, exist_ok=True)
            with open(self.state_file, 'w') as f:
                json.dump(self.state, f, indent=2)
        except Exception as e:
            logger.error(f"Failed to save error tracker state: {e}")
    
    def cleanup_old_errors(self):
        """Remove old error entries."""
        cutoff = datetime.now() - self.reset_interval
        
        to_remove = []
        for error_code, error_state in self.state.items():
            last_seen = datetime.fromisoformat(error_state['last_seen'])
            if last_seen < cutoff:
                to_remove.append(error_code)
        
        for error_code in to_remove:
            del self.state[error_code]
        
        if to_remove:
            self._save_state()
            logger.info(f"Cleaned up {len(to_remove)} old error entries")
```

### File: `src/notifications/notification_manager.py`

```python
"""
High-level notification management.
"""

from typing import Optional
from datetime import datetime, timedelta
import logging
from .telegram_bot import TelegramBot
from .error_tracker import ErrorTracker
from .rate_limiter import RateLimiter

logger = logging.getLogger(__name__)


class NotificationManager:
    """
    Manages all notification sending with intelligent rate limiting
    and error tracking.
    """
    
    def __init__(self, config: dict):
        self.telegram_bot = TelegramBot(config['telegram'])
        self.error_tracker = ErrorTracker(config['error_tracking'])
        self.rate_limiter = RateLimiter(config['rate_limiting'])
        
        self.notification_history = []
        logger.info("NotificationManager initialized")
    
    def send_notification(self,
                         message: str,
                         priority: str = 'normal',
                         error_code: Optional[str] = None) -> bool:
        """
        Send notification with rate limiting and tracking.
        
        Args:
            message: Notification message
            priority: Priority level
            error_code: Optional error code for error notifications
            
        Returns:
            True if sent successfully
        """
        # Check rate limit
        if not self.rate_limiter.can_send():
            logger.warning("Rate limit reached, skipping notification")
            return False
        
        # For error notifications, check if should notify
        if error_code:
            if not self.error_tracker.should_notify(error_code, priority):
                logger.info(f"Skipping duplicate error notification: {error_code}")
                return False
        
        # Send notification
        success = self.telegram_bot.send_message(message, priority)
        
        if success:
            # Record in rate limiter
            self.rate_limiter.record_sent()
            
            # Record error notification
            if error_code:
                self.error_tracker.record_notification(error_code)
            
            # Add to history
            self.notification_history.append({
                'timestamp': datetime.now(),
                'message': message[:100],  # Truncate for history
                'priority': priority,
                'error_code': error_code
            })
        
        return success
    
    def send_error_notification(self,
                               error: Exception,
                               context: str,
                               priority: str = 'high') -> bool:
        """
        Send error notification with automatic error code generation.
        
        Args:
            error: Exception object
            context: Context where error occurred
            priority: Error priority
            
        Returns:
            True if sent successfully
        """
        error_code = f"{context}:{type(error).__name__}"
        error_message = str(error)
        
        # Check if should notify
        if not self.error_tracker.should_notify(error_code, priority):
            return False
        
        # Send notification
        success = self.telegram_bot.send_error_notification(
            error_message,
            context,
            stacktrace=None  # Add if needed
        )
        
        if success:
            self.error_tracker.record_notification(error_code)
        
        return success
    
    def get_notification_stats(self) -> dict:
        """Get notification statistics."""
        return {
            'total_sent': len(self.notification_history),
            'last_sent': self.notification_history[-1]['timestamp'] if self.notification_history else None,
            'rate_limit_status': self.rate_limiter.get_status()
        }
```

### File: `src/notifications/rate_limiter.py`

```python
"""
Rate limiting for notifications.
"""

from datetime import datetime, timedelta
from typing import List
import logging

logger = logging.getLogger(__name__)


class RateLimiter:
    """Simple rate limiter for notifications."""
    
    def __init__(self, config: dict):
        self.max_per_hour = config.get('max_notifications_per_hour', 20)
        self.max_per_day = config.get('max_notifications_per_day', 100)
        self.cooldown_seconds = config.get('cooldown_between_notifications_seconds', 60)
        
        self.sent_times: List[datetime] = []
        logger.info("RateLimiter initialized")
    
    def can_send(self) -> bool:
        """Check if a notification can be sent now."""
        now = datetime.now()
        
        # Clean old entries
        self._cleanup_old_entries()
        
        # Check cooldown
        if self.sent_times:
            last_sent = self.sent_times[-1]
            if (now - last_sent).total_seconds() < self.cooldown_seconds:
                return False
        
        # Check hourly limit
        hour_ago = now - timedelta(hours=1)
        hourly_count = sum(1 for t in self.sent_times if t > hour_ago)
        if hourly_count >= self.max_per_hour:
            return False
        
        # Check daily limit
        day_ago = now - timedelta(days=1)
        daily_count = sum(1 for t in self.sent_times if t > day_ago)
        if daily_count >= self.max_per_day:
            return False
        
        return True
    
    def record_sent(self):
        """Record that a notification was sent."""
        self.sent_times.append(datetime.now())
    
    def _cleanup_old_entries(self):
        """Remove entries older than 24 hours."""
        cutoff = datetime.now() - timedelta(days=1)
        self.sent_times = [t for t in self.sent_times if t > cutoff]
    
    def get_status(self) -> dict:
        """Get current rate limit status."""
        now = datetime.now()
        hour_ago = now - timedelta(hours=1)
        day_ago = now - timedelta(days=1)
        
        hourly_count = sum(1 for t in self.sent_times if t > hour_ago)
        daily_count = sum(1 for t in self.sent_times if t > day_ago)
        
        return {
            'hourly_count': hourly_count,
            'hourly_limit': self.max_per_hour,
            'daily_count': daily_count,
            'daily_limit': self.max_per_day,
            'can_send': self.can_send()
        }
```

---

## Dashboard Components

### File: `src/dashboard/app.py`

```python
"""
Main Streamlit dashboard application.
"""

import streamlit as st
import streamlit_authenticator as stauth
import yaml
from pathlib import Path
import sys

# Add src to path
sys.path.append(str(Path(__file__).parent.parent.parent))

from src.dashboard.components.health_panel import render_health_panel
from src.dashboard.components.news_feed import render_news_feed
from src.dashboard.components.notification_log import render_notification_log


def load_config():
    """Load dashboard configuration."""
    with open('config/config.yaml', 'r') as f:
        return yaml.safe_load(f)


def init_authentication():
    """Initialize authentication."""
    # Simple authentication setup
    # In production, load from secure config
    credentials = {
        'usernames': {
            'admin': {
                'name': 'Administrator',
                'password': st.secrets.get('DASHBOARD_PASSWORD', 'changeme')  # Hashed in production
            }
        }
    }
    
    authenticator = stauth.Authenticate(
        credentials,
        'news_monitor',
        'auth_key',
        30  # cookie expiry days
    )
    
    return authenticator


def main():
    """Main dashboard application."""
    # Page configuration
    st.set_page_config(
        page_title="News Monitor Dashboard",
        page_icon="📰",
        layout="wide",
        initial_sidebar_state="expanded"
    )
    
    # Load configuration
    config = load_config()
    
    # Authentication
    if config['dashboard'].get('auth_required', True):
        authenticator = init_authentication()
        name, authentication_status, username = authenticator.login('Login', 'main')
        
        if authentication_status == False:
            st.error('Username/password is incorrect')
            return
        elif authentication_status == None:
            st.warning('Please enter your username and password')
            return
    
    # Main dashboard
    st.title("📰 News Monitoring Dashboard")
    
    # Sidebar
    with st.sidebar:
        st.header("Navigation")
        page = st.radio(
            "Select Page",
            ["Health Status", "News Feed", "Notification Log"]
        )
        
        st.divider()
        st.caption("News Monitoring System v1.0")
    
    # Render selected page
    if page == "Health Status":
        render_health_panel()
    elif page == "News Feed":
        render_news_feed()
    elif page == "Notification Log":
        render_notification_log()


if __name__ == "__main__":
    main()
```

### File: `src/dashboard/components/health_panel.py`

```python
"""
Health status panel component (skeleton).
"""

import streamlit as st
from datetime import datetime


def render_health_panel():
    """Render system health status panel."""
    st.header("🏥 System Health Status")
    
    # Placeholder metrics
    col1, col2, col3, col4 = st.columns(4)
    
    with col1:
        st.metric("System Status", "🟢 Healthy", "")
    
    with col2:
        st.metric("News Sources", "1/3 Active", "")
    
    with col3:
        st.metric("LLM Provider", "🟢 Online", "")
    
    with col4:
        st.metric("Notifications", "✅ Working", "")
    
    st.divider()
    
    # Placeholder for detailed status
    st.subheader("Component Status")
    
    # News Sources
    with st.expander("News Sources"):
        st.info("Implementation placeholder: Display status of each news source")
    
    # LLM Providers
    with st.expander("LLM Providers"):
        st.info("Implementation placeholder: Display LLM provider status and cost")
    
    # Notifications
    with st.expander("Notification System"):
        st.info("Implementation placeholder: Display notification stats")
    
    # Recent Activity
    st.subheader("Recent Activity")
    st.info("Implementation placeholder: Display recent system events")
```

### File: `src/dashboard/components/news_feed.py`

```python
"""
News feed display component (skeleton).
"""

import streamlit as st


def render_news_feed():
    """Render news feed display."""
    st.header("📰 News Feed")
    
    # Filters (skeleton)
    col1, col2, col3 = st.columns(3)
    
    with col1:
        st.selectbox("Category", ["All", "Politics", "Economics", "Finance"])
    
    with col2:
        st.selectbox("Source", ["All Sources", "Alpha Vantage", "Finnhub"])
    
    with col3:
        st.date_input("Date")
    
    st.divider()
    
    # Placeholder for news articles
    st.info("Implementation placeholder: Display fetched and processed news articles")
    
    # Example article card (skeleton)
    with st.container():
        st.subheader("Example Article Title")
        st.caption("Source: Alpha Vantage | Published: 2025-10-15 10:30")
        st.write("Summary: This is a placeholder for the article summary...")
        st.markdown("**Classification:** Economics (85%)")
        st.markdown("**Sentiment:** Positive (0.75)")
        st.link_button("Read Full Article", "#")
```

### File: `src/dashboard/components/notification_log.py`

```python
"""
Notification log viewer component (skeleton).
"""

import streamlit as st


def render_notification_log():
    """Render notification log."""
    st.header("📬 Notification Log")
    
    # Filters
    col1, col2 = st.columns(2)
    
    with col1:
        st.selectbox("Priority", ["All", "Low", "Normal", "High", "Critical"])
    
    with col2:
        st.number_input("Show last N notifications", value=50, min_value=10, max_value=500)
    
    st.divider()
    
    # Placeholder for notification log
    st.info("Implementation placeholder: Display notification history")
    
    # Example notification entry
    with st.container():
        st.markdown("**🚨 Critical** | 2025-10-15 10:45:32")
        st.text("Error: Failed to fetch news from AlphaVantage")
        st.caption("Error Code: NewsAggregator:ConnectionError")
```

---

## Service Layer

### File: `src/services/cache_manager.py`

```python
"""
JSON-based cache management.
"""

import json
from pathlib import Path
from datetime import datetime, timedelta
from typing import Optional, Dict, Any
import logging

logger = logging.getLogger(__name__)


class CacheManager:
    """
    Manages JSON-based caching for articles and processed results.
    
    Features:
    - Cache articles by ID
    - Cache processed results
    - Automatic cleanup of old entries
    - Cache size management
    """
    
    def __init__(self, config: Dict):
        self.cache_dir = Path(config['directory'])
        self.max_age_days = config.get('max_age_days', 7)
        self.max_size_mb = config.get('max_size_mb', 100)
        
        # Create cache directories
        self.articles_cache = self.cache_dir / 'articles'
        self.processed_cache = self.cache_dir / 'processed'
        
        self.articles_cache.mkdir(parents=True, exist_ok=True)
        self.processed_cache.mkdir(parents=True, exist_ok=True)
        
        logger.info("CacheManager initialized")
    
    def is_article_cached(self, article_id: str) -> bool:
        """Check if article is in cache."""
        cache_file = self.articles_cache / f"{article_id}.json"
        return cache_file.exists()
    
    def get_cached_article(self, article_id: str) -> Optional[Dict]:
        """Get cached article."""
        cache_file = self.articles_cache / f"{article_id}.json"
        
        if not cache_file.exists():
            return None
        
        try:
            with open(cache_file, 'r', encoding='utf-8') as f:
                return json.load(f)
        except Exception as e:
            logger.error(f"Failed to load cached article {article_id}: {e}")
            return None
    
    def cache_article(self, article_id: str, article_data: Dict):
        """Cache article data."""
        cache_file = self.articles_cache / f"{article_id}.json"
        
        try:
            with open(cache_file, 'w', encoding='utf-8') as f:
                json.dump(article_data, f, indent=2, default=str)
            logger.debug(f"Cached article: {article_id}")
        except Exception as e:
            logger.error(f"Failed to cache article {article_id}: {e}")
    
    def get_processed_result(self, article_id: str) -> Optional[Dict]:
        """Get cached processed result."""
        cache_file = self.processed_cache / f"{article_id}.json"
        
        if not cache_file.exists():
            return None
        
        try:
            with open(cache_file, 'r', encoding='utf-8') as f:
                return json.load(f)
        except Exception as e:
            logger.error(f"Failed to load processed result {article_id}: {e}")
            return None
    
    def save_processed_result(self, article_id: str, result: Dict):
        """Save processed result to cache."""
        cache_file = self.processed_cache / f"{article_id}.json"
        
        try:
            with open(cache_file, 'w', encoding='utf-8') as f:
                json.dump(result, f, indent=2, default=str)
            logger.debug(f"Cached processed result: {article_id}")
        except Exception as e:
            logger.error(f"Failed to cache processed result {article_id}: {e}")
    
    def cleanup_old_cache(self):
        """Remove cache entries older than max_age_days."""
        cutoff = datetime.now() - timedelta(days=self.max_age_days)
        removed_count = 0
        
        for cache_dir in [self.articles_cache, self.processed_cache]:
            for cache_file in cache_dir.glob('*.json'):
                try:
                    mtime = datetime.fromtimestamp(cache_file.stat().st_mtime)
                    if mtime < cutoff:
                        cache_file.unlink()
                        removed_count += 1
                except Exception as e:
                    logger.error(f"Failed to remove cache file {cache_file}: {e}")
        
        if removed_count > 0:
            logger.info(f"Cleaned up {removed_count} old cache entries")
    
    def get_cache_size_mb(self) -> float:
        """Get total cache size in MB."""
        total_size = 0
        
        for cache_dir in [self.articles_cache, self.processed_cache]:
            for cache_file in cache_dir.glob('*.json'):
                total_size += cache_file.stat().st_size
        
        return total_size / (1024 * 1024)
```

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Implementation Guide

*Note: Additional service components (NewsAggregator, LLMProcessor, NewsMonitorService, HealthMonitor) should follow similar patterns as defined in the Architecture documentation.*

