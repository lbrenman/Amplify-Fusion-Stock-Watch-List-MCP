# Amplify Fusion Stock Watch List MCP

An MCP Server demonstration implemented in Amplify Fusion for checking a stock watch list

* Leverages the services in the [Amplify Fusion Stock Watch List API](https://github.com/lbrenman/ai-stockquote-fh)
* Requires a [Finnhub](https://finnhub.io/) API Key and a Postgres Server
* MCP Server API Key is used as userid for Database so each user can manage their own watchlist, of up to 10 symbols, if their API Key is from a unique Fusion API App

Current tools:

* **AddSymbolToStockWatchList** - Add a stock symbol to my watch list (max 10, no duplicates)
* **GetStockQuote** - Get stock quote based on symbol
* **GetStockWatchList** - Get my stock watch list
* **GetStockWatchListSymbols** - Get stock watch list symbols
* **RemoveSymbolFromStockWatchList** - Remove symbol from stock watch list
* **RemoveAllSymbolsFromStockWatchList** - Remove all symbols from stock watch list

## Postgres Details

```sql
CREATE TABLE watchlist (
  id              SERIAL PRIMARY KEY,
  symbol          VARCHAR(100) NOT NULL,
  userid          VARCHAR(100) NOT NULL,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Prompts

### Viewing Your Watchlist

#### Getting the Full Watchlist

| Prompt | Tool Used |
|--------|-----------|
| "Get my watch list" | `GetStockWatchList` |
| "Get my watchlist" | `GetStockWatchList` |
| "Show my watchlist" | `GetStockWatchList` |
| "What stocks am I watching?" | `GetStockWatchList` |
| "Get my updated watch list in a fancy table" | `GetStockWatchList` |
| "Get watchlist in a nice table with red and green icons" | `GetStockWatchList` |

#### Getting Watchlist Symbols Only

| Prompt | Tool Used |
|--------|-----------|
| "Get my watchlist symbols" | `GetStockWatchListSymbols` |
| "Get my watch list symbols" | `GetStockWatchListSymbols` |
| "Get watch list symbols" | `GetStockWatchListSymbols` |
| "Get my wathclist symbols" | `GetStockWatchListSymbols` |
| "What symbols are in my watchlist?" | `GetStockWatchListSymbols` |
| "List my watchlist symbols" | `GetStockWatchListSymbols` |
| "Retrieve symbols" | `GetStockWatchListSymbols` |

---

### Adding Stocks to Your Watchlist

#### Single Stock Additions

| Prompt | Tool Used |
|--------|-----------|
| "Add Amazon to my watch list" | `AddSymbolToStockWatchList` |
| "Amazon" (in context of adding) | `AddSymbolToStockWatchList` |
| "Add AMZN" | `AddSymbolToStockWatchList` |
| "Add T to my watch list and get my updated watch list symbols" | `AddSymbolToStockWatchList` |
| "Add Verizon" | `AddSymbolToStockWatchList` |
| "Add VZ" | `AddSymbolToStockWatchList` |
| "Add Texas Instruments" | `AddSymbolToStockWatchList` |
| "Add TXN" | `AddSymbolToStockWatchList` |
| "Add Intel" | `AddSymbolToStockWatchList` |
| "Add at&t" | `AddSymbolToStockWatchList` |
| "Add T" | `AddSymbolToStockWatchList` |

#### Batch Stock Additions

| Prompt | Tool Used |
|--------|-----------|
| "Add the top 5 invesco qqq symbols to my list" | `AddSymbolToStockWatchList` (called 5 times) |
| "Add 6 of the top invesco qqq holdings to my watch list" | `AddSymbolToStockWatchList` (called 6 times) |
| "Add today's US stock market biggest gainers to my wathclist" | `AddSymbolToStockWatchList` (called multiple times) |
| "Add texas instruments and retrieve symbols" | `AddSymbolToStockWatchList` + `GetStockWatchListSymbols` |

#### Stock Addition with Context

| Prompt | Tool Used |
|--------|-----------|
| "Add T to my watch list and get my updated watch list symbols" | `AddSymbolToStockWatchList` + `GetStockWatchListSymbols` |

---

### Removing Stocks from Your Watchlist

#### Single Stock Removals

| Prompt | Tool Used |
|--------|-----------|
| "Remove amazon" | `RemoveSymbolFromStockWatchList` |
| "Remove AMZN" | `RemoveSymbolFromStockWatchList` |
| "Remove Verizon" | `RemoveSymbolFromStockWatchList` |
| "Remove Verizon and add Amazon" | `RemoveSymbolFromStockWatchList` + `AddSymbolToStockWatchList` |

#### All Stock Symbols Removal

| Prompt | Tool Used |
|--------|-----------|
| "Clear my watch list" | `RemoveAllSymbolsFromStockWatchList` |

#### Batch Removals

| Prompt | Tool Used |
|--------|-----------|
| "Remove watchlist symbols starting with A" | `RemoveSymbolFromStockWatchList` (called multiple times) |

---

### Getting Stock Quotes

#### Single Stock Quotes

| Prompt | Tool Used |
|--------|-----------|
| "Get stock quote for amazon" | `GetStockQuote` |
| "Get stock qupte for amazon" | `GetStockQuote` |
| "Get a stock quote for texas instruments" | `GetStockQuote` |
| "Get quote for apple and tesla" | `GetStockQuote` (called 2 times) |
| "Get a stock quote for [symbol]" | `GetStockQuote` |

#### Multiple Stock Quotes

| Prompt | Tool Used |
|--------|-----------|
| "Get quote to apple and tesla" | `GetStockQuote` (called 2 times) |
| "Get quotes for [symbol1] and [symbol2]" | `GetStockQuote` (called multiple times) |
| "Get current quotes for all stocks in watchlist" | `GetStockQuote` (called for each symbol) |
| "All" (in response to asking for quotes on watchlist) | `GetStockQuote` (called for each symbol) |

---

### Combined Operations

#### View & Add

| Prompt | Tool Used |
|--------|-----------|
| "Get stock watch list → Amazon → Both" | `GetStockWatchList` → `AddSymbolToStockWatchList` → `GetStockQuote` + `GetStockWatchList` |

#### Add & Remove

| Prompt | Tool Used |
|--------|-----------|
| "Remove verizon and add amazon" | `RemoveSymbolFromStockWatchList` + `AddSymbolToStockWatchList` |

#### View & Quote

| Prompt | Tool Used |
|--------|-----------|
| "Get my watch list → All" | `GetStockWatchList` → `GetStockQuote` (for each symbol) |