# AI Text Cleaner

<https://linobollansee.github.io/AI-Text-Cleaner/>

A lightweight, browser-based tool that cleans AI-generated text by normalizing punctuation, removing unwanted Unicode characters, and enforcing a strict character allowlist.

It is designed to eliminate unusual formatting artifacts commonly found in AI-generated text while preserving readable content and standard punctuation.

## Features

- **Punctuation normalization** – Converts curly quotes, em/en-dashes, ellipses, special hyphens, bullets, and arrows into standard ASCII equivalents.
- **Unicode cleanup** – Removes characters that are not included in the configured allowlist.
- **Accented letter support** – Optionally preserves international letters such as `ä`, `ö`, `ü`, `ß`, `é`, and `ñ`.
- **Detailed cleaning report** – Shows which transformations were applied and how many characters were removed.
- **Unicode identification** – Reports stripped characters alongside their Unicode code points.
- **Whitespace cleanup** – Removes excessive spaces, trailing whitespace, and unnecessary blank lines.
- **Copy to clipboard** – Quickly copies the cleaned text.
- **No dependencies** – Runs directly in a modern web browser without external libraries or installations.

## How It Works

The cleaner processes text through three stages.

### 1. Rescue & Normalize

Before removing unwanted characters, the script converts common Unicode punctuation and formatting characters into standard equivalents.

| Original character | Replacement |
|---|---|
| `—` `–` | `,` |
| `“ ”` | `"` |
| `‘ ’` | `'` |
| `…` | `...` |
| `•` `◦` | `-` |
| `→` `➜` | `->` |
| Special hyphens | `-` |
| Non-breaking spaces | Standard spaces |
| Tabs | Standard spaces |

Line endings are also normalized to Unix-style newlines (`\n`).

### 2. Strict Allowlist Purge

The cleaner removes every character that is not explicitly permitted.

**Default allowlist:**
- Uppercase and lowercase English letters (`A-Z`, `a-z`)
- Numbers (`0-9`)
- Standard ASCII punctuation
- Regular spaces
- Newlines

**Optional accented letter support:**

When enabled, Unicode letters from other languages are preserved using the Unicode `\p{L}` property.

Examples:
- `ä`, `ö`, `ü`
- `ß`
- `é`, `è`
- `ñ`
- Other Unicode letters

All other unsupported characters, including emojis and unwanted invisible formatting characters, are removed.

The script uses `Intl.Segmenter` to process text as visual graphemes, helping identify compound characters and emojis as individual units.

### 3. Whitespace & Punctuation Polish

The final stage improves readability by:

- Removing spaces before commas.
- Collapsing duplicate commas.
- Replacing consecutive spaces with a single space.
- Removing trailing spaces before newlines.
- Reducing three or more consecutive newlines to two.
- Trimming leading and trailing whitespace.

## Usage

1. Download or save the HTML file.
2. Open it in a modern web browser.
3. Paste your AI-generated text into the text area.
4. Choose whether to allow accented letters.
5. Click **Clean Text**.
6. Review the cleaning report.
7. Click **Copy Result** to copy the cleaned text.

No installation, server, or build process is required.

## Cleaning Report

After cleaning, the tool displays a report containing:

- The transformations applied.
- The number of occurrences affected by each transformation.
- The total number of artifacts processed.
- The exact characters removed.
- The Unicode code points of removed characters.

For example:

```text
Non-allowlisted characters stripped: 2
  [invisible] (U+200B) × 1
  🚀 (U+1F680) × 1
```

If no changes are necessary, the tool displays:

```text
No artifacts found — your text is already clean!
```

## Technical Details

| Component | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 |
| Functionality | Vanilla JavaScript |
| Unicode normalization | `String.prototype.normalize()` |
| Unicode properties | JavaScript Unicode property escapes |
| Text segmentation | `Intl.Segmenter` |
| Clipboard | Clipboard API |

### Browser Compatibility

Use a modern browser with support for:

- JavaScript Unicode property escapes.
- `Intl.Segmenter`.
- Clipboard API.
- Unicode normalization.

Clipboard access may require a secure context, such as HTTPS or localhost.

## Important Notes

- The cleaner modifies the text directly in the input field.
- Unsupported characters are permanently removed from the current text once cleaning is applied.
- Accented letters are allowed by default.
- Emojis are removed regardless of the accented-letter setting.
- This tool performs character normalization and filtering, not grammar correction, spellchecking, or AI detection.
- The cleaning report counts transformations and stripped graphemes, not necessarily unique Unicode code points.

**Important:** This is a strict character filter, not a semantic text cleaner. Review the output before using it, especially when working with mathematical notation, technical symbols, or non-Latin writing systems.

## Privacy

All text processing happens locally in your browser.

The script does not send text to an external server, use an AI API, or require an account.
