# tesseract-ocr-pitfalls

A cheatsheet for one question: **can you trust plain Tesseract OCR with numbers?** On clean
text, yes. On a bank statement, it returned confidence 83 and silently dropped the decimal
point in 3 of about 25 amounts. This repo lists what was measured and the checks that catch it.

Companion piece:
[dev.to/ronin13 — Tesseract Read a Bank Statement and Silently Dropped the Decimal Point in 3 Amounts](https://dev.to/ronin13/tesseract-read-a-bank-statement-and-silently-dropped-the-decimal-point-in-3-amounts-3n2k).

## Run it locally

```bash
# CLI (Debian/Ubuntu: apt install tesseract-ocr tesseract-ocr-deu ...)
tesseract scan.png out -l eng          # writes out.txt
tesseract scan.png out -l eng tsv      # word boxes + per-word confidence

# Node
npm i tesseract.js
node -e "require('tesseract.js').recognize('scan.png','eng').then(r=>console.log(r.data.confidence, r.data.text))"
```

Use the `tsv` output (or word-level data in tesseract.js) when you need per-word confidence
or column positions; plain text throws both away.

## Measured (2 December 2026, tesseract.js 5, `eng`, no preprocessing)

Public test images from `naptha/tesseract.js` (`tests/assets/images`) and the Tesseract demo:

| image | confidence | result |
|---|---|---|
| scanned poem (`eng_bw.png`) | 92 | word-perfect |
| test paragraph (`testocr.png` / `.jpg`) | 94 | word-perfect |
| `simple.png`, rotated 90° and 180° | 91 | word-perfect |
| bank statement (`bill.png`) | 83 | **3 amounts lost their decimal point**; Debit/Credit columns flattened |
| `Hell0 World` (`cosmic.png`, with a zero) | 88 | returned `HellO` (letter O) |
| Traditional Chinese, read as `eng` | **0** | garbage (`FRET OCHE`) |

The decimal errors, image vs output: `14.54` → `1454`, `32,414.50` → `3241450`, `70.51` → `7051`.

## Checks that catch these

| failure | cheap check |
|---|---|
| dropped decimal in amounts | recompute the running balance row by row; flag any row where it breaks |
| amount without 2 decimals | regex: currency amounts should match `\d{1,3}(,\d{3})*\.\d{2}` |
| flattened table | use `tsv`/word boxes and assign numbers to columns by x-position |
| `0`/`O`, `1`/`l` in codes | whitelist characters for code fields (`tessedit_char_whitelist`) |
| wrong language | confidence 0 or near 0 ⇒ rerun with the right `-l` (`chi_tra`, `deu`, `ron`, `eng+fra`) |

## Without installing anything

The same setup runs as an Apify Actor: image URLs in, one row per image with `text`,
`confidence`, `words`, `lines`, `language`. Images with no text are not billed;
$2.50 per 1,000 images with text.

```bash
curl -X POST "https://api.apify.com/v2/acts/ponderable_hydrometer~image-ocr/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"imageUrls": ["https://raw.githubusercontent.com/naptha/tesseract.js/master/tests/assets/images/bill.png"], "language": "eng"}'
```

Actor page: [apify.com/ponderable_hydrometer/image-ocr](https://apify.com/ponderable_hydrometer/image-ocr)
