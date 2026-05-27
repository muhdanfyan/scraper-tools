# Scraper Tools Guide

**Panduan & Rekomendasi Pemilihan Scraper Tools**
Repo: https://github.com/muhdanfyan/scraper-tools

---

## Daftar Isi

1. [8 Scraper Tools yang Difork](#8-scraper-tools-yang-difork)
2. [Tabel Perbandingan Cepat](#tabel-perbandingan-cepat)
3. [Rekomendasi Berdasarkan Tugas](#rekomendasi-berdasarkan-tugas)
4. [Stack Rekomendasi](#stack-rekomendasi)
5. [Tips Anti-Blokir](#tips-anti-blokir)
6. [Cara Memilih Scraper](#cara-memilih-scraper)

---

## 8 Scraper Tools yang Difork

| No | Tool | Fork | Bahasa | Lisensi |
|----|------|------|--------|---------|
| 1 | [Crawl4AI](https://github.com/muhdanfyan/crawl4ai) | ✅ | Python | Apache 2.0 |
| 2 | [Firecrawl](https://github.com/muhdanfyan/firecrawl) | ✅ | TypeScript/Go | AGPL-3.0 / Enterprise |
| 3 | [Scrapy](https://github.com/muhdanfyan/scrapy) | ✅ | Python | BSD-3 |
| 4 | [Crawlee](https://github.com/muhdanfyan/crawlee) | ✅ | TypeScript (Node.js) | Apache 2.0 |
| 5 | [Playwright](https://github.com/muhdanfyan/playwright) | ✅ | Python/JS/Java/.NET | Apache 2.0 |
| 6 | [ScrapeGraphAI](https://github.com/muhdanfyan/scrapegraph-ai) | ✅ | Python | MIT |
| 7 | [Browser-Use](https://github.com/muhdanfyan/browser-use) | ✅ | Python | MIT |
| 8 | [Katana](https://github.com/muhdanfyan/katana) | ✅ | Go | MIT |

---

## Tabel Perbandingan Cepat

| Fitur | Crawl4AI | Firecrawl | Scrapy | Crawlee | Playwright | ScrapeGraphAI | Browser-Use | Katana |
|-------|----------|-----------|--------|---------|------------|---------------|-------------|--------|
| Auto-scroll | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ |
| JS Rendering | ✅ | ✅ | ❌ (via plugin) | ✅ | ✅ | ✅ (via plugin) | ✅ | ❌ |
| Screenshot | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ |
| Anti-bot | ✅ 3-tier | ✅ Built-in | ❌ (manual) | ✅ Proxy | ❌ (manual) | ❌ (manual) | ✅ Stealth | ❌ |
| Multi-page | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| LLM/AI | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ Graph-based | ✅ AI agents | ❌ |
| Kecepatan | Sedang | Cepat | Cepat | Cepat | Sedang | Lambat | Lambat | **Sangat Cepat** |
| Setup | Mudah | Mudah | Menengah | Mudah | Mudah | Mudah | Mudah | **Sangat Mudah** |
| Scalability | Menengah | Tinggi | **Tinggi** | Tinggi | Menengah | Rendah | Rendah | Menengah |
| Ekstraksi Data | Intelligent | Intelligent | Manual selector | Manual selector | Manual | LLM-based | LLM + Vision | URL discovery |
| Learning Curve | Rendah | Rendah | Tinggi | Rendah | Rendah | Rendah | Rendah | Rendah |
| Browserless Mode | ✅ | ✅ | N/A | ✅ | ✅ (headless) | N/A | ❌ | N/A |

---

## Rekomendasi Berdasarkan Tugas

### TUGAS A: Scraping Situs Statis / API Publik (Ringan, Tanpa JS)

**Ciri tugas:** Halaman HTML biasa, tanpa JavaScript rendering, tanpa login, tanpa anti-bot berat.

| Peringkat | Tool | Alasan |
|-----------|------|--------|
| 🥇 | **Katana** | Go binary, paling cepat, ekstrak URL/link super cepat, footprint ringan. Cocok untuk crawl besar situs statis. |
| 🥈 | **Scrapy** | Paling matang, pipeline ekstraksi terstruktur, middleware auto-retry, scalable ke distributed crawling. |
| 🥉 | **Firecrawl** | Auto-map site, ambil semua URL dalam sekali jalan, hasil sudah clean markdown. |

**Contoh tugas:** Crawl seluruh halaman berita, scrapping data publik dari portal pemerintah statis, ekstraksi link dari sitemap.

**Rekomendasi:** Firecrawl (mudah) atau Scrapy (enterprise, perlu coding lebih).

---

### TUGAS B: Scraping Situs Modern (JS Heavy, SPA, React/Vue)

**Ciri tugas:** Halaman yang membutuhkan JavaScript rendering, infinite scroll, SPA (Single Page Application).

| Peringkat | Tool | Alasan |
|-----------|------|--------|
| 🥇 | **Crawl4AI** | JS rendering built-in, auto-scroll, anti-bot 3-tier (Playwright + stealth + custom headers). Hasil langsung clean markdown. |
| 🥈 | **Playwright** | Paling powerfull untuk JS rendering. Bisa screenshot, inject script, intercept network. |
| 🥉 | **Crawlee** | Proxy management + browser pool + auto-scroll. Dibuat khusus untuk JS-heavy sites. |

**Contoh tugas:** Scrap data dari web app React, infinite scroll Instagram/LinkedIn, dynamic content portal pemerintahan modern.

**Rekomendasi:** Crawl4AI (gratis, lengkap, mudah). Kalau perlu bypass anti-bot super ketat: Playwright + manual stealth config.

---

### TUGAS C: Scraping dengan Anti-Bot / WAF / Cloudflare

**Ciri tugas:** Situs pakai Cloudflare, DataDome, Akamai, atau WAF lain; sering kena block/challenge.

| Peringkat | Tool | Alasan |
|-----------|------|--------|
| 🥇 | **Firecrawl** | Anti-block built-in paling kuat. Sistem retry + proxy rotation + browser fingerprint. |
| 🥈 | **Browser-Use** | Bisa bypass login, handle cookies, session persistence. Kontrol browser penuh. |
| 🥉 | **Crawl4AI** | Anti-bot 3-tier: custom user-agent + stealth plugin + header spoofing. |

**Contoh tugas:** Scrap data dari situs yang pakai Cloudflare, portal data pemerintah yang ketat, situs berita premium.

**Rekomendasi:** Firecrawl untuk produksi. Kalau butuh login: Browser-Use + Playwright.

---

### TUGAS D: Scraping Data Terstruktur (E-commerce, Katalog, Database Publik)

**Ciri tugas:** Data berupa tabel, daftar produk, listing properti, data terstruktur dengan pagination.

| Peringkat | Tool | Alasan |
|-----------|------|--------|
| 🥇 | **Scrapy** | Item pipeline, data validation, export ke JSON/CSV/DB. Paling cocok untuk data terstruktur. |
| 🥈 | **Firecrawl** | Auto-map + structured extraction. JSON output langsung rapi. |
| 🥉 | **Crawlee** | Dataset management built-in, auto-pagination, store hasil langsung ke JSON/CSV. |

**Contoh tugas:** Scrap toko online, data real estate, direktori UMKM, listing properti/kosan.

**Rekomendasi:** Scrapy (kompleks, butuh developer) atau Firecrawl (cepat, tanpa coding).

---

### TUGAS E: Scraping dengan Bantuan AI / LLM (Ekstraksi Cerdas)

**Ciri tugas:** Data tidak terstruktur, perlu ekstraksi cerdas, pengertian konteks, summarization.

| Peringkat | Tool | Alasan |
|-----------|------|--------|
| 🥇 | **ScrapeGraphAI** | Graph-based AI pipeline. Kasih prompt natural language, dia ekstrak otomatis. Paling inovatif. |
| 🥈 | **Browser-Use** | AI agent yang bisa kontrol browser penuh. Bisa klik, scroll, isi form, ambil data. |
| 🥉 | **Crawl4AI** | LLM-friendly output, langsung markdown. Bisa diintegrasi dengan LLM eksternal. |

**Contoh tugas:** Ekstrak berita → summarization, scrap konten → RAG pipeline, crawl → LLM analysis.

**Rekomendasi:** ScrapeGraphAI untuk extraction. Crawl4AI sebagai crawler + LLM eksternal untuk processing.

---

### TUGAS F: Scraping dengan Login / Autentikasi (Situs Terproteksi)

**Ciri tugas:** Butuh login, session cookies, CAPTCHA, 2FA, form submission.

| Peringkat | Tool | Alasan |
|-----------|------|--------|
| 🥇 | **Browser-Use** | AI agent handles login form, cookies persistence, session management. Paling unggul. |
| 🥈 | **Playwright** | Full browser control. Inject cookies, handle login manually, intercept network. |
| 🥉 | **Crawlee** | Session management built-in, cookie jar, proxy rotation + login flow. |

**Contoh tugas:** Scrap dashboard admin, ambil data dari web app yang butuh login, scrap email/messages.

**Rekomendasi:** Browser-Use (AI-driven) atau Playwright (manual control).

---

### TUGAS G: Scraping Skala Besar (Enterprise / Production)

**Ciri tugas:** Jutaan halaman, distributed crawling, monitoring, error recovery.

| Peringkat | Tool | Alasan |
|-----------|------|--------|
| 🥇 | **Scrapy** | Paling matang. Scrapyd, SpiderKeeper, auto-throttle, retry, logging. Sudah teruji di produksi. |
| 🥈 | **Crawlee** | Apify ecosystem. Auto-scaling, queue management, monitoring dashboard. |
| 🥉 | **Firecrawl** | Unlimited crawl depth, webhook callback, rate limiting, robust error handling. |

**Contoh tugas:** Scrap seluruh portal berita nasional, crawling index untuk search engine, backup data pemerintah.

**Rekomendasi:** Scrapy + Scrapyd (self-hosted) atau Firecrawl API (managed service).

---

### TUGAS H: Discovery / Reconnaissance (Cari URL, Endpoint, Aset Digital)

**Ciri tugas:** Cari semua URL, subdomain, endpoint API, file tersembunyi, link rusak.

| Peringkat | Tool | Alasan |
|-----------|------|--------|
| 🥇 | **Katana** | Go binary. Fastest URL discovery. Bisa filter, dedup, output ke file. Paling cocok. |
| 🥈 | **Firecrawl** | Auto-map sitemap, temukan semua URL dalam domain. |
| 🥉 | **Crawl4AI** | BFS crawling, explore semua link, depth control. |

**Contoh tugas:** Audit keamanan situs, mapping API endpoint, cek broken links, research kompetitor.

**Rekomendasi:** Katana (recon) + Firecrawl (sitemap mapping).

---

## Stack Rekomendasi

Berdasarkan kombinasi tugas, berikut stack yang paling efisien:

### 🥇 Stack #1: Ringan & Serba Bisa (Rekomendasi Utama)
```
Firecrawl + Crawl4AI
```
- **Firecrawl** — crawling utama, anti-bot kuat, markdown output
- **Crawl4AI** — fallback untuk JS berat, LLM-friendly
- **Cocok untuk:** 80% tugas scraping data publik & smart city

### 🥇 Stack #2: Enterprise / Produksi
```
Scrapy + Playwright + Scrapyd
```
- **Scrapy** — pipeline utama, distributed crawling
- **Playwright** — JS rendering via scrapy-playwright middleware
- **Scrapyd** — deployment & monitoring
- **Cocok untuk:** Scraping skala besar, needs monitoring

### 🥇 Stack #3: AI-Powered Scraping
```
Crawl4AI + ScrapeGraphAI
```
- **Crawl4AI** — crawling + markdown output
- **ScrapeGraphAI** — ekstraksi cerdas dengan LLM
- **Cocok untuk:** Data tidak terstruktur → RAG pipeline

### 🥇 Stack #4: Reconnaissance & Discovery
```
Katana + Firecrawl
```
- **Katana** — URL discovery super cepat
- **Firecrawl** — sitemap mapping + content extraction
- **Cocok untuk:** Research, audit, security assessment

---

## Tips Anti-Blokir

### Tips dari Firecrawl & Crawl4AI:
1. **Rotate User-Agent** — jangan pakai default Python requests/httpx
2. **Random Delay** — jangan request terlalu cepat. Random 1-5 detik antar request
3. **Proxy Rotation** — gunakan residential proxy untuk situs ketat
4. **Browser Fingerprint** — untuk situs yang deteksi headless browser
5. **Respect robots.txt** — jangan scrape path yang dilarang, bisa kena legal issue
6. **Session Cookies** — simpan cookies untuk menghindari repeated login/challenge
7. **Headfull Mode** — untuk situs yang deteksi headless, jalankan browser dengan display (Xvfb)
8. **Rate Limiting** — maksimal N request per menit, turunkan jika mulai dapat 429/403
9. **Cache** — cache hasil scrape untuk mengurangi request berulang

### Tingkat Kesulitan Situs:
| Level | Contoh Situs | Tool yang Cocok |
|-------|--------------|-----------------|
| 🟢 Mudah | Portal berita, Wikipedia, data publik statis | Katana, Scrapy, Firecrawl |
| 🟡 Sedang | Situs React/SPA, infinite scroll | Crawl4AI, Playwright, Crawlee |
| 🔴 Sulit | Cloudflare, WAF, login required | Firecrawl, Browser-Use, Playwright |
| ⚫ Ekstrem | CAPTCHA, 2FA, anti-bot enterprise | Browser-Use + manual handling |

---

## Cara Memilih Scraper

Gunakan flowchart sederhana ini:

```
Apakah target butuh JS rendering?
├── YA → Apakah ada anti-bot / Cloudflare?
│   ├── YA → Firecrawl atau Browser-Use
│   └── TIDAK → Crawl4AI atau Playwright
└── TIDAK → Apakah skalanya besar (jutaan halaman)?
    ├── YA → Scrapy atau Firecrawl
    └── TIDAK → Apakah perlu ekstraksi cerdas / AI?
        ├── YA → ScrapeGraphAI atau Crawl4AI + LLM
        └── TIDAK → Katana (cepat) atau Crawlee (mudah)
```

Atau lihat tabel tugas di atas dan cari tugas yang paling mendekati kebutuhan.

---

## Struktur Repo

```
scraper-tools/
├── README.md              # ← File ini
└── profiles/              # (akan diisi) Profil detail per tool
    ├── crawl4ai.md
    ├── firecrawl.md
    ├── scrapy.md
    ├── crawlee.md
    ├── playwright.md
    ├── scrapegraph-ai.md
    ├── browser-use.md
    └── katana.md
```

Repositori ini akan terus diperbarui seiring perkembangan tools dan kebutuhan scraping ke depannya.
