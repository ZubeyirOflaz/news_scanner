# Configuration Architecture

## Per-Source Configuration Design

### Overview

The system uses a **per-source configuration** approach where each news source has its own independent configuration file with source-specific settings.

### Rationale

#### Why Per-Source Configuration?

1. **Different Rate Limits**
   - Alpha Vantage: 5 requests/minute (free tier)
   - Google News: 60 requests/minute
   - NewsAPI: 100 requests/minute (free tier)
   
   Each source needs its own rate limiting configuration.

2. **Different Topics/Categories**
   - Google News supports: WORLD, TECHNOLOGY, BUSINESS, etc.
   - Alpha Vantage has different topic classifications
   - NewsAPI uses categories: business, entertainment, health, etc.
   
   Each source may support different topic taxonomies.

3. **Different Fetch Frequencies**
   - High-volume sources (like Google News) can be fetched more frequently
   - Limited API quota sources need less frequent fetching
   - Breaking news sources need different intervals than analysis sources

4. **Independent Tuning**
   - Adjust one source without affecting others
   - Disable/enable sources independently
   - Test new sources without disrupting existing ones

### Configuration Structure

```
config/
├── config.yaml                    # Global settings only
├── news_sources/                  # Per-source configurations
│   ├── google_news.yaml          # Google News specific
│   ├── alphavantage.yaml         # Alpha Vantage specific
│   └── newsapi.yaml              # NewsAPI specific
└── llm_providers/                # Per-provider configurations
    ├── openai.yaml
    └── groq.yaml
```

### Configuration Hierarchy

#### Main Config (`config/config.yaml`)

```yaml
monitoring:
  enabled: true  # Global on/off switch only

news_sources:
  config_directory: "config/news_sources"
  active_sources:
    - "google_news"
    - "alphavantage"
```

#### Source Config (`config/news_sources/google_news.yaml`)

```yaml
enabled: true

# Monitoring (source-specific)
fetch_interval_minutes: 30
max_articles_per_fetch: 50
topics:
  - "TECHNOLOGY"
  - "BUSINESS"

# Rate limiting (source-specific)
requests_per_minute: 60
timeout_seconds: 30
```

### Implementation

#### Source Initialization

Each news source reads its own configuration:

```python
class GoogleNewsSource(NewsSource):
    def __init__(self, config: Dict):
        super().__init__(config)
        
        # Per-source monitoring settings
        self.fetch_interval_minutes = config.get('fetch_interval_minutes', 30)
        self.max_articles_per_fetch = config.get('max_articles_per_fetch', 50)
        self.topics = config.get('topics', ['TECHNOLOGY'])
        
        # Per-source rate limiting
        self.requests_per_minute = config.get('requests_per_minute', 60)
```

#### Retrieving Configuration

```python
# Get monitoring config for a specific source
config = source.get_monitoring_config()
# Returns:
# {
#     'fetch_interval_minutes': 30,
#     'max_articles_per_fetch': 50,
#     'topics': ['TECHNOLOGY', 'BUSINESS']
# }
```

### Benefits

1. **Flexibility**: Each source can be tuned independently
2. **Scalability**: Easy to add new sources with different configs
3. **Maintainability**: Changes to one source don't affect others
4. **Clarity**: Configuration is co-located with source implementation
5. **Testing**: Can test sources independently with different settings

### Example: Multiple Sources

```yaml
# config/news_sources/google_news.yaml
fetch_interval_minutes: 15  # Frequent updates
max_articles_per_fetch: 50
requests_per_minute: 60

# config/news_sources/alphavantage.yaml
fetch_interval_minutes: 60  # Less frequent (limited quota)
max_articles_per_fetch: 20
requests_per_minute: 5

# config/news_sources/premium_source.yaml
fetch_interval_minutes: 5   # Breaking news source
max_articles_per_fetch: 100
requests_per_minute: 300
```

### Migration from Centralized Config

If you have a centralized monitoring config, migration is simple:

1. Copy `fetch_interval_minutes` to each source config
2. Copy `max_articles_per_fetch` to each source config
3. Distribute `topics` based on what each source supports
4. Adjust values per source as needed
5. Remove centralized monitoring config

### Future Extensions

This architecture supports:
- Per-source notification rules
- Per-source filtering criteria
- Per-source data transformation
- Per-source caching strategies
- Per-source retry policies

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-18  
**Status**: Architectural Decision Record


