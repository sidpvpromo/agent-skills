# Changelog

All notable changes to the create-tradingview-watchlist skill.

## 1.0 — 2026-12-05

First public release.

- Converts an NSE stock dump (`.xlsx`, `.xls` or `.csv`) into a `.txt` watchlist that TradingView can import: exchange-prefixed, comma-separated, duplicates removed, source order kept, and split into parts above 1,000 symbols.
- Reads a `TV Code` column (exchange-prefixed) or, if no sheet has one, a `Symbol` column of TradingView tickers; all other columns are ignored. Ships a sample input (`assets/sample-dump-of-stocks.xlsx`) and a Supported input section.
- If more than one sheet has the column, it stops and asks which sheet to use instead of picking one.
- Warns about symbols containing '-', which TradingView writes differently (NSE's BAJAJ-AUTO is BAJAJ_AUTO on TradingView).
- Works in a normal Claude chat: delivery no longer names a specific file-sharing tool.
- The import reminder notes that TradingView's free Basic plan allows only 30 symbols per watchlist.
- Fixed: quote marks next to commas in a TV Code cell (e.g. `"NSE:A","NSE:B"`) no longer end up in the output.

Earlier versions were private and unnumbered.
