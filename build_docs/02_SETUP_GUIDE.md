# Development Setup Guide

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Environment Setup](#environment-setup)
3. [Project Structure Creation](#project-structure-creation)
4. [Dependencies Installation](#dependencies-installation)
5. [Configuration Setup](#configuration-setup)
6. [API Keys Setup](#api-keys-setup)
7. [Verification](#verification)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### System Requirements
- **OS**: Windows 10/11 (64-bit)
- **Python**: 3.10 or higher
- **RAM**: 4GB minimum, 8GB recommended
- **Disk Space**: 500MB minimum
- **Internet**: Required for API access

### Required Software

#### 1. Python 3.10+
Check if Python is installed:
```powershell
python --version
```

If not installed, download from: https://www.python.org/downloads/

**Installation Notes**:
- ✅ Check "Add Python to PATH"
- ✅ Check "Install pip"
- ✅ Use custom installation for control

#### 2. Git (Optional but Recommended)
```powershell
git --version
```

Download from: https://git-scm.com/download/win

#### 3. Visual Studio Code (Recommended)
Download from: https://code.visualstudio.com/

**Recommended Extensions**:
- Python (Microsoft)
- Pylance
- YAML
- Better Comments

#### 4. Telegram Desktop/Mobile App
Required for receiving notifications:
- Desktop: https://desktop.telegram.org/
- Mobile: App Store / Google Play

---

## Environment Setup

### Step 1: Create Project Directory

```powershell
# Navigate to your projects folder
cd C:\personal_projects

# Create project directory
mkdir news-monitoring-system
cd news-monitoring-system
```

### Step 2: Create Python Virtual Environment

```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\activate

# You should see (venv) in your prompt
# (venv) PS C:\personal_projects\news-monitoring-system>
```

**Note**: Always activate the virtual environment before working on the project.

**Deactivation** (when done working):
```powershell
deactivate
```

### Step 3: Upgrade pip

```powershell
python -m pip install --upgrade pip
```

---

## Project Structure Creation

### Step 1: Create Directory Structure

```powershell
# Create all directories at once
mkdir src, src\core, src\news_sources, src\llm_providers, src\notifications, src\dashboard, src\services, src\utils, config, data, data\cache, data\state, logs, tests, build_docs

# Verify structure
tree /F
```

### Step 2: Create Empty Python Modules

```powershell
# Create __init__.py files
New-Item -Path "src\__init__.py" -ItemType File
New-Item -Path "src\core\__init__.py" -ItemType File
New-Item -Path "src\news_sources\__init__.py" -ItemType File
New-Item -Path "src\llm_providers\__init__.py" -ItemType File
New-Item -Path "src\notifications\__init__.py" -ItemType File
New-Item -Path "src\dashboard\__init__.py" -ItemType File
New-Item -Path "src\services\__init__.py" -ItemType File
New-Item -Path "src\utils\__init__.py" -ItemType File
```

### Expected Structure

```
news-monitoring-system/
├── venv/                       # Virtual environment (created)
├── src/                        # Source code
│   ├── __init__.py
│   ├── core/                   # Core abstractions
│   │   └── __init__.py
│   ├── news_sources/           # News source implementations
│   │   └── __init__.py
│   ├── llm_providers/          # LLM provider implementations
│   │   └── __init__.py
│   ├── notifications/          # Notification system
│   │   └── __init__.py
│   ├── dashboard/              # Streamlit dashboard
│   │   └── __init__.py
│   ├── services/               # Orchestration services
│   │   └── __init__.py
│   └── utils/                  # Utility functions
│       └── __init__.py
├── config/                     # Configuration files (will create)
├── data/                       # Data storage
│   ├── cache/                  # Processed articles cache
│   └── state/                  # Application state
├── logs/                       # Log files
├── tests/                      # Tests (future)
├── build_docs/                 # Build documentation
├── .env                        # Environment variables (will create)
├── .gitignore                  # Git ignore file (will create)
├── requirements.txt            # Python dependencies (will create)
├── config.yaml                 # Main configuration (will create)
└── README.md                   # Project README (will create)
```

---

## Dependencies Installation

### Step 1: Create requirements.txt

Create `requirements.txt` in project root:

```txt
# Core Framework
streamlit==1.29.0
streamlit-authenticator==0.2.3

# HTTP Requests
requests==2.31.0
urllib3==2.1.0

# Data Processing
python-dotenv==1.0.0
pyyaml==6.0.1
python-dateutil==2.8.2

# Telegram Bot
python-telegram-bot==20.7

# LLM Providers
openai==1.6.1
google-generativeai==0.3.2

# Utilities
python-json-logger==2.0.7
tenacity==8.2.3  # Retry logic

# Development (optional)
pytest==7.4.3
black==23.12.1
flake8==7.0.0
```

### Step 2: Install Dependencies

```powershell
# Make sure virtual environment is activated
pip install -r requirements.txt

# Verify installation
pip list
```

### Step 3: Verify Key Packages

```powershell
# Test imports
python -c "import streamlit; import requests; import yaml; print('All packages imported successfully!')"
```

---

## Configuration Setup

### Step 1: Create .gitignore

Create `.gitignore` in project root:

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
venv/
env/
ENV/

# Environment variables
.env
.env.local

# Data and Cache
data/cache/*
data/state/*
!data/cache/.gitkeep
!data/state/.gitkeep

# Logs
logs/*
!logs/.gitkeep
*.log

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Config with secrets
config/secrets.yaml

# Streamlit
.streamlit/secrets.toml
```

### Step 2: Create .gitkeep Files

```powershell
# Keep empty directories in git
New-Item -Path "data\cache\.gitkeep" -ItemType File
New-Item -Path "data\state\.gitkeep" -ItemType File
New-Item -Path "logs\.gitkeep" -ItemType File
```

### Step 3: Create config.yaml

Create `config/config.yaml`:

```yaml
# Main System Configuration

system:
  name: "News Monitoring System"
  version: "1.0.0"
  environment: "development"

monitoring:
  enabled: true
  fetch_interval_minutes: 30  # How often to fetch news
  max_articles_per_fetch: 50
  topics:
    - "politics"
    - "economics"
    - "finance"

news_sources:
  # News sources config directory
  # Each connector has its own YAML file in config/news_sources/
  config_directory: "config/news_sources"
  active_sources:
    - "alphavantage"  # Loads from config/news_sources/alphavantage.yaml
    # - "finnhub"     # Loads from config/news_sources/finnhub.yaml
    # - "newsapi"     # Loads from config/news_sources/newsapi.yaml

llm_providers:
  # LLM providers config directory
  # Each provider has its own YAML file in config/llm_providers/
  config_directory: "config/llm_providers"
  active_provider: "openai"  # Loads from config/llm_providers/openai.yaml
  fallback_config: "config/llm_fallback.yaml"  # Optional
  
database:
  db_path: "data/news_monitor.db"
  max_age_days: 7
  auto_cleanup: true
  cleanup_interval_hours: 24

dashboard:
  host: "0.0.0.0"
  port: 8501
  title: "News Monitor Dashboard"
  theme: "light"
  auth_required: true

health_check:
  interval_minutes: 5
  alert_on_failure: true
```

### Step 4: Create logging_config.yaml

Create `config/logging_config.yaml`:

```yaml
# Logging Configuration

version: 1
disable_existing_loggers: false

formatters:
  standard:
    format: '%(asctime)s - %(name)s - %(levelname)s - %(message)s'
    datefmt: '%Y-%m-%d %H:%M:%S'
  
  detailed:
    format: '%(asctime)s - %(name)s - %(levelname)s - [%(filename)s:%(lineno)d] - %(funcName)s() - %(message)s'
    datefmt: '%Y-%m-%d %H:%M:%S'
  
  json:
    class: pythonjsonlogger.jsonlogger.JsonFormatter
    format: '%(asctime)s %(name)s %(levelname)s %(message)s'

handlers:
  console:
    class: logging.StreamHandler
    level: INFO
    formatter: standard
    stream: ext://sys.stdout
  
  file_info:
    class: logging.handlers.RotatingFileHandler
    level: INFO
    formatter: detailed
    filename: logs/info.log
    maxBytes: 10485760  # 10MB
    backupCount: 5
  
  file_error:
    class: logging.handlers.RotatingFileHandler
    level: ERROR
    formatter: detailed
    filename: logs/error.log
    maxBytes: 10485760  # 10MB
    backupCount: 5
  
  file_debug:
    class: logging.handlers.RotatingFileHandler
    level: DEBUG
    formatter: detailed
    filename: logs/debug.log
    maxBytes: 10485760  # 10MB
    backupCount: 3

loggers:
  src:
    level: DEBUG
    handlers: [console, file_info, file_error, file_debug]
    propagate: false
  
  src.news_sources:
    level: DEBUG
    handlers: [console, file_info, file_error]
    propagate: false
  
  src.llm_providers:
    level: DEBUG
    handlers: [console, file_info, file_error]
    propagate: false
  
  src.notifications:
    level: INFO
    handlers: [console, file_info, file_error]
    propagate: false

root:
  level: INFO
  handlers: [console, file_info, file_error]

# Dynamic log level control
# Can be changed at runtime via config
log_levels:
  development: DEBUG
  production: INFO
  testing: DEBUG
```

### Step 5: Create News Source Configs

Create directory for news source configs:

```powershell
mkdir config\news_sources
```

**Create `config/news_sources/alphavantage.yaml`:**

```yaml
# Alpha Vantage News Source Configuration

enabled: true
api_key_env: "ALPHAVANTAGE_API_KEY"
base_url: "https://www.alphavantage.co/query"
rate_limit_per_minute: 5
timeout_seconds: 30
retry_attempts: 3
retry_delay_seconds: 5
topics:
  - "finance"
  - "economy"
  - "politics"
```

**Create `config/news_sources/finnhub.yaml`:**

```yaml
# Finnhub News Source Configuration

enabled: false
api_key_env: "FINNHUB_API_KEY"
base_url: "https://finnhub.io/api/v1"
rate_limit_per_minute: 60
timeout_seconds: 30
retry_attempts: 3
retry_delay_seconds: 2
categories:
  - "general"
  - "forex"
  - "crypto"
```

**Create `config/news_sources/newsapi.yaml`:**

```yaml
# NewsAPI.org Source Configuration

enabled: false
api_key_env: "NEWSAPI_API_KEY"
base_url: "https://newsapi.org/v2"
rate_limit_per_minute: 100  # Free tier
timeout_seconds: 30
retry_attempts: 3
retry_delay_seconds: 2
language: "en"
countries:
  - "us"
```

### Step 6: Create LLM Provider Configs

Create directory for LLM provider configs:

```powershell
mkdir config\llm_providers
```

**Create `config/llm_providers/openai.yaml`:**

```yaml
# OpenAI LLM Provider Configuration

enabled: true
api_key_env: "OPENAI_API_KEY"
model: "gpt-4o-mini"
base_url: "https://api.openai.com/v1"
max_tokens: 200
temperature: 0.3
timeout_seconds: 30
retry_attempts: 3
retry_delay_seconds: 2
cost_per_1m_input_tokens: 0.15
cost_per_1m_output_tokens: 0.60
```

**Create `config/llm_providers/gemini.yaml`:**

```yaml
# Google Gemini LLM Provider Configuration

enabled: false
api_key_env: "GEMINI_API_KEY"
model: "gemini-1.5-flash"
max_tokens: 200
temperature: 0.3
timeout_seconds: 30
retry_attempts: 3
retry_delay_seconds: 2
cost_per_1m_input_tokens: 0.075
cost_per_1m_output_tokens: 0.30
```

**Create `config/llm_providers/groq.yaml`:**

```yaml
# Groq LLM Provider Configuration

enabled: false
api_key_env: "GROQ_API_KEY"
model: "llama-3.1-8b-instant"
base_url: "https://api.groq.com/openai/v1"
max_tokens: 200
temperature: 0.3
timeout_seconds: 30
retry_attempts: 3
retry_delay_seconds: 1
cost_per_1m_input_tokens: 0.0  # Free tier
```

**Create `config/llm_fallback.yaml` (optional):**

```yaml
# LLM Fallback Configuration

enabled: true
order:
  - "openai"
  - "gemini"
  - "groq"
max_attempts_per_provider: 2
```

### Step 7: Create notifications.yaml

Create `config/notifications.yaml`:

```yaml
# Notifications Configuration

telegram:
  enabled: true
  bot_token_env: "TELEGRAM_BOT_TOKEN"
  chat_id_env: "TELEGRAM_CHAT_ID"
  base_url: "https://api.telegram.org"
  timeout_seconds: 10
  retry_attempts: 3
  parse_mode: "HTML"  # or "Markdown"

rate_limiting:
  enabled: true
  max_notifications_per_hour: 20
  max_notifications_per_day: 100
  cooldown_between_notifications_seconds: 60

error_notifications:
  enabled: true
  critical:
    notify_immediately: true
    max_per_day: 50
  high:
    notify_after_count: 3
    suppress_duration_hours: 2
    max_per_day: 10
  medium:
    notify_after_count: 10
    suppress_duration_hours: 6
    max_per_day: 3
  low:
    notify: false
    log_only: true

error_tracking:
  state_file: "data/state/error_tracking.json"
  reset_interval_days: 7
  max_error_types: 100

# Notification triggers (to be customized by user)
triggers:
  # This section will be customized based on specific needs
  # Examples provided for reference
  examples:
    - type: "keyword_match"
      enabled: false
      keywords:
        - "breaking"
        - "alert"
      priority: "high"
    
    - type: "sentiment_threshold"
      enabled: false
      sentiment: "negative"
      confidence_threshold: 0.8
      priority: "medium"
    
    - type: "category_match"
      enabled: false
      categories:
        - "economics"
      priority: "normal"
```

---

## API Keys Setup

### Step 1: Create .env File

Create `.env` in project root:

```bash
# Telegram Bot Configuration
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
TELEGRAM_CHAT_ID=your_telegram_chat_id_here

# News API Keys
ALPHAVANTAGE_API_KEY=your_alphavantage_key_here
FINNHUB_API_KEY=your_finnhub_key_here
NEWSAPI_API_KEY=your_newsapi_key_here

# LLM API Keys
OPENAI_API_KEY=your_openai_key_here
GEMINI_API_KEY=your_gemini_key_here
GROQ_API_KEY=your_groq_key_here

# Dashboard Authentication
DASHBOARD_PASSWORD=your_secure_password_here
```

### Step 2: Obtain API Keys

#### Telegram Bot Setup (5 minutes)

1. **Open Telegram** and search for `@BotFather`
2. **Send**: `/newbot`
3. **Follow instructions**:
   - Bot name: `My News Monitor Bot`
   - Username: `my_news_monitor_bot`
4. **Copy bot token** and add to `.env`
5. **Start chat with your bot** (click the link BotFather provides)
6. **Get your Chat ID**:
   - Send any message to your bot
   - Visit: `https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates`
   - Find `"chat":{"id":123456789}`
   - Add to `.env`

#### Alpha Vantage (Free)

1. Visit: https://www.alphavantage.co/support/#api-key
2. Enter email
3. Copy API key to `.env`

#### OpenAI (Paid)

1. Visit: https://platform.openai.com/api-keys
2. Sign up / Log in
3. Create new API key
4. Copy to `.env`
5. Add payment method (required for usage)

#### Gemini (Free tier available)

1. Visit: https://ai.google.dev/
2. Sign in with Google account
3. Get API key
4. Copy to `.env`

#### Optional APIs

- **Finnhub**: https://finnhub.io/register
- **NewsAPI**: https://newsapi.org/register
- **Groq**: https://console.groq.com/

### Step 3: Verify .env File

```powershell
# Test loading environment variables
python -c "from dotenv import load_dotenv; import os; load_dotenv(); print('Telegram Token:', 'Set' if os.getenv('TELEGRAM_BOT_TOKEN') else 'Missing')"
```

---

## Verification

### Step 1: Test Telegram Bot

Create `test_telegram.py`:

```python
import os
from dotenv import load_dotenv
import requests

load_dotenv()

BOT_TOKEN = os.getenv('TELEGRAM_BOT_TOKEN')
CHAT_ID = os.getenv('TELEGRAM_CHAT_ID')

url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
response = requests.post(url, json={
    "chat_id": CHAT_ID,
    "text": "🎉 News Monitor Setup Complete!"
})

if response.status_code == 200:
    print("✅ Telegram bot working!")
else:
    print(f"❌ Error: {response.status_code}")
    print(response.json())
```

Run test:
```powershell
python test_telegram.py
```

You should receive a message on Telegram!

### Step 2: Test Configuration Loading

Create `test_config.py`:

```python
import yaml
from pathlib import Path

def test_config():
    # Test main config files
    config_files = [
        'config/config.yaml',
        'config/logging_config.yaml',
        'config/notifications.yaml'
    ]
    
    for config_file in config_files:
        try:
            with open(config_file, 'r') as f:
                config = yaml.safe_load(f)
            print(f"✅ {config_file} loaded successfully")
        except Exception as e:
            print(f"❌ {config_file} failed: {e}")
    
    # Test news source configs
    from pathlib import Path
    news_sources_dir = Path('config/news_sources')
    if news_sources_dir.exists():
        for config_file in news_sources_dir.glob('*.yaml'):
            try:
                with open(config_file, 'r') as f:
                    config = yaml.safe_load(f)
                print(f"✅ {config_file} loaded successfully")
            except Exception as e:
                print(f"❌ {config_file} failed: {e}")
    
    # Test LLM provider configs
    llm_providers_dir = Path('config/llm_providers')
    if llm_providers_dir.exists():
        for config_file in llm_providers_dir.glob('*.yaml'):
            try:
                with open(config_file, 'r') as f:
                    config = yaml.safe_load(f)
                print(f"✅ {config_file} loaded successfully")
            except Exception as e:
                print(f"❌ {config_file} failed: {e}")

if __name__ == "__main__":
    test_config()
```

Run test:
```powershell
python test_config.py
```

### Step 3: Test API Access

Create `test_apis.py`:

```python
import os
from dotenv import load_dotenv
import requests

load_dotenv()

# Test Alpha Vantage
def test_alphavantage():
    api_key = os.getenv('ALPHAVANTAGE_API_KEY')
    if not api_key:
        print("❌ Alpha Vantage API key not set")
        return
    
    url = f"https://www.alphavantage.co/query?function=NEWS_SENTIMENT&apikey={api_key}&limit=1"
    response = requests.get(url)
    
    if response.status_code == 200:
        print("✅ Alpha Vantage API working!")
    else:
        print(f"❌ Alpha Vantage Error: {response.status_code}")

# Test OpenAI
def test_openai():
    api_key = os.getenv('OPENAI_API_KEY')
    if not api_key:
        print("❌ OpenAI API key not set")
        return
    
    try:
        from openai import OpenAI
        client = OpenAI(api_key=api_key)
        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": "Say 'API working'"}],
            max_tokens=10
        )
        print("✅ OpenAI API working!")
    except Exception as e:
        print(f"❌ OpenAI Error: {e}")

if __name__ == "__main__":
    test_alphavantage()
    test_openai()
```

Run test:
```powershell
python test_apis.py
```

---

## Troubleshooting

### Common Issues

#### 1. "Python not found"
**Solution**: Add Python to PATH or use full path:
```powershell
C:\Users\YourName\AppData\Local\Programs\Python\Python310\python.exe
```

#### 2. "pip not found"
**Solution**: 
```powershell
python -m pip install --upgrade pip
```

#### 3. "Permission denied" when installing packages
**Solution**: Run PowerShell as Administrator or use:
```powershell
pip install --user package_name
```

#### 4. Virtual environment activation fails
**Solution**: Enable script execution:
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

#### 5. Telegram bot not receiving messages
**Checklist**:
- [ ] Bot token is correct
- [ ] Started chat with bot (sent at least one message)
- [ ] Chat ID is correct (use /getUpdates to verify)
- [ ] Internet connection working

#### 6. "Module not found" errors
**Solution**: 
```powershell
# Make sure you're in virtual environment
.\venv\Scripts\activate

# Reinstall requirements
pip install -r requirements.txt
```

#### 7. YAML parsing errors
**Common causes**:
- Incorrect indentation (must use spaces, not tabs)
- Missing colon after keys
- Unquoted special characters

**Solution**: Use YAML validator: http://www.yamllint.com/

#### 8. API rate limits
**Solution**: Check rate limits in config files and adjust fetch intervals

---

## Next Steps

After completing this setup:

1. ✅ Review **03_CONFIGURATION.md** for detailed configuration options
2. ✅ Read **04_ABSTRACTION_LAYER_DESIGN.md** to understand the architecture
3. ✅ Follow **05_COMPONENT_SPECIFICATIONS.md** to implement components
4. ✅ Set up logging per **06_LOGGING_AND_ERROR_HANDLING.md**
5. ✅ Start development using **07_DEVELOPMENT_WORKFLOW.md**

---

## Quick Reference

### Activate Virtual Environment
```powershell
.\venv\Scripts\activate
```

### Install New Package
```powershell
pip install package_name
pip freeze > requirements.txt
```

### Run Tests
```powershell
python test_telegram.py
python test_config.py
python test_apis.py
```

### Start Dashboard (once implemented)
```powershell
streamlit run src/dashboard/app.py
```

### Check Logs
```powershell
Get-Content logs\info.log -Tail 50
```

---

**Document Version**: 1.0  
**Last Updated**: 2025-10-15  
**Status**: Ready for Use

