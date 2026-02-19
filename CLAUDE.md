# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an experimental AI trading system that orchestrates 59+ specialized AI agents to analyze markets, execute strategies, and manage risk across cryptocurrency markets (Solana and HyperLiquid perpetuals). The project uses a modular agent architecture with unified LLM provider abstraction supporting Claude, GPT-4, DeepSeek, Groq, Gemini, xAI (Grok), OpenRouter (200+ models), and local Ollama models.

## Key Development Commands

### Environment Setup
```bash
# Use existing conda environment (DO NOT create new virtual environments)
conda activate tflow

# Install/update dependencies
pip install -r requirements.txt

# IMPORTANT: Update requirements.txt every time you add a new package
pip freeze > requirements.txt
```

### Running the System
```bash
# Run main orchestrator (controls multiple agents)
python src/main.py

# Run individual agents standalone
python src/agents/trading_agent.py
python src/agents/risk_agent.py
python src/agents/rbi_agent.py
python src/agents/chat_agent.py
# ... any agent in src/agents/ can run independently
```

### Backtesting
```bash
# Use backtesting.py library with pandas_ta or talib for indicators
# Sample OHLCV data available at:
# src/data/BTC-USD-15m.csv  (local)
# /Users/md/Dropbox/dev/github/moon-dev-ai-agents-for-trading/src/data/rbi/BTC-USD-15m.csv
```

## Architecture Overview

### Core Structure
```
src/
├── agents/                  # 59+ specialized AI agents (target: each <800 lines)
├── models/                  # LLM provider abstraction (ModelFactory pattern)
├── strategies/              # User-defined trading strategies
├── scripts/                 # Standalone utility scripts
├── data/                    # Agent outputs, memory, analysis results
├── config.py                # Global configuration (positions, risk limits, API settings)
├── main.py                  # Main orchestrator for multi-agent loop
├── exchange_manager.py      # Unified Solana/HyperLiquid trading interface
├── nice_funcs.py            # ~1,183 lines of shared Solana trading utilities
├── nice_funcs_hyperliquid.py # ~924 lines of HyperLiquid-specific utilities
├── nice_funcs_extended.py   # ~851 lines of extended trading utilities
├── nice_funcs_aster.py      # ~837 lines of Aster exchange utilities
└── ezbot.py                 # Legacy trading controller
```

### Agent Ecosystem (59+ agents)

**Core Trading**: `trading_agent`, `strategy_agent`, `risk_agent`, `copybot_agent`
**Market Analysis**: `sentiment_agent`, `whale_agent`, `funding_agent`, `funding_agent_2`, `liquidation_agent`, `chartanalysis_agent`, `volume_agent`, `new_or_top_agent`
**Arbitrage**: `fundingarb_agent`, `listingarb_agent`
**Content Creation**: `chat_agent`, `chat_agent_ad`, `chat_agent_og`, `clips_agent`, `realtime_clips_agent`, `shortvid_agent`, `tweet_agent`, `video_agent`, `tiktok_agent`, `phone_agent`, `stream_agent`
**Strategy Development (RBI)**: `rbi_agent`, `rbi_agent_v2`, `rbi_agent_v2_simple`, `rbi_agent_v3`, `rbi_agent_pp`, `rbi_agent_pp_multi`, `rbi_batch_backtester`, `backtest_runner`, `research_agent`, `code_runner_agent`
**Web & Data**: `websearch_agent`, `scraper_agent`, `coingecko_agent`
**Prediction Markets**: `polymarket_agent`, `polymarket_websearch_agent`
**Blockchain**: `solana_agent`, `tx_agent`, `sniper_agent`
**Specialized**: `million_agent`, `housecoin_agent`, `swarm_agent`, `focus_agent`, `prompt_agent`, `compliance_agent`, `giveaway_agent`, `demo_countdown`, `chat_question_generator`, `clean_ideas`

Each agent can run independently or as part of the main orchestrator loop.

### Exchange Manager

**`src/exchange_manager.py`**: Unified interface for both Solana and HyperLiquid trading.

```python
from src.exchange_manager import ExchangeManager

em = ExchangeManager()  # Uses config.EXCHANGE automatically
em.market_buy(symbol_or_token, usd_amount)
em.market_sell(symbol_or_token, usd_amount_or_percent)
em.get_position(symbol_or_token)
em.close_position(symbol_or_token)
em.get_all_positions()
em.get_account_value()
em.set_leverage(symbol, leverage)  # HyperLiquid only
```

Agents that support both exchanges should extend `BaseAgent` with `use_exchange_manager=True`:
```python
from src.agents.base_agent import BaseAgent

class MyAgent(BaseAgent):
    def __init__(self):
        super().__init__('my_agent', use_exchange_manager=True)
        # self.em is now an ExchangeManager instance
```

### LLM Integration (Model Factory)

Located at `src/models/model_factory.py` and `src/models/README.md`

**Supported Providers**: Anthropic Claude, OpenAI, DeepSeek, Groq, Google Gemini, xAI (Grok), OpenRouter (200+ models), Ollama (local)

**Default Models per Provider**:
| Provider | Default Model |
|----------|--------------|
| `claude` | `claude-3-5-haiku-latest` |
| `openai` | `gpt-4o` |
| `groq` | `mixtral-8x7b-32768` |
| `gemini` | `gemini-2.5-flash` |
| `deepseek` | `deepseek-reasoner` |
| `xai` | `grok-4-fast-reasoning` |
| `openrouter` | `google/gemini-2.5-flash` |
| `ollama` | `llama3.2` |

**Key Pattern**:
```python
from src.models.model_factory import model_factory

# Get model instance
model = model_factory.get_model('claude')           # Default Claude model
model = model_factory.get_model('deepseek')         # Reasoning tasks
model = model_factory.get_model('groq')             # Fast inference
model = model_factory.get_model('xai')              # Grok 4 with reasoning
model = model_factory.get_model('openrouter', 'anthropic/claude-3-5-sonnet')  # 200+ models

# Generate response
response = model.generate_response(
    system_prompt="You are a trading analyst.",
    user_content="Analyze this market...",
    temperature=0.7,
    max_tokens=1024
)
```

**Note**: `model_factory` is a pre-initialized singleton in `src/models/model_factory.py`. Import and use directly.

### Configuration Management

**Primary Config**: `src/config.py`

Key settings:
- `EXCHANGE`: Active exchange - `'solana'` or `'hyperliquid'`
- `MONITORED_TOKENS`: Solana token addresses to trade
- `HYPERLIQUID_SYMBOLS`: Symbols for HyperLiquid perps (`['BTC', 'ETH', 'SOL']`)
- `HYPERLIQUID_LEVERAGE`: Default leverage (1-50)
- Position sizing: `usd_size`, `max_usd_order_size`, `slippage`
- Risk management: `CASH_PERCENTAGE`, `MAX_POSITION_PERCENTAGE`, `MAX_LOSS_USD`, `MAX_GAIN_USD`, `MINIMUM_BALANCE_USD`
- Agent behavior: `SLEEP_BETWEEN_RUNS_MINUTES`
- AI settings: `AI_MODEL`, `AI_MAX_TOKENS`, `AI_TEMPERATURE`
- Clips: `REALTIME_CLIPS_ENABLED`, `REALTIME_CLIPS_AI_MODEL`, etc.

```python
from src.config import get_active_tokens  # Returns tokens for active exchange

# Switch exchange
EXCHANGE = 'hyperliquid'  # or 'solana'
```

**Environment Variables**: `.env` (see `.env_example`)

Trading APIs:
- `BIRDEYE_API_KEY` - Solana token data
- `MOONDEV_API_KEY` - Custom Moon Dev signals
- `COINGECKO_API_KEY` - Token metadata

AI Services:
- `ANTHROPIC_KEY` - Claude models
- `OPENAI_KEY` - GPT-4 models
- `DEEPSEEK_KEY` - DeepSeek models
- `GROQ_API_KEY` - Groq inference
- `GEMINI_KEY` - Google Gemini
- `GROK_API_KEY` - xAI Grok models
- `OPENROUTER_API_KEY` - 200+ models via OpenRouter
- `ELEVENLABS_API_KEY` - Voice synthesis

Blockchain:
- `SOLANA_PRIVATE_KEY` - Solana wallet key
- `HYPER_LIQUID_KEY` - HyperLiquid ETH private key
- `RPC_ENDPOINT` - Helius RPC endpoint

Other:
- `YOUTUBE_API_KEY`, `TWITTER_USERNAME/EMAIL/PASSWORD`, `TWILIO_*` (phone agent)
- `ASTER_API_KEY/SECRET`, `X10_API_KEY` - Additional exchange APIs

### Shared Utilities

**`src/nice_funcs.py`** (~1,183 lines): Core Solana trading functions
- Data: `token_overview()`, `token_price()`, `get_position()`, `get_ohlcv_data()`
- Trading: `market_buy()`, `market_sell()`, `chunk_kill()`, `open_position()`, `ai_entry()`
- Analysis: Technical indicators, PnL calculations, rug pull detection
- Wallet: `fetch_wallet_holdings_og()`, `get_token_balance_usd()`

**`src/nice_funcs_hyperliquid.py`** (~924 lines): HyperLiquid perpetuals
- Trading: `market_buy()`, `market_sell()`, `kill_switch()`, `set_leverage()`
- Data: `get_position()`, `get_all_positions()`, `get_current_price()`, `get_account_value()`

**`src/nice_funcs_extended.py`** (~851 lines): Extended trading utilities

**`src/nice_funcs_aster.py`** (~837 lines): Aster exchange utilities

**`src/agents/api.py`**: `MoonDevAPI` class for custom Moon Dev API endpoints
- `get_liquidation_data()`, `get_funding_data()`, `get_oi_data()`, `get_copybot_follow_list()`

### Data Flow Pattern

```
Config/Input → Agent Init → API Data Fetch → Data Parsing →
LLM Analysis (via ModelFactory) → Decision Output →
Result Storage (CSV/JSON in src/data/) → Optional Trade Execution
```

### Documentation

Per-agent documentation lives in `docs/`:
- `docs/trading_agent.md`, `docs/risk_agent.md`, `docs/rbi_agent.md`, etc.
- `docs/exchange_manager_migration.md` - Guide for migrating agents to ExchangeManager
- `docs/hyperliquid_quickstart.md` - HyperLiquid setup guide
- `docs/openrouter.md` - OpenRouter model access guide

## Development Rules

### File Management
- **Keep files under 800 lines** - if longer, split into new files and update README
- **DO NOT move files without asking** - you can create new files but no moving
- **NEVER create new virtual environments** - use existing `conda activate tflow`
- **Update requirements.txt** after adding any new package (`pip freeze > requirements.txt`)

### Backtesting
- Use `backtesting.py` library (NOT their built-in indicators)
- Use `pandas_ta` or `talib` for technical indicators instead
- Local sample data: `src/data/BTC-USD-15m.csv` and `src/data/ETH-USD-15m.csv`

### Code Style
- **No fake/synthetic data** - always use real data or fail the script
- **Minimal error handling** - user wants to see errors, not over-engineered try/except blocks
- **No API key exposure** - never show keys from `.env` in output
- Use `termcolor.cprint()` for color-coded console output

### Agent Development Pattern

When creating new agents:
1. Optionally inherit from `BaseAgent` in `src/agents/base_agent.py`
2. Use `model_factory.get_model()` from `src/models/model_factory.py` for LLM access
3. Store outputs in `src/data/[agent_name]/`
4. Make agent independently executable (standalone script with `if __name__ == "__main__":`)
5. Add configuration to `config.py` if needed
6. Follow naming: `[purpose]_agent.py`
7. Add documentation to `docs/[agent_name].md`

### Testing Strategies

Place strategy definitions in `src/strategies/` folder:
```python
class YourStrategy(BaseStrategy):
    name = "strategy_name"
    description = "what it does"

    def generate_signals(self, token_address, market_data):
        return {
            "action": "BUY"|"SELL"|"NOTHING",
            "confidence": 0-100,
            "reasoning": "explanation"
        }
```

## Important Context

### Risk-First Philosophy
- Risk Agent runs first in main loop before any trading decisions
- Configurable circuit breakers (`MAX_LOSS_USD`, `MINIMUM_BALANCE_USD`, `MAX_GAIN_USD`)
- AI confirmation for position-closing decisions (configurable via `USE_AI_CONFIRMATION`)
- USD-based or percentage-based limits (controlled by `USE_PERCENTAGE`)

### Exchange Support
- **Solana** (spot trading): Primary exchange for meme coins and Solana ecosystem tokens
- **HyperLiquid** (perpetuals): BTC, ETH, SOL with configurable leverage (1-50x)
- Switch via `EXCHANGE` in `config.py` - `ExchangeManager` handles the rest

### Data Sources
1. **BirdEye API** - Solana token data (price, volume, liquidity, OHLCV)
2. **Moon Dev API** - Custom signals (liquidations, funding rates, OI, copybot data)
3. **CoinGecko API** - 15,000+ token metadata, market caps, sentiment
4. **Helius RPC** - Solana blockchain interaction

### Autonomous Execution
- Main loop runs every 15 minutes by default (`SLEEP_BETWEEN_RUNS_MINUTES`)
- Agents handle errors gracefully and continue execution
- Keyboard interrupt for graceful shutdown
- All agents log to console with color-coded output (termcolor)

### AI-Driven Strategy Generation (RBI Agent Suite)

The Research-Backtest-Implement (RBI) pipeline has multiple versions:

1. **`rbi_agent.py`** - Original: YouTube URL/PDF → DeepSeek-R1 → backtesting.py code
2. **`rbi_agent_v2.py`** / **`rbi_agent_v2_simple.py`** - Improved version
3. **`rbi_agent_v3.py`** - Latest iteration with enhanced feedback loops
4. **`rbi_agent_pp.py`** / **`rbi_agent_pp_multi.py`** - Parallel processing variants
5. **`rbi_batch_backtester.py`** - Batch testing multiple strategies
6. **`backtest_runner.py`** - Standalone backtest execution

Cost: ~$0.027 per backtest execution using DeepSeek-R1.

### Swarm Agent
`swarm_agent.py` enables multi-agent coordination where multiple LLM instances collaborate on analysis tasks. See `docs/swarm_agent.md`.

### Prediction Markets
`polymarket_agent.py` and `polymarket_websearch_agent.py` enable trading on Polymarket prediction markets with web search capabilities.

## Common Patterns

### Adding New Agent
```python
# src/agents/my_agent.py
import sys
import os
from pathlib import Path
from termcolor import cprint
from dotenv import load_dotenv

project_root = str(Path(__file__).parent.parent.parent)
if project_root not in sys.path:
    sys.path.append(project_root)

load_dotenv()

from src.models.model_factory import model_factory
from src.agents.base_agent import BaseAgent  # optional

class MyAgent(BaseAgent):
    def __init__(self):
        super().__init__('my_agent', use_exchange_manager=False)
        self.model = model_factory.get_model('claude')

    def run(self):
        # agent logic here
        pass

if __name__ == "__main__":
    agent = MyAgent()
    agent.run()
```

### Switching AI Models
Edit `config.py`:
```python
AI_MODEL = "claude-3-5-haiku-latest"  # Fast, cheap (default)
# AI_MODEL = "claude-3-sonnet-20240229"  # Balanced
# AI_MODEL = "claude-3-opus-20240229"  # Most powerful
```

Or use different models per agent via ModelFactory:
```python
from src.models.model_factory import model_factory

model = model_factory.get_model('deepseek')         # Reasoning tasks (~$0.027/backtest)
model = model_factory.get_model('groq')             # Fast inference (free tier)
model = model_factory.get_model('xai')              # Grok 4 (2M context, cheap)
model = model_factory.get_model('openrouter', 'meta-llama/llama-3.1-405b-instruct')
model = model_factory.get_model('ollama', 'llama3.2')  # 100% local, free
```

### Reading Market Data
```python
from src.nice_funcs import token_overview, get_ohlcv_data, token_price

# Get comprehensive token data
overview = token_overview(token_address)

# Get price history
ohlcv = get_ohlcv_data(token_address, timeframe='1H', days_back=3)

# Get current price
price = token_price(token_address)
```

### Multi-Exchange Pattern
```python
from src.exchange_manager import ExchangeManager
from src.config import EXCHANGE, get_active_tokens

em = ExchangeManager()          # Uses config.EXCHANGE
tokens = get_active_tokens()    # Returns right list for active exchange

for token in tokens:
    position = em.get_position(token)
    if position['has_position']:
        em.close_position(token)
```

## Project Philosophy

This is an **experimental, educational project** demonstrating AI agent patterns through algorithmic trading:
- No guarantees of profitability (substantial risk of loss)
- Open source and free for learning
- YouTube-driven development with regular updates
- Community-supported via Discord
- No token associated with project (avoid scams)

The goal is to democratize AI agent development and show practical multi-agent orchestration patterns that can be applied beyond trading.

Community links (from docs):
- YouTube: [@moondevonyt](https://www.youtube.com/@moondevonyt)
- GitHub: moon-dev-ai-agents-for-trading
