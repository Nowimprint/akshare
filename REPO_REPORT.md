# AKShare Repository Analysis Report

## 1. Project Overview
**AKShare** is an elegant and simple financial data interface library for Python, designed to simplify the process of fetching financial data from various sources. It aims to provide data for stocks, futures, options, funds, bonds, foreign exchange, cryptocurrencies, and macroeconomic indicators. The project follows the philosophy of "Write less, get more!" and provides a unified interface for data collection, cleaning, and downloading.

## 2. Technology Stack
The project is primarily built with **Python** and relies on several key libraries:
- **Data Manipulation**: `pandas`, `numpy`
- **Networking**: `requests`, `curl_cffi`, `urllib3`
- **Data Parsing**: `beautifulsoup4`, `lxml`, `html5lib`, `jsonpath`, `demjson` (custom version in utils)
- **Execution Environments**: `py-mini-racer` (for executing JavaScript during data decryption)
- **Utilities**: `tqdm` (progress bars), `tabulate`, `openpyxl`, `xlrd`
- **Code Quality**: `ruff` (formatting and linting), `pre-commit`

## 3. High-Level Directory Structure
The repository is organized as follows:
- `akshare/`: The core package containing all data modules.
    - `stock/`, `futures/`, `option/`, `bond/`, `fund/`, `index/`: Domain-specific data modules.
    - `economic/`: Macroeconomic data.
    - `fx/`, `crypto/`, `currency/`: Foreign exchange and cryptocurrency data.
    - `air/`, `movie/`, `other/`: Alternative data (air quality, box office, etc.).
    - `utils/`: Common utility functions, request handlers, and decryption tools.
    - `datasets.py`: Data loading utilities.
- `docs/`: Extensive documentation in Markdown and reStructuredText formats.
- `tests/`: Test suite for verifying data interfaces.
- `assets/`: Images and static assets.
- `Dockerfile`, `Dockerfile-Jupyter`: Docker configurations for deployment and research.
- `setup.py`, `pyproject.toml`: Package configuration and dependency management.

## 4. Data Coverage

### 4.1 Stock Data (`akshare/stock/`, `akshare/stock_feature/`, `akshare/stock_fundamental/`)
- **A-Shares**: Real-time spots, historical daily/weekly/monthly data (with adjustment factors), minute-level data. Coverage includes Shanghai, Shenzhen, and Beijing exchanges.
- **Hong Kong & US Stocks**: Real-time and historical data from Sina and Eastmoney.
- **Fundamental Data**: Financial statements (Balance Sheet, Profit Statement, Cash Flow), key financial indicators, dividend history, and IPO details.
- **Market Features**: Margin trading, Northbound/Southbound capital flows, shareholder information, and real-time rankings.

### 4.2 Futures Data (`akshare/futures/`, `akshare/futures_derivative/`)
- **Domestic Exchanges**: Comprehensive coverage of SHFE, DCE, CZCE, INE, and GFEX.
- **Data Types**: Daily settlement prices, historical bar data, contract specifications, warehouse receipts, and delivery details.
- **Market Sentiment**: Position rankings (COT data), roll yields, and inventory levels.

### 4.3 Option Data (`akshare/option/`)
- **Commodity Options**: Coverage for major commodities on DCE, CZCE, SHFE, and GFEX.
- **Financial Options**: CSI 300 index options, SSE 50 ETF options, etc.
- **Greeks & Volatility**: Implied volatility and option greeks (Delta, Gamma, etc.) from various sources.

### 4.4 Bond Data (`akshare/bond/`)
- **Government & Corporate Bonds**: Yield curves, spot quotes, and transaction data.
- **Convertible Bonds**: Daily rankings, profile details, and adjustment logs from Jisilu and Eastmoney.
- **Interbank Market**: Debt data from NAFMII and China Money.

### 4.5 Fund Data (`akshare/fund/`)
- **Open-end Funds**: Net values, rankings, and manager information.
- **ETFs & LOFs**: Real-time and historical price data from Sina and Eastmoney.
- **Private Funds**: Information disclosure from AMAC (Asset Management Association of China).

### 4.6 Macroeconomic Data (`akshare/economic/`)
- **China Macro**: GDP, CPI, PPI, PMI, Money Supply (M2), Foreign Exchange Reserves, and more from NBS and Jin10.
- **Global Macro**: Major indicators for US, Eurozone, Japan, UK, Germany, etc.
- **Interest Rates**: LPR (Loan Prime Rate), Shibor, and central bank interest rates globally.

## 5. Specialized & Alternative Data

### 5.1 Alternative Data (`akshare/air/`, `akshare/movie/`, `akshare/event/`)
- **Air Quality**: Historical and real-time AQI data for major Chinese cities from Zhenqi and AQI Study.
- **Box Office**: Real-time, daily, weekly, and monthly movie box office rankings from Endata.
- **Public Events**: Population migration scale and details from Baidu Migration during major events (e.g., Spring Festival, COVID-19).

### 5.2 Specialized Modules (`akshare/fx/`, `akshare/crypto/`, `akshare/index/`)
- **Foreign Exchange**: Spot and forward rates, currency pairs, and central bank reference rates.
- **Cryptocurrency**: Historical prices and market data for Bitcoin and other major digital assets.
- **Indices**: A wide range of financial indices, including S&P 500, CSI 300, and specialized commodity indices.

## 6. Utilities and Infrastructure (`akshare/utils/`)
- **Network Requests**: Robust request handlers with retry mechanisms and proxy support in `akshare/utils/request.py`.
- **Decryption**: Dedicated tools for handling encrypted data sources, often using JavaScript execution via `py-mini-racer`.
- **Formatting**: progress bars via `tqdm` and data frame formatting tools.
- **Configuration**: Context management for tokens and global settings.

## 7. Quality Assurance and Testing
The project includes a `tests/` directory with scripts for verifying data interfaces.
### 7.1 Test Execution Results
Running `python -m pytest tests/test_func.py` yielded:
- **Environment**: Python 3.12.13, Pandas 3.0.1
- **Outcome**: 2 passed in 2.51s
- **Verified Functions**: `test_path_func` and `test_zipfile_func` from `akshare.datasets`.
