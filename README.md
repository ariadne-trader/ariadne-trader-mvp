# ariadne-trader-mvp
# Ariadne Trader MVP

AI-powered cryptocurrency trading application with technical analysis and automated trading capabilities.

## 🎯 Features

- **Artificial Intelligence Analysis**: Using advanced AI models to analyze the market
- **Technical Analysis**: Calculating RSI, MACD, EMA, and other indicators
- **Auto Trading**: Automatically executing trades based on AI signals
- **Two trading modes**: Demo Mode (risk-free trading) and Live Mode (real trading)
- **Exchange Support**: Binance, Bybit, OKX, and KuCoin
- **Multiple Trading Strategies**: Conservative, Balanced, Aggressive, Scalper, and Custom
- **Comprehensive Risk Management**: Stop Loss, Take Profit, Trailing Stop, and more

## 🛠️ Prerequisites

- Python 3.9 or higher
- pip package manager
- Git (optional, for cloning the repository)

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/ariadne-trader/ariadne-trader-mvp.git
cd ariadne-trader-mvp
```

### 2. Set up the virtual environment

#### On Windows:
```bash
setup_env.bat
```

#### On macOS/Linux:
```bash
chmod +x setup_env.sh
./setup_env.sh
```

This will create a virtual environment and install all required dependencies.

### 3. Configure API keys

1. Navigate to the `config` directory
2. Open `config.yaml` and update your exchange credentials:

```yaml
exchange:
  name: "binance"  # Options: binance, bybit, okx, kucoin
  testnet: true    # Set to false for live trading
  credentials:
    api_key: "YOUR_API_KEY_HERE"
    secret_key: "YOUR_SECRET_KEY_HERE"
```

For OKX, you need to add:
```yaml
    password: "YOUR_OKX_PASSWORD_HERE"
```

For KuCoin, you need to add:
```yaml
    passphrase: "YOUR_KUCOIN_PASSPHRASE_HERE"
```

## 🔧 Configuration

The application is configured through `config/config.yaml`. Key configuration options:

- `exchange`: Set your preferred exchange and API credentials
- `trading`: Configure trading parameters like position size limits
- `strategy`: Select between conservative, balanced, aggressive, scalper, or custom strategies
- `symbols`: List of trading pairs to monitor
- `timeframe`: Candlestick period for analysis (e.g., "1h", "15m", "1d")
- `risk_management`: Set stop loss, take profit, and trailing stop parameters

## 🚀 Usage

After setting up the environment and configuring your settings:

```bash
python src/main.py
```

The application will:
1. Connect to your selected exchange
2. Monitor the specified trading pairs
3. Apply your chosen trading strategy
4. Execute trades based on technical analysis and AI signals
5. Manage risk according to your configuration

## 📊 Analytical Features

- Real-time price displays
- Interactive price charts
- Instant Profit/Loss calculation
- Comprehensive trading reports
- Full trading history
- AI Chain of Thought display

## ⚙️ Trading Strategies

### Conservative
- Low risk, suitable for beginners
- Focuses on well-established signals
- Longer timeframes

### Balanced
- Medium risk, recommended for most users
- Combines various indicators
- Moderate timeframes

### Aggressive
- High risk, for professionals
- More frequent trading
- Shorter timeframes

### Scalper
- Fast, short-term trades
- Takes advantage of small price movements
- Requires active monitoring

### Custom
- Full parameter customization
- Allows fine-tuning all settings

## 🛡️ Security Features

- Stop Loss and Take Profit
- Trailing Stop
- Advanced Risk Management
- Portfolio Diversification
- Limit on Number of Simultaneous Positions

## 🧪 Testing

To run the test suite:

```bash
pytest tests/
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Make your changes
4. Run the tests (`pytest`)
5. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
6. Push to the branch (`git push origin feature/AmazingFeature`)
7. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

## 📞 Support

If you have any questions or need help, please open an issue in the repository.
