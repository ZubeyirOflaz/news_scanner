# Project Overview: News Monitoring & Notification System

## Purpose
A personal news monitoring system that aggregates political, economic, and financial news, processes them using LLM for summarization and classification, and sends targeted notifications via Telegram based on custom criteria.

## Project Status
**Phase**: Development Setup
**Target Environment**: Local Windows Machine
**Deployment Model**: Development/Personal Use

## Key Features

### Core Capabilities
- **Multi-Source News Aggregation**: Pluggable architecture for multiple news API sources
- **LLM Processing**: Abstracted LLM interface for summarization and classification
- **Smart Notifications**: Telegram-based notifications with intelligent error reporting
- **Interactive Dashboard**: Streamlit-based web interface with authentication
- **Configurable Monitoring**: YAML-based configuration with separate config per connector
- **Intelligent Caching**: SQLite database for efficient data persistence and querying

### Design Principles
1. **Abstraction First**: Base classes for news sources and LLM providers
2. **Extensibility**: Easy to add new sources, LLMs, and notification types
3. **Reliability**: Comprehensive logging and error handling
4. **Maintainability**: Clear separation of concerns, well-documented code
5. **User-Friendly**: Configuration-driven behavior, minimal code changes needed

## Technology Stack

### Core Framework
- **Python 3.10+**: Primary language
- **Streamlit**: Dashboard framework
- **Telegram Bot API**: Notification delivery

### Data Processing
- **News APIs**: Alpha Vantage, Finnhub, NewsAPI.org (abstracted)
- **LLM APIs**: OpenAI GPT-4o Mini, Gemini 1.5 Flash (abstracted)
- **SQLite**: Lightweight database for data persistence and caching

### Infrastructure
- **YAML**: Configuration management
- **Python logging**: Comprehensive logging system
- **Streamlit-authenticator**: Dashboard authentication

### Development Tools
- **pip/virtualenv**: Dependency management
- **pytest**: Testing framework (future)
- **black/flake8**: Code formatting and linting (future)

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     STREAMLIT DASHBOARD                      │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ Health Panel│  │ News Feed    │  │ Notification Log │   │
│  │             │  │              │  │                  │   │
│  └─────────────┘  └──────────────┘  └──────────────────┘   │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────┴────────────────────────────────────┐
│                   ORCHESTRATION LAYER                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         News Monitor Service (Main Loop)             │   │
│  └──────────────────────────────────────────────────────┘   │
└────────┬──────────────────┬──────────────────┬──────────────┘
         │                  │                  │
    ┌────┴────┐      ┌──────┴─────┐     ┌─────┴──────┐
    │ News    │      │    LLM     │     │Notification│
    │Aggregator│     │ Processor  │     │  Manager   │
    └────┬────┘      └──────┬─────┘     └─────┬──────┘
         │                  │                  │
    ┌────┴────────┐    ┌────┴────────┐   ┌────┴──────┐
    │Base: News   │    │Base: LLM    │   │ Telegram  │
    │   Source    │    │  Provider   │   │    Bot    │
    │             │    │             │   │           │
    │Impl:        │    │Impl:        │   │Error      │
    │- AlphaVantage│   │- OpenAI     │   │Tracking   │
    │- Finnhub    │    │- Gemini     │   │           │
    │- NewsAPI    │    │- Groq       │   └───────────┘
    └─────────────┘    └─────────────┘
         │                  │
         └──────────┬───────┘
                    │
           ┌────────┴────────┐
           │  Data Cache     │
           │  (JSON Files)   │
           └─────────────────┘
                    │
           ┌────────┴────────┐
           │  Configuration  │
           │  (YAML Files)   │
           └─────────────────┘
                    │
           ┌────────┴────────┐
           │   Log System    │
           │  (File + Console)│
           └─────────────────┘
```

## Project Structure

```
news-monitoring-system/
├── build_docs/              # Build documentation (this folder)
├── src/                     # Source code
│   ├── core/               # Core abstractions and base classes
│   ├── news_sources/       # News source implementations
│   ├── llm_providers/      # LLM provider implementations
│   ├── notifications/      # Notification system
│   ├── dashboard/          # Streamlit dashboard
│   ├── services/           # Orchestration services
│   └── utils/              # Utility functions
├── config/                  # Configuration files
├── data/                    # Data persistence
│   ├── cache/              # Processed articles cache
│   └── state/              # Application state
├── logs/                    # Log files
├── tests/                   # Test suite (future)
├── requirements.txt         # Python dependencies
├── config.yaml             # Main configuration
└── README.md               # Project README
```

## Key Components

### 1. News Aggregation Layer
- **Base Class**: `NewsSource` - Abstract interface for news providers
- **Implementations**: Provider-specific connectors
- **Features**: Rate limiting, error handling, response parsing

### 2. LLM Processing Layer
- **Base Class**: `LLMProvider` - Abstract interface for LLM services
- **Implementations**: Provider-specific connectors
- **Features**: Retry logic, fallback support, cost tracking

### 3. Notification System
- **Telegram Bot**: Primary notification channel
- **Error Tracking**: Intelligent deduplication
- **Rate Limiting**: Prevent notification spam

### 4. Dashboard (Streamlit)
- **Authentication**: Password-protected access
- **Health Monitoring**: System status panel
- **News Display**: Skeleton components for future expansion
- **Configuration**: Runtime configuration updates (future)

### 5. Data Management
- **Database**: SQLite for article and processing cache
- **State Management**: Application state in database tables
- **Cleanup**: Automatic old data removal with SQL queries

### 6. Logging & Monitoring
- **Multi-Level Logging**: DEBUG, INFO, WARNING, ERROR, CRITICAL
- **File Rotation**: Automatic log file rotation
- **Structured Logging**: JSON-formatted logs (optional)
- **Console Output**: Real-time monitoring

## Development Phases

### Phase 1: Foundation (Current)
- [ ] Project structure setup
- [ ] Base abstractions defined
- [ ] Configuration system implemented
- [ ] Logging system configured
- [ ] Basic Telegram notification working

### Phase 2: Core Implementation
- [ ] First news source implementation
- [ ] First LLM provider implementation
- [ ] Data caching system
- [ ] Basic notification triggers

### Phase 3: Dashboard Development
- [ ] Streamlit skeleton setup
- [ ] Authentication implementation
- [ ] Health monitoring panel
- [ ] Basic news display

### Phase 4: Enhancement
- [ ] Additional news sources
- [ ] Additional LLM providers
- [ ] Advanced notification logic
- [ ] Dashboard feature expansion

### Phase 5: Optimization
- [ ] Performance tuning
- [ ] Error handling refinement
- [ ] Documentation completion
- [ ] Testing coverage

## Configuration Philosophy

All system behavior is controlled through YAML configuration files:
- **config.yaml**: Main system configuration
- **logging_config.yaml**: Logging configuration
- **config/news_sources/**: Individual YAML file per news source connector
  - `alphavantage.yaml`
  - `finnhub.yaml`
  - `newsapi.yaml`
- **config/llm_providers/**: Individual YAML file per LLM provider
  - `openai.yaml`
  - `gemini.yaml`
  - `groq.yaml`
- **notifications.yaml**: Notification rules and triggers

This allows:
- No code changes for behavior modifications
- Easy experimentation with different settings
- Version control of configurations
- Environment-specific configurations

## Security Considerations

### API Keys & Secrets
- Store in `.env` file (not committed to git)
- Load via `python-dotenv`
- Never hardcode in source files

### Dashboard Access
- Password authentication required
- Session management
- HTTPS recommended for remote access (future)

### Data Privacy
- Local data storage only
- No external data sharing
- API calls use secure connections

## Success Criteria

The system is considered successfully implemented when:
1. News articles are fetched from at least one source
2. Articles are processed by at least one LLM provider
3. Notifications are sent to Telegram without failures
4. Dashboard displays system health and basic news feed
5. Logging captures all system events
6. Configuration changes work without code modifications
7. System runs continuously without crashes for 24+ hours
8. Adding a new news source takes < 30 minutes
9. Adding a new LLM provider takes < 30 minutes

## Next Steps

1. Review this documentation
2. Set up development environment
3. Implement base abstractions
4. Configure logging system
5. Implement Telegram notifications
6. Create first news source connector
7. Create first LLM provider connector
8. Build dashboard skeleton
9. Test end-to-end flow
10. Iterate and enhance

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Draft - Ready for Implementation

