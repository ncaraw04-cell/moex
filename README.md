# MOEX ISS API

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Python Version](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![PyPI version](https://badge.fury.io/py/moex.svg)](https://badge.fury.io/py/moex)

Python client for Moscow Exchange (MOEX) Informational & Statistical Server (ISS) API.

## Description

This package provides a convenient interface to load data from the official [MOEX ISS API](https://iss.moex.com/iss/reference/). It includes several pre-implemented functions for querying information about traded securities and their historical quotes, with results directly convertible to pandas DataFrames.

The functionality is based on a universal client that allows making arbitrary requests to MOEX ISS, so the list of available query functions can be easily extended.

## Features

- Pre-implemented queries for:
  - Securities reference information
  - Security search and description
  - Market and board candle data
  - Historical quotes
  - Index tickers and history
  - Dividends information
- Universal `ISSClient` for custom queries
- Direct integration with pandas DataFrames
- Session-based requests for efficient API communication

## Installation

```bash
pip install moex
```

**Requirements:**
- Python >= 3.10
- requests >= 2.31.0
- pandas >= 2.0.0

## Quick Start

### Get Historical Quotes

Example: Get historical data for SNGSP in TQBR mode:

```python
import requests
import moex
import pandas as pd

with requests.Session() as session:
    data = moex.get_board_history(session, 'SNGSP')
    df = pd.DataFrame(data)
    df.set_index('TRADEDATE', inplace=True)
    print(df.head())
```

### Search for Securities

```python
import requests
import moex

with requests.Session() as session:
    securities = moex.find_securities(session, 'GAZP')
    df = pd.DataFrame(securities)
    print(df)
```

### Custom Queries with ISSClient

You can make any custom request using the `ISSClient`:

```python
import requests
import moex
import pandas as pd

request_url = 'https://iss.moex.com/iss/engines/stock/markets/shares/boards/TQBR/securities.json'
arguments = {'securities.columns': 'SECID,REGNUMBER,LOTSIZE,SHORTNAME'}

with requests.Session() as session:
    iss = moex.ISSClient(session, request_url, arguments)
    data = iss.get()
    df = pd.DataFrame(data['securities'])
    df.set_index('SECID', inplace=True)
    print(df.head())
```

## Available Functions

- `get_reference()` - Get reference information
- `find_securities()` - Search for securities
- `find_security_description()` - Get security description
- `get_market_candle_borders()` - Get market candle borders
- `get_board_candle_borders()` - Get board candle borders
- `get_market_candles()` - Get market candles
- `get_board_candles()` - Get board candles
- `get_board_dates()` - Get board trading dates
- `get_board_securities()` - Get securities for a board
- `get_market_history()` - Get market history
- `get_board_history()` - Get board history
- `get_index_tickers()` - Get index tickers
- `get_index_history()` - Get index history
- `get_indexes_info()` - Get indexes information
- `get_dividends()` - Get dividends information

## Documentation

For more detailed information, see:

- [MOEX ISS API Reference](https://iss.moex.com/iss/reference/)
- [MOEX Developer Guide](https://fs.moex.com/files/6523)

## Development

### Install from Source

```bash
git clone https://github.com/yourusername/moex.git
cd moex
poetry install
```

### Run Tests

```bash
poetry run pytest
```

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request or open an Issue if you find a bug or have a feature request.

## Author

Sergey Kikevich <sergey@rostsber.ru>
