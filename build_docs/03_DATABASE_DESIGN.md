# Database Design - SQLite Implementation

## Overview

The system uses **SQLite** as its lightweight, embedded database for tracking processed articles, caching results, and maintaining application state. SQLite provides ACID compliance, efficient querying, and zero configuration while remaining portable as a single file.

## Why SQLite?

### Advantages for This Project

1. **Built into Python** - No external dependencies
2. **Zero Configuration** - No server setup or management
3. **Single File** - Entire database in one `.db` file
4. **ACID Compliant** - Reliable transactions
5. **Fast** - Sub-millisecond indexed lookups
6. **SQL Support** - Powerful queries, joins, and aggregations
7. **Thread-Safe** - With proper configuration
8. **Lightweight** - Minimal memory footprint
9. **Portable** - Copy file to backup/migrate
10. **Battle-Tested** - Used by millions of applications

### Comparison with JSON Files

| Feature | SQLite | JSON Files |
|---------|--------|------------|
| **Lookup Speed** | O(log n) indexed | O(n) scan |
| **Query Power** | SQL (complex queries) | Manual parsing |
| **Concurrent Access** | ✅ Safe | ❌ Race conditions |
| **Data Integrity** | ✅ ACID transactions | ❌ No guarantees |
| **Memory Usage** | On-disk, cached | Entire file loaded |
| **Scalability** | Millions of rows | Limited by RAM |
| **Atomic Updates** | ✅ Yes | ❌ Manual handling |

---

## Database Schema

### File Location
```
data/news_monitor.db
```

### Schema Design

#### Table: `articles`
Stores raw article data from news sources.

```sql
CREATE TABLE articles (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT,
    source TEXT NOT NULL,
    url TEXT NOT NULL UNIQUE,
    published_at TIMESTAMP NOT NULL,
    topics TEXT,  -- JSON array as text
    author TEXT,
    image_url TEXT,
    metadata TEXT,  -- JSON object as text
    fetched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for common queries
CREATE INDEX idx_articles_source ON articles(source);
CREATE INDEX idx_articles_published_at ON articles(published_at DESC);
CREATE INDEX idx_articles_fetched_at ON articles(fetched_at DESC);
CREATE INDEX idx_articles_url ON articles(url);
```

**Columns:**
- `id`: Unique article identifier (format: `{source}_{hash}`)
- `title`: Article headline
- `content`: Article text/summary
- `source`: News source name (e.g., "AlphaVantage")
- `url`: Original article URL (unique constraint for deduplication)
- `published_at`: When article was published by source
- `topics`: JSON array of topics/categories
- `author`: Article author (if available)
- `image_url`: Featured image URL (if available)
- `metadata`: Additional source-specific metadata as JSON
- `fetched_at`: When we fetched this article
- `created_at`: When record was created in our system

---

#### Table: `processed_results`
Stores LLM processing results for articles.

```sql
CREATE TABLE processed_results (
    article_id TEXT PRIMARY KEY,
    summary TEXT NOT NULL,
    classification TEXT NOT NULL,  -- JSON object: {category: confidence}
    sentiment TEXT NOT NULL,  -- 'positive', 'negative', 'neutral'
    sentiment_score REAL NOT NULL,  -- -1.0 to 1.0
    sentiment_confidence REAL NOT NULL,  -- 0.0 to 1.0
    provider TEXT NOT NULL,
    cost REAL DEFAULT 0.0,
    tokens_input INTEGER DEFAULT 0,
    tokens_output INTEGER DEFAULT 0,
    processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    metadata TEXT,  -- JSON object for additional data
    FOREIGN KEY (article_id) REFERENCES articles(id) ON DELETE CASCADE
);

-- Indexes
CREATE INDEX idx_processed_article_id ON processed_results(article_id);
CREATE INDEX idx_processed_provider ON processed_results(provider);
CREATE INDEX idx_processed_at ON processed_results(processed_at DESC);
CREATE INDEX idx_processed_sentiment ON processed_results(sentiment);
```

**Columns:**
- `article_id`: Reference to articles table (primary key)
- `summary`: Generated summary text
- `classification`: JSON object with category confidences
- `sentiment`: Sentiment category
- `sentiment_score`: Numerical sentiment (-1 to 1)
- `sentiment_confidence`: Confidence in sentiment analysis
- `provider`: LLM provider used (e.g., "OpenAI")
- `cost`: Cost in USD for processing
- `tokens_input`: Input tokens used
- `tokens_output`: Output tokens generated
- `processed_at`: When processing completed
- `metadata`: Additional processing metadata

---

#### Table: `fetch_history`
Tracks fetch operations from news sources.

```sql
CREATE TABLE fetch_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source TEXT NOT NULL,
    topics TEXT,  -- JSON array
    articles_fetched INTEGER DEFAULT 0,
    articles_new INTEGER DEFAULT 0,  -- Not in cache
    articles_duplicates INTEGER DEFAULT 0,  -- Already cached
    success BOOLEAN DEFAULT 1,
    error_message TEXT,
    duration_seconds REAL,
    fetched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_fetch_source ON fetch_history(source);
CREATE INDEX idx_fetch_timestamp ON fetch_history(fetched_at DESC);
CREATE INDEX idx_fetch_success ON fetch_history(success);
```

**Columns:**
- `id`: Auto-incrementing ID
- `source`: News source name
- `topics`: Topics requested
- `articles_fetched`: Total articles from API
- `articles_new`: Articles not in cache
- `articles_duplicates`: Articles already cached
- `success`: Whether fetch succeeded
- `error_message`: Error details if failed
- `duration_seconds`: Time taken for fetch
- `fetched_at`: Timestamp of fetch

---

#### Table: `notifications`
Tracks sent notifications.

```sql
CREATE TABLE notifications (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    message TEXT NOT NULL,
    priority TEXT NOT NULL,  -- 'low', 'normal', 'high', 'critical'
    error_code TEXT,  -- For error notifications
    article_id TEXT,  -- If related to specific article
    success BOOLEAN DEFAULT 1,
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (article_id) REFERENCES articles(id) ON DELETE SET NULL
);

-- Indexes
CREATE INDEX idx_notifications_sent_at ON notifications(sent_at DESC);
CREATE INDEX idx_notifications_priority ON notifications(priority);
CREATE INDEX idx_notifications_error_code ON notifications(error_code);
CREATE INDEX idx_notifications_article ON notifications(article_id);
```

**Columns:**
- `id`: Auto-incrementing ID
- `message`: Notification text (truncated)
- `priority`: Priority level
- `error_code`: Error code for error notifications
- `article_id`: Related article (if applicable)
- `success`: Whether notification was sent successfully
- `sent_at`: When notification was sent

---

#### Table: `error_tracking`
Tracks errors for intelligent notification deduplication.

```sql
CREATE TABLE error_tracking (
    error_code TEXT PRIMARY KEY,
    count INTEGER DEFAULT 1,
    first_seen TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_seen TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_notified TIMESTAMP,
    notification_count INTEGER DEFAULT 0,
    resolved BOOLEAN DEFAULT 0,
    metadata TEXT  -- JSON for additional context
);

-- Indexes
CREATE INDEX idx_error_last_seen ON error_tracking(last_seen DESC);
CREATE INDEX idx_error_resolved ON error_tracking(resolved);
```

**Columns:**
- `error_code`: Unique error identifier
- `count`: Number of times error occurred
- `first_seen`: First occurrence
- `last_seen`: Most recent occurrence
- `last_notified`: Last time we sent notification
- `notification_count`: Total notifications sent
- `resolved`: Whether error is resolved
- `metadata`: Additional error context

---

#### Table: `system_state`
Stores application state and metadata.

```sql
CREATE TABLE system_state (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Common state keys:
-- 'last_cleanup_time'
-- 'total_articles_processed'
-- 'total_cost_usd'
-- 'system_start_time'
```

**Usage:**
- Store key-value pairs for system state
- Track metrics and counters
- Maintain application metadata

---

## Database Operations

### Initialization

```python
import sqlite3
from pathlib import Path

class Database:
    """SQLite database manager."""
    
    def __init__(self, db_path: str = "data/news_monitor.db"):
        self.db_path = Path(db_path)
        self.db_path.parent.mkdir(parents=True, exist_ok=True)
        self.connection = None
        self._initialize_database()
    
    def _initialize_database(self):
        """Create database and tables if they don't exist."""
        conn = self.get_connection()
        cursor = conn.cursor()
        
        # Create tables (SQL from schema above)
        cursor.executescript("""
        CREATE TABLE IF NOT EXISTS articles (
            id TEXT PRIMARY KEY,
            title TEXT NOT NULL,
            content TEXT,
            source TEXT NOT NULL,
            url TEXT NOT NULL UNIQUE,
            published_at TIMESTAMP NOT NULL,
            topics TEXT,
            author TEXT,
            image_url TEXT,
            metadata TEXT,
            fetched_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        );
        
        CREATE INDEX IF NOT EXISTS idx_articles_source ON articles(source);
        CREATE INDEX IF NOT EXISTS idx_articles_published_at ON articles(published_at DESC);
        CREATE INDEX IF NOT EXISTS idx_articles_fetched_at ON articles(fetched_at DESC);
        CREATE INDEX IF NOT EXISTS idx_articles_url ON articles(url);
        
        -- Additional CREATE TABLE and INDEX statements...
        """)
        
        conn.commit()
    
    def get_connection(self) -> sqlite3.Connection:
        """Get database connection (reuse existing)."""
        if self.connection is None:
            self.connection = sqlite3.connect(
                self.db_path,
                detect_types=sqlite3.PARSE_DECLTYPES | sqlite3.PARSE_COLNAMES
            )
            self.connection.row_factory = sqlite3.Row  # Dict-like access
        return self.connection
    
    def close(self):
        """Close database connection."""
        if self.connection:
            self.connection.close()
            self.connection = None
```

### Common Queries

#### Check if Article Exists

```python
def article_exists(self, article_id: str) -> bool:
    """Check if article is already in database."""
    conn = self.get_connection()
    cursor = conn.cursor()
    
    cursor.execute(
        "SELECT 1 FROM articles WHERE id = ? LIMIT 1",
        (article_id,)
    )
    
    return cursor.fetchone() is not None
```

#### Insert Article

```python
def insert_article(self, article: Article) -> bool:
    """Insert article into database."""
    import json
    
    conn = self.get_connection()
    cursor = conn.cursor()
    
    try:
        cursor.execute("""
            INSERT INTO articles (
                id, title, content, source, url, published_at,
                topics, author, image_url, metadata
            ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            article.id,
            article.title,
            article.content,
            article.source,
            article.url,
            article.published_at,
            json.dumps(article.topics),
            article.author,
            article.image_url,
            json.dumps(article.metadata or {})
        ))
        
        conn.commit()
        return True
        
    except sqlite3.IntegrityError:
        # Duplicate article (URL constraint)
        return False
```

#### Get Processed Result

```python
def get_processed_result(self, article_id: str) -> Optional[Dict]:
    """Get cached processing result."""
    import json
    
    conn = self.get_connection()
    cursor = conn.cursor()
    
    cursor.execute("""
        SELECT * FROM processed_results WHERE article_id = ?
    """, (article_id,))
    
    row = cursor.fetchone()
    
    if row:
        result = dict(row)
        result['classification'] = json.loads(result['classification'])
        result['metadata'] = json.loads(result.get('metadata') or '{}')
        return result
    
    return None
```

#### Save Processed Result

```python
def save_processed_result(self, result: ProcessedResult) -> bool:
    """Save LLM processing result."""
    import json
    
    conn = self.get_connection()
    cursor = conn.cursor()
    
    cursor.execute("""
        INSERT OR REPLACE INTO processed_results (
            article_id, summary, classification, sentiment,
            sentiment_score, sentiment_confidence, provider,
            cost, tokens_input, tokens_output, metadata
        ) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
    """, (
        result.article_id,
        result.summary,
        json.dumps(result.classification),
        result.sentiment.value,
        result.sentiment_score,
        result.sentiment_confidence,
        result.provider,
        result.cost,
        result.tokens_used['input'],
        result.tokens_used['output'],
        json.dumps(result.metadata or {})
    ))
    
    conn.commit()
    return True
```

#### Cleanup Old Data

```python
def cleanup_old_articles(self, days: int = 7):
    """Remove articles older than N days."""
    from datetime import datetime, timedelta
    
    conn = self.get_connection()
    cursor = conn.cursor()
    
    cutoff = datetime.now() - timedelta(days=days)
    
    cursor.execute("""
        DELETE FROM articles WHERE fetched_at < ?
    """, (cutoff,))
    
    deleted = cursor.rowcount
    conn.commit()
    
    return deleted
```

#### Get Statistics

```python
def get_statistics(self) -> Dict:
    """Get database statistics."""
    conn = self.get_connection()
    cursor = conn.cursor()
    
    stats = {}
    
    # Total articles
    cursor.execute("SELECT COUNT(*) FROM articles")
    stats['total_articles'] = cursor.fetchone()[0]
    
    # Processed articles
    cursor.execute("SELECT COUNT(*) FROM processed_results")
    stats['processed_articles'] = cursor.fetchone()[0]
    
    # Total cost
    cursor.execute("SELECT SUM(cost) FROM processed_results")
    stats['total_cost'] = cursor.fetchone()[0] or 0.0
    
    # Articles by source
    cursor.execute("""
        SELECT source, COUNT(*) as count 
        FROM articles 
        GROUP BY source
    """)
    stats['articles_by_source'] = dict(cursor.fetchall())
    
    # Recent fetch success rate
    cursor.execute("""
        SELECT 
            COUNT(*) as total,
            SUM(success) as successful
        FROM fetch_history
        WHERE fetched_at > datetime('now', '-24 hours')
    """)
    row = cursor.fetchone()
    if row['total'] > 0:
        stats['fetch_success_rate'] = row['successful'] / row['total']
    else:
        stats['fetch_success_rate'] = 1.0
    
    return stats
```

---

## Database Manager Component

### File: `src/services/database_manager.py`

```python
"""
SQLite database manager for news monitoring system.
"""

import sqlite3
import json
from pathlib import Path
from typing import Optional, Dict, List
from datetime import datetime, timedelta
import logging

from src.core.news_source import Article
from src.core.llm_provider import ProcessedResult

logger = logging.getLogger(__name__)


class DatabaseManager:
    """
    Manages SQLite database for article caching and state management.
    
    Features:
    - Article deduplication
    - Processed results caching
    - Fetch history tracking
    - Notification logging
    - Error tracking
    - System state management
    """
    
    def __init__(self, config: Dict):
        """
        Initialize database manager.
        
        Args:
            config: Configuration with:
                - db_path: Path to SQLite database file
                - max_age_days: Days to keep articles
                - auto_cleanup: Enable automatic cleanup
        """
        self.config = config
        self.db_path = Path(config.get('db_path', 'data/news_monitor.db'))
        self.max_age_days = config.get('max_age_days', 7)
        self.auto_cleanup = config.get('auto_cleanup', True)
        
        # Create database directory
        self.db_path.parent.mkdir(parents=True, exist_ok=True)
        
        # Initialize database
        self.connection = None
        self._initialize_database()
        
        logger.info(f"DatabaseManager initialized: {self.db_path}")
    
    def get_connection(self) -> sqlite3.Connection:
        """Get database connection (thread-safe)."""
        if self.connection is None:
            self.connection = sqlite3.connect(
                self.db_path,
                detect_types=sqlite3.PARSE_DECLTYPES | sqlite3.PARSE_COLNAMES,
                check_same_thread=False  # Allow multi-threaded access
            )
            self.connection.row_factory = sqlite3.Row
        return self.connection
    
    def _initialize_database(self):
        """Create database schema if it doesn't exist."""
        conn = self.get_connection()
        cursor = conn.cursor()
        
        # Load schema from file or define inline
        schema_sql = self._get_schema_sql()
        cursor.executescript(schema_sql)
        
        conn.commit()
        logger.info("Database schema initialized")
    
    def _get_schema_sql(self) -> str:
        """Get database schema SQL."""
        # Return full schema from above
        return """
        -- Complete schema from Database Design section
        """
    
    # Article operations
    def article_exists(self, article_id: str) -> bool:
        """Check if article exists in database."""
        # Implementation from above
        pass
    
    def insert_article(self, article: Article) -> bool:
        """Insert article into database."""
        # Implementation from above
        pass
    
    def get_article(self, article_id: str) -> Optional[Dict]:
        """Get article by ID."""
        pass
    
    # Processed results operations
    def get_processed_result(self, article_id: str) -> Optional[Dict]:
        """Get cached processing result."""
        # Implementation from above
        pass
    
    def save_processed_result(self, result: ProcessedResult) -> bool:
        """Save processing result."""
        # Implementation from above
        pass
    
    # Cleanup operations
    def cleanup_old_articles(self, days: Optional[int] = None):
        """Remove old articles."""
        # Implementation from above
        pass
    
    # Statistics
    def get_statistics(self) -> Dict:
        """Get database statistics."""
        # Implementation from above
        pass
    
    def close(self):
        """Close database connection."""
        if self.connection:
            self.connection.close()
            self.connection = None
```

---

## Migration from JSON

If migrating from JSON files to SQLite:

### Migration Script

```python
"""
Migrate existing JSON cache to SQLite database.
"""

import json
import sqlite3
from pathlib import Path
from datetime import datetime

def migrate_json_to_sqlite():
    """Migrate JSON cache files to SQLite."""
    
    # Initialize database
    db = DatabaseManager({'db_path': 'data/news_monitor.db'})
    
    # Migrate articles
    articles_dir = Path('data/cache/articles')
    if articles_dir.exists():
        for json_file in articles_dir.glob('*.json'):
            with open(json_file, 'r') as f:
                article_data = json.load(f)
            
            # Convert to Article object and insert
            article = Article.from_dict(article_data)
            db.insert_article(article)
        
        print(f"Migrated {len(list(articles_dir.glob('*.json')))} articles")
    
    # Migrate processed results
    processed_dir = Path('data/cache/processed')
    if processed_dir.exists():
        for json_file in processed_dir.glob('*.json'):
            with open(json_file, 'r') as f:
                result_data = json.load(f)
            
            # Convert to ProcessedResult and insert
            result = ProcessedResult.from_dict(result_data)
            db.save_processed_result(result)
        
        print(f"Migrated {len(list(processed_dir.glob('*.json')))} processed results")
    
    print("Migration complete!")

if __name__ == "__main__":
    migrate_json_to_sqlite()
```

---

## Performance Optimization

### Indexing Strategy
- Index columns used in WHERE clauses
- Index foreign keys
- Compound indexes for common query patterns

### Query Optimization
```python
# Use prepared statements
cursor.execute("SELECT * FROM articles WHERE id = ?", (article_id,))

# Batch inserts
cursor.executemany("INSERT INTO articles (...) VALUES (...)", batch_data)

# Limit result sets
cursor.execute("SELECT * FROM articles ORDER BY published_at DESC LIMIT 100")
```

### Connection Management
```python
# Use context manager for transactions
with db.get_connection() as conn:
    cursor = conn.cursor()
    # Operations...
    conn.commit()
```

---

## Backup and Maintenance

### Backup Database
```python
import shutil
from datetime import datetime

def backup_database():
    """Create database backup."""
    timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
    backup_path = f"backups/news_monitor_{timestamp}.db"
    
    Path("backups").mkdir(exist_ok=True)
    shutil.copy2("data/news_monitor.db", backup_path)
    
    print(f"Backup created: {backup_path}")
```

### Vacuum Database
```python
def vacuum_database():
    """Reclaim unused space."""
    conn = db.get_connection()
    conn.execute("VACUUM")
    print("Database vacuumed")
```

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Implementation Ready

