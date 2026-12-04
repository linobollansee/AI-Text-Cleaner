# AI Text Cleaner

<https://linobollansee.github.io/AI-Text-Cleaner/>

A lightweight, browser-based tool that cleans AI-generated text by removing unwanted Unicode characters, normalizing punctuation, and fixing inconsistent whitespace.

Simply paste your text, click **Clean Text**, and get a cleaner, more consistent result. No installation, backend, or external dependencies required.

## ✨ Features

- **Unicode normalization** – Normalizes line endings, special spaces, and Unicode characters.
- **Punctuation cleanup** – Converts curly quotes, special hyphens, and ellipses into standard characters.
- **Bullet and arrow conversion** – Replaces Unicode bullets and arrows with plain-text equivalents.
- **Character filtering** – Removes non-allowlisted characters while preserving standard ASCII text and Unicode letters.
- **Whitespace cleanup** – Removes unnecessary spaces, duplicate commas, and excessive blank lines.
- **Cleaning report** – Displays a summary of the changes, including removed characters and their Unicode code points.
- **Copy to clipboard** – Quickly copies the cleaned text.
- **No dependencies** – Built entirely with HTML, CSS, and vanilla JavaScript.

## 🚀 Getting Started

### Installation

No installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/ai-text-cleaner.git
   ```

2. Navigate to the project directory:

   ```bash
   cd ai-text-cleaner
   ```

3. Open `index.html` in your browser.

Alternatively, download the HTML file and open it directly.

## 📝 How to Use

1. Paste your AI-generated text into the text area.
2. Click **Clean Text**.
3. Review the cleaned text in the text area.
4. Check the cleaning report to see what was changed.
5. Click **Copy Result** to copy the cleaned text to your clipboard.

## 🧹 Cleaning Rules

The cleaner applies several normalization and cleanup rules.

| Category | Action |
|---|---|
| Line endings | Normalizes different line-ending formats to `\n` |
| Special spaces | Converts tabs and Unicode spaces to regular spaces |
| Single quotes | Converts curly single quotes to `'` |
| Double quotes | Converts curly double quotes to `"` |
| Dashes | Replaces em/en-dashes with commas |
| Hyphens | Normalizes special hyphens to `-` |
| Ellipses | Converts `…` to `...` |
| Bullets | Converts Unicode bullets to `-` |
| Arrows | Converts Unicode arrows to `->` |
| Unicode characters | Removes characters outside the defined allowlist |
| Commas | Removes spaces before commas and collapses duplicate commas |
| Spaces | Collapses consecutive spaces |
| Newlines | Removes excessive blank lines and trailing spaces |
| Text boundaries | Trims leading and trailing whitespace |

## 🛠️ Technologies

- **HTML5** – Application structure
- **CSS3** – Styling and responsive layout
- **Vanilla JavaScript** – Text processing and DOM manipulation
- **Intl.Segmenter** – Grapheme-aware character processing
- **Unicode Property Escapes** – Unicode character detection
- **Clipboard API** – Copying cleaned text

## 🔒 Privacy

- All text processing happens locally in your browser.
- No text is uploaded to a server.
- No external APIs or third-party libraries are used.
- Your text stays in your browser.

## ⚠️ Limitations

- The cleaner uses a defined character allowlist, so some symbols, emojis, mathematical characters, and other special characters may be removed.
- Em-dashes and en-dashes are replaced with commas, which may change sentence structure.
- The tool performs rule-based cleanup, not AI-powered rewriting or grammar correction.
- Clipboard functionality requires browser support and may require a secure context (HTTPS or localhost).

**Tip:** Keep a copy of your original text if it contains special formatting or symbols you want to preserve.
