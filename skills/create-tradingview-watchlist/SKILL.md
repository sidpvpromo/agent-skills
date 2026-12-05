---
name: "create-tradingview-watchlist"
description: "Convert an NSE stock dump (.xlsx, .xls or .csv) into a TradingView-importable watchlist .txt. Use when turning a stock dump or screener export into a TradingView watchlist, or importing NSE symbols into TradingView."
license: Apache-2.0
metadata:
  author: "Siddharth Shah"
  version: "1.0"
---

# NSE stock dump → TradingView watchlist

Turns a weekly NSE stock dump (`.xlsx`, `.xls` or `.csv`) into a `.txt` file the user can import as a TradingView watchlist. **A bundled script does the entire transformation — do not clean, dedupe, prefix, or sort symbols by hand. Your job is only to locate the input, run the script, and deliver the result with its warnings.** This keeps the skill reliable on any model.

## Verified TradingView import spec (do not re-derive)
- File must be `.txt`.
- Symbols must carry the exchange prefix (e.g. `NSE:RELIANCE`) and be **comma-separated**.
- Max **1000 symbols** per watchlist on paid plans (the free Basic plan allows 30); larger lists must be split into separate files.
Source: TradingView support — How to import or export a watchlist; How many symbols can I add to the watchlist?; TradingView plan comparison.

## Supported input
The input needs one of two columns, with its header in row 1:
- **`TV Code`**: exchange-prefixed TradingView symbols (e.g. `NSE:RELIANCE`). Used whenever a sheet has it.
- **`Symbol`**: TradingView tickers for NSE stocks, without the exchange prefix (e.g. `RELIANCE`, `BAJAJ_AUTO`), as TradingView's stock screener exports them. Used only if no sheet has `TV Code`; the script adds `NSE:`. Symbols from NSE or a broker can differ from TradingView's: NSE's `BAJAJ-AUTO` is `BAJAJ_AUTO` on TradingView.

All other columns are optional and ignored. `assets/sample-dump-of-stocks.xlsx` shows a minimal input: a `Symbol` column, plus an `NSE Code` column (the formula `="NSE:"&Symbol&", "`) that the script does not read.
- **File types:** `.xlsx`, `.xls` or comma-separated `.csv`. For any other format, ask the user to save the file as one of these; do not convert it by hand.
- **Headers must be in row 1.** Title rows above the headers make the script stop with "no 'TV Code' or 'Symbol' column".
- **One sheet:** if more than one sheet has the column, the script stops and lists them; the user chooses (Step 3).

## Frozen decisions (already settled — do not re-ask)
- Symbol source: the **`TV Code`** column if any sheet has one (already exchange-prefixed); otherwise the **`Symbol`** column (TradingView tickers), prefixed `NSE:`. No other column is read.
- If more than one sheet has that column, **the user chooses the sheet**. Never pick one yourself.
- **Preserve source order** (dumps are usually ranked). No alphabetical sort.
- Remove duplicates, keeping first occurrence.
- **Comma-separated** output (the official spec).
- Delivery is **chat file only**: share every output file in the chat for the user to download. **Never write to Google Drive or other connected storage.**

## Steps
1. **Find the input.** Use the `.xlsx`, `.xls` or `.csv` file the user just uploaded (newest one under the uploads directory) or the path they gave. If none is present or several are ambiguous, ask which file.
2. **Write the script** below verbatim to `convert_watchlist.py` (do not edit it).
3. **Run it:** `python3 convert_watchlist.py "<input file>" "<output.txt>"`
   - Set `<output.txt>` to `/mnt/user-data/outputs/NSE_Watchlist_TradingView.txt` if that directory exists; otherwise use the working directory.
   - If a package is missing (pandas, openpyxl, or xlrd for `.xls`): `pip install pandas openpyxl xlrd --break-system-packages`.
   - If it stops because several sheets have the column (exit code 3), show the user the sheet names it lists, ask which one to use, and re-run with `--sheet "<sheet name>"`.
4. **Read the script's printed summary.** Report to the user: sheet used, rows read, duplicates removed, final symbol count, and the output file name(s). Surface any line beginning `WARNING:` plainly — especially the hyphenated-symbol and >1000-split warnings.
5. **Deliver** every output file as a downloadable file in the chat, using the environment's file-sharing tool. If the run split into parts, send all parts and tell the user each is a separate watchlist to import.
6. **Import reminder (one line):** in TradingView → Watchlist menu → Import list → select the `.txt` (the free Basic plan allows only 30 symbols per watchlist).

## Script (write verbatim)
```python
#!/usr/bin/env python3
"""Convert an NSE stock-dump (.xlsx, .xls or .csv) into a TradingView-importable watchlist .txt.
TradingView spec: .txt, exchange-prefixed symbols, COMMA-separated, max 1000/watchlist."""
import sys, re, argparse
import pandas as pd

LIMIT = 1000

def load_sheets(path):
    """Return {sheet name: DataFrame}. A .csv is treated as one sheet."""
    ext = path.rsplit(".", 1)[-1].lower() if "." in path else ""
    if ext == "csv":
        return {"(csv)": pd.read_csv(path, encoding="utf-8-sig", encoding_errors="replace")}
    if ext in ("xlsx", "xls"):
        try:
            return pd.read_excel(path, sheet_name=None)
        except ImportError as e:
            print(f"ERROR: cannot read .{ext} files here ({e}). Install the missing package "
                  "(xlrd for .xls, openpyxl for .xlsx) or re-save the file as .xlsx or .csv.", file=sys.stderr)
            sys.exit(2)
    print(f"ERROR: unsupported file type '.{ext}'. Use .xlsx, .xls or .csv.", file=sys.stderr)
    sys.exit(2)

def find_sheet(sheets, wanted=None):
    """Return (sheet, column type, candidate sheets). 'tv code' (exchange-prefixed) is used first;
    'symbol' only if no sheet has a TV Code column."""
    def cols(df):
        return [str(c).strip().lower() for c in df.columns]
    if wanted is not None:
        c = cols(sheets[wanted])
        coltype = "tv code" if "tv code" in c else ("symbol" if "symbol" in c else None)
        return wanted, coltype, [wanted]
    for key in ("tv code", "symbol"):
        cands = [name for name, df in sheets.items() if key in cols(df)]
        if cands:
            return cands[0], key, cands
    return next(iter(sheets)), None, []

def clean(val):
    return re.sub(r'^[\s"\',;]+|[\s"\',;]+$', "", str(val))

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("inp"); ap.add_argument("out")
    ap.add_argument("--exchange", default="NSE")
    ap.add_argument("--sheet", help="sheet to read, when more than one sheet has the column")
    args = ap.parse_args()

    sheets = load_sheets(args.inp)
    if args.sheet is not None and args.sheet not in sheets:
        print(f"ERROR: no sheet named '{args.sheet}'. Sheets: {', '.join(sheets)}", file=sys.stderr)
        sys.exit(2)
    sheet, coltype, cands = find_sheet(sheets, args.sheet)
    warnings = []
    if coltype is None:
        where = f"sheet '{sheet}'" if args.sheet is not None else "any sheet"
        print(f"ERROR: no 'TV Code' or 'Symbol' column found in {where}.", file=sys.stderr)
        sys.exit(2)
    if len(cands) > 1:
        label = "TV Code" if coltype == "tv code" else "Symbol"
        print(f"ERROR: {len(cands)} sheets have a '{label}' column: {', '.join(repr(c) for c in cands)}. "
              "Ask the user which sheet to use, then re-run with --sheet \"<sheet name>\".", file=sys.stderr)
        sys.exit(3)

    df = sheets[sheet]
    real_col = next(c for c in df.columns if str(c).strip().lower() == coltype)
    raw = df[real_col].dropna().tolist()
    symbols = []
    if coltype == "tv code":
        source_desc = f"'{real_col}' column (exchange-prefixed)"
        for v in raw:
            s = clean(v)
            if not s:
                continue
            for part in re.split(r"[,;]+", s):
                p = clean(part)
                if p:
                    symbols.append(p if ":" in p else f"{args.exchange}:{p}")
    else:
        source_desc = f"'{real_col}' column (TradingView tickers) with '{args.exchange}:' prefix"
        for v in raw:
            s = clean(v)
            if s:
                symbols.append(s if ":" in s else f"{args.exchange}:{s}")

    seen = set(); deduped = []
    for s in symbols:
        if s not in seen:
            seen.add(s); deduped.append(s)
    dupes = len(symbols) - len(deduped)
    hyphen = [s for s in deduped if "-" in s.split(":", 1)[-1]]
    if hyphen:
        warnings.append(f"{len(hyphen)} symbol(s) contain '-', which may not be TradingView's ticker "
                        f"(NSE's BAJAJ-AUTO is BAJAJ_AUTO on TradingView): {', '.join(hyphen[:20])}"
                        + (" ..." if len(hyphen) > 20 else ""))

    outputs = []
    if len(deduped) <= LIMIT:
        with open(args.out, "w") as f:
            f.write(",".join(deduped) + "\n")
        outputs.append((args.out, len(deduped)))
    else:
        warnings.append(f"{len(deduped)} symbols exceeds TradingView's {LIMIT}-per-watchlist limit; split into parts.")
        base = args.out.rsplit(".", 1)
        stem, ext = (base[0], base[1]) if len(base) == 2 else (args.out, "txt")
        for i in range(0, len(deduped), LIMIT):
            part = deduped[i:i+LIMIT]
            pth = f"{stem}_part{i//LIMIT+1}.{ext}"
            with open(pth, "w") as f:
                f.write(",".join(part) + "\n")
            outputs.append((pth, len(part)))

    print(f"Sheet used:     {sheet}")
    print(f"Symbol source:  {source_desc}")
    print(f"Rows read:      {len(raw)}")
    print(f"Duplicates removed: {dupes}")
    print(f"Final symbols:  {len(deduped)}")
    for pth, n in outputs:
        print(f"  -> {pth}  ({n} symbols)")
    for w in warnings:
        print(f"WARNING: {w}")

if __name__ == "__main__":
    main()
```