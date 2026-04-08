# 🛒 n8n Salla Product Scraper

An automated n8n workflow that extracts product data from Salla-based eCommerce websites and saves it into Google Sheets.

---

## 🚀 Features

* 🔗 Reads multiple store URLs from Google Sheets
* 🌐 Scrapes websites using Jina AI (no API required)
* 🛍️ Automatically detects product pages
* 🖼️ Extracts:

  * Product Title
  * Main Image
  * All Images
* 📄 Saves structured data back to Google Sheets
* 🔁 Handles multiple websites using loop automation
* ⏱️ Built-in rate limiting to avoid blocking

---

## 🧠 How It Works

```
Google Sheets (Store URLs)
        ↓
Normalize URLs
        ↓
Loop Over Each Store
        ↓
Fetch HTML via Jina AI
        ↓
Extract Product Links
        ↓
Loop Over Product Pages
        ↓
Extract Title + Images
        ↓
Save to Google Sheets
```

---

## ⚙️ Requirements

* n8n (self-hosted or cloud)
* Google Sheets API credentials
* Internet access

---

## 📦 Workflow Nodes Used

* Google Sheets (Read / Append)
* HTTP Request
* Code (JavaScript)
* SplitInBatches (Loop)
* Wait Node
* IF Node

---

## 🔧 Setup Instructions

1. Import the workflow JSON into n8n
2. Connect your Google Sheets credentials
3. Add your sheet with website URLs
4. Update target Google Sheet for output
5. Run the workflow manually

---

## ⚠️ Important Notes

* Uses `https://r.jina.ai/` to bypass website restrictions
* Rate limiting is applied to avoid IP blocking
* Works best with Salla-based stores
* Some dynamic websites may require adjustments

---

## 🐛 Known Issues

* Jina API may return rate limit errors if requests are too fast
* Some non-product links may still appear (filtered in code)
* Image filtering is basic (logos/icons may occasionally pass through)

---

## 💡 Future Improvements

* Add price extraction
* Add product description scraping
* Proxy rotation support
* Error handling & retries
* Multi-threaded scraping

---

## 📸 Example Output

| Title        | Main Image | Product URL  |
| ------------ | ---------- | ------------ |
| Product Name | Image URL  | Product Link |

---

## 🤝 Contributing

Feel free to fork this repo and improve the workflow!

---

## 📄 License

MIT License

---

## 👨‍💻 Author

Built using n8n automation & web scraping techniques.
