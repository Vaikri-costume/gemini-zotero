# Gemini Zotero - English Version

## What Changed

This is the **official Gemini Zotero plugin** with **all Chinese language defaults replaced with UK English**.

### Changes Made:
✅ All built-in analysis templates now use **UK English** instead of Chinese
✅ All UI prompts, dialogs, and messages converted to English
✅ All output instructions changed from "简体中文" to "UK English"
✅ **Everything else remains identical** to the original plugin

### What Was NOT Changed:
- ✅ Plugin architecture (100% same)
- ✅ Gemini API integration (100% same)
- ✅ All features and functionality (100% same)
- ✅ Template structure and JSON schemas (100% same)

---

## Installation

1. **Uninstall the original Gemini Zotero** if you have it installed
   - Tools → Add-ons → Find "Gemini Zotero" → Remove
   - Restart Zotero

2. **Install this English version**
   - Tools → Add-ons → ⚙️ → Install Add-on From File
   - Select `gemini-zotero-english.xpi`
   - Restart Zotero

3. **Configure your Gemini API Key**
   - Edit → Settings → Gemini Zotero (English)
   - Paste your API key from https://aistudio.google.com/apikey
   - Save

---

## Built-in Analysis Modes (Now in English)

### 1. **Quick Summary**
- Extracts core conclusions within 300 words
- Outputs 4-10 keyword tags
- **Output language:** UK English

### 2. **Standard Analysis**
- Comprehensive organization with argumentation logic
- Problem statement, methodology, findings, conclusions
- **Output language:** UK English

### 3. **Deep Analysis**
- Expert-level analysis with data extraction
- Critical thinking, knowledge base, research application
- Important quotes with page numbers
- **Output language:** UK English

### 4. **Formula Extraction** (Workflow)
- Extracts all mathematical formulas in LaTeX format
- Provides explanations, variable definitions
- **Output language:** UK English

### 5. **Chart Analysis** (Workflow)
- Analyzes all charts, tables, diagrams
- Core data, key findings, relationship to argument
- **Output language:** UK English

---

## Usage

### Basic Analysis
1. Select a PDF item in Zotero
2. Right-click → **Gemini - Quick Summary** (or any analysis mode)
3. Wait 10-30 seconds
4. Note created with analysis + tags automatically added

### Chat with PDF
1. Select a PDF item
2. Click the **Gemini icon** in the toolbar
3. Type questions about the paper
4. Responses in **UK English**

### Selection Popup (in PDF Reader)
1. Open a PDF in Zotero Reader
2. Select text
3. Right-click → **Ask Gemini about selection**
4. Ask questions about the selected text
5. Responses in **UK English**

---

## Cost (Gemini API - FREE)

**Free Tier:**
- ✅ 1,500 requests per day
- ✅ 1 million tokens per minute
- ✅ Completely free for personal use

**Typical Usage:**
- Quick Summary: ~25,000 tokens input + ~500 tokens output = **FREE**
- Deep Analysis: ~50,000 tokens input + ~2,000 tokens output = **FREE**

**You won't hit the limits** unless you're analyzing 100+ papers per day.

---

## Troubleshooting

### "API Key not configured"
→ Edit → Settings → Gemini Zotero (English) → Enter API key

### "PDF file not found"
→ Make sure the PDF actually exists on disk (check the file path)

### "Max tokens exceeded"
→ Your PDF is too large (>20MB). Try splitting it or use a shorter analysis mode.

### Analysis returns Chinese text
→ You're still using the old plugin. Uninstall it and install this English version.

---

## Differences from Your Custom Plugin

| Feature | Custom Plugin | Gemini Zotero (English) |
|---------|--------------|------------------------|
| **Language** | English | ✅ English |
| **Cost** | Free (Gemini) | ✅ Free (Gemini) |
| **Analysis Modes** | 1 (costume only) | ✅ 5 (general purpose) |
| **Chat Feature** | ❌ No | ✅ Yes |
| **Selection Popup** | ❌ No | ✅ Yes |
| **Batch Processing** | ❌ No | ✅ Yes |
| **Chart Analysis** | ❌ No | ✅ Yes |
| **Formula Extraction** | ❌ No | ✅ Yes |
| **Template System** | ❌ No | ✅ Yes (create custom) |
| **Maintenance** | You maintain | ✅ Official plugin |

---

## Creating Custom Templates (Like Your Costume Analysis)

You can create your **own costume analysis template** in the plugin:

1. Open Gemini Zotero settings
2. Go to **Templates** tab
3. Click **Create New Template**
4. Name: "Costume Analysis"
5. Paste your costume analysis prompt
6. Save

Now you'll have **both** the general analysis modes **AND** your custom costume analysis!

---

## Source

This is built from the official **Gemini Zotero plugin** by Devin Fan:
- Original: https://github.com/aben/gemini-zotero
- Version: 0.4.0
- Modified: Chinese → UK English only

---

## Support

For issues with the **original plugin functionality**, see:
- https://github.com/aben/gemini-zotero/issues

For issues specific to this **English conversion**, let me know!
