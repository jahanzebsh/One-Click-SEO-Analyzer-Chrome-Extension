# One-Click SEO Analyzer — Chrome Extension

I built **One-Click SEO Analyzer** as a Chrome extension that analyzes on-page SEO elements of any website with a single click. It checks meta tags, headings, keywords, page speed signals, and more, so you can spot optimization opportunities instantly without digging through source code.

🔗 **Chrome Web Store:** https://chromewebstore.google.com/detail/One-Click%20SEO%20Analyzer/bnapnneobolndlhdpbgncbkmapeghmkd

---
## Screenshots

![Popup interface](./screenshots/01-popup.png)

![Analysis result](./screenshots/02-analysis-result.png)


## ✨ What It Does

Click the extension icon on any page and it immediately reports:

- **Meta tags** — title, description, canonical, robots, Open Graph tags
- **Headings** — H1–H6 structure and hierarchy issues (missing H1, multiple H1s, skipped levels)
- **Keywords** — top terms and keyword density from page content
- **Page speed signals** — resource counts, image alt coverage, script/style load indicators
- **Technical checks** — viewport meta, lang attribute, structured data presence, HTTPS status

All results are presented in a clean popup panel — no page reload, no external API calls, no data leaves your browser.

---

## 🛠 Tech Stack

- **HTML5** — Popup UI markup
- **CSS3** — Extension popup styling
- **JavaScript (Vanilla)** — DOM parsing, SEO analysis logic, content script injection
- **Chrome Extension APIs** — `activeTab`, `scripting`, `storage`
- **Manifest V3** — Current Chrome extension standard

---

## 📁 Project Structure
one-click-seo-analyzer/
├── manifest.json
├── popup.html
├── popup.css
├── popup.js
├── content.js
├── background.js
├── icons/
│ ├── icon16.png
│ ├── icon48.png
│ └── icon128.png
├── .gitignore
└── README.md


---

## 🚀 Installation (Developer Mode)

### From Source

```bash
git clone https://github.com/your-username/one-click-seo-analyzer.git
cd one-click-seo-analyzer