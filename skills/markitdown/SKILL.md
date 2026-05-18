---
name: markitdown
description: Convert files (PDF, Word, Excel, PPT, images, audio, HTML, CSV, EPUB, Outlook MSG, ZIP, Jupyter notebooks, YouTube transcripts) to Markdown format using the markitdown library. Use this skill whenever the user asks to convert a document/file to markdown or mentions markitdown, regardless of whether they name the specific format — converting files to markdown for LLM ingestion is the core purpose of this skill.
---

You have access to the `markitdown` Python library (installed as `markitdown`) for converting various file formats to Markdown. The library is installed in editable mode at `/Users/weiweizhou/Documents/project/markitdown/packages/markitdown`.

## Supported file formats

| Format | File extensions | Notes |
|---|---|---|
| PDF | `.pdf` | Uses pdfminer.six + pdfplumber |
| Word | `.docx` | Uses mammoth |
| PowerPoint | `.pptx` | Uses python-pptx |
| Excel | `.xlsx`, `.xls` | Uses pandas + openpyxl/xlrd |
| CSV | `.csv` | |
| HTML | `.html`, `.htm` | Uses beautifulsoup4 + markdownify |
| Images | `.jpg`, `.jpeg`, `.png` | Optional LLM captioning |
| Audio | `.wav`, `.mp3`, `.m4a` | Uses pydub; optional SpeechRecognition |
| EPUB | `.epub` | |
| Outlook MSG | `.msg` | |
| ZIP | `.zip` | Recursively converts contents |
| Jupyter | `.ipynb` | |
| YouTube | (URL) | Uses youtube-transcript-api |

## How to use

### Method 1: Python API (recommended for programmatic use)

```python
from markitdown import MarkItDown

md = MarkItDown()
result = md.convert("path/to/file.pdf")
print(result.markdown)
```

### Method 2: CLI (recommended for quick one-off conversions)

```bash
# Convert a file
python3 -m markitdown path/to/file.pdf

# Convert to output file
python3 -m markitdown path/to/file.pdf -o output.md

# Convert from stdin
cat path/to/file.pdf | python3 -m markitdown

# With file extension hint (for stdin)
python3 -m markitdown -x .docx < file.bin
```

### Conversion from URLs

```python
from markitdown import MarkItDown
import requests

md = MarkItDown()

# Direct URL
result = md.convert("https://example.com/doc.pdf")
print(result.markdown)

# From requests response
response = requests.get("https://example.com/doc.pdf")
result = md.convert(response)
```

### Conversion from binary streams

```python
from markitdown import MarkItDown

md = MarkItDown()
with open("file.pdf", "rb") as f:
    result = md.convert(f)
    print(result.markdown)
```

## Optional features

### LLM-based image/audio captioning

```python
from markitdown import MarkItDown

md = MarkItDown(
    llm_client=llm_client,   # e.g., an Anthropic client
    llm_model="claude-sonnet-4-20250514",
    llm_prompt="Describe this image in detail"
)
```

### Azure Document Intelligence (for advanced PDF/document extraction)

```python
from azure.identity import DefaultAzureCredential
from markitdown import MarkItDown

md = MarkItDown(
    docintel_endpoint="https://<your-endpoint>.cognitiveservices.azure.com/",
    docintel_credential=DefaultAzureCredential()
)
```

### Metadata extraction with exiftool

```python
from markitdown import MarkItDown

md = MarkItDown(exiftool_path="/opt/homebrew/bin/exiftool")
```

### Custom DOCX style map (mammoth)

```python
from markitdown import MarkItDown

md = MarkItDown(style_map="p[style-name='Section Title'] => h1")
```

### Keep data URIs (base64 images in output)

```python
result = md.convert("file.html", keep_data_uris=True)
```

## Conversion options

Pass these to `convert()` to override defaults:

- `keep_data_uris=True` — embed base64 image data instead of placeholders
- `llm_client`, `llm_model`, `llm_prompt` — forwarded for LLM captioning
- `exiftool_path` — forwarded for metadata extraction
- `style_map` — forwarded for DOCX style mapping
- `strict=True` — raise on deeply nested HTML instead of fallback

## Error handling

The library raises these exceptions:
- `UnsupportedFormatException` — no converter matched the file
- `FileConversionException` — converter matched but failed
- `MissingDependencyException` — extra dependency not installed

Always handle errors when using the API:

```python
from markitdown import MarkItDown
from markitdown import UnsupportedFormatException, FileConversionException

md = MarkItDown()
try:
    result = md.convert("file.xyz")
    print(result.markdown)
except UnsupportedFormatException:
    print("Format not supported")
except FileConversionException:
    print("Conversion failed")
```

## Workflow

When a user asks you to convert a file:

1. **Identify the file** — check if it's a local path or a URL
2. **Verify the file exists** — for local files, confirm the path exists before converting
3. **Choose the method** — use Python API for complex needs, CLI for simple conversions
4. **Convert** — run the conversion
5. **Present the result** — show the markdown output or inform about errors

If the user doesn't specify which file to convert, ask them for the file path or URL.
