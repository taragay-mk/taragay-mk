# taragay-mk

**Analytics** · Skopje, N.Macedonia

Open-source **Python CLI tools** (`uv`), **Turkish accounting & tax automation**, **document utilities**, and **LLM agent skills** — built to run deterministically and offline where it matters.

---

### e-Defter & e-Fatura (GİB / UBL-TR)

| Repository | Description |
| --- | --- |
| [`edefter-muavin`](https://github.com/taragay-mk/edefter-muavin) | e-Defter Yevmiye XML dosyalarından çevrimdışı (offline) XLSX muavin üretir. |
| [`edefter-berat-pdf`](https://github.com/taragay-mk/edefter-berat-pdf) | GİB e-Defter Berat XML/ZIP dosyalarından lxml + Playwright + openpyxl ile PDF ve Excel raporu üretir. |
| [`edefter-hareketsiz`](https://github.com/taragay-mk/edefter-hareketsiz) | GİB e-Defter Yevmiye XML/ZIP dosyalarında hareketsiz hesapları listeler ve analiz eder. |
| [`ubl-fatura-pdf`](https://github.com/taragay-mk/ubl-fatura-pdf) | e-Fatura ve e-Arşiv XML dosyalarından çevrimdışı (offline) PDF üretir. |
| [`fatura-tarih`](https://github.com/taragay-mk/fatura-tarih) | UBL-TR fatura XML/ZIP dosyalarında VUK m. 231/5 kapsamındaki 7 günlük düzenleme süresi kontrol aracı. |

### Luca MMP & Tax Automation

| Repository | Description |
| --- | --- |
| [`kdv_taslak`](https://github.com/taragay-mk/kdv_taslak) | XML esaslı ve muavin karşılaştırmalı KDV-1 ve KDV-2 beyanname hazırlığı otomasyonu. |
| [`fis2luca`](https://github.com/taragay-mk/fis2luca) | GPU-first two-round local OCR (PP-OCRv6 + Ollama Gemma4/Qwen3.5) to Luca ERP Masraf Beyani XLSX generator. |
| [`luca-muavin`](https://github.com/taragay-mk/luca-muavin) | Luca Full Muavin ayrıştırıcı ve KDV kontrol çalışma kağıdı üreticisi. |
| [`luca-kur-farki`](https://github.com/taragay-mk/luca-kur-farki) | Luca MMP dövizli mizan ve muavinlerden K1-K5 kalite kontrollü, TCMB XML kurlu ve VUK md. 280 uyumlu kur farkı değerleme fişi üretici. |
| [`luca-yansitma`](https://github.com/taragay-mk/luca-yansitma) | Luca yansıtma fişlerini 7'li muavinlerden çevrimdışı (offline) hazırlar. |
| [`luca-okc`](https://github.com/taragay-mk/luca-okc) | İVD Yeni ÖKC bilgisini Luca fişi ve rapor içeren XLSX dosyasına dönüştürür. |
| [`luca-ivd-vergi`](https://github.com/taragay-mk/luca-ivd-vergi) | İVD vergi alındı PDF'lerinden Luca için XLSX fiş oluşturur. |
| [`luca-bank-csv`](https://github.com/taragay-mk/luca-bank-csv) | Türkiye banka ekstrelerini (VakıfBank Excel/CSV) Luca MMP uyumlu 4 sütunlu cp1254 CSV dosyalarına dönüştürür. |
| [`bank2luca`](https://github.com/taragay-mk/bank2luca) | Türkiye banka ekstrelerini (.xlsx/.csv/.xls/dijital PDF) kural motoru, e-Defter/yevmiye öğrenmesi, TCMB kur ve opsiyonel Ollama ile 14 sütunlu Luca MMP muhasebe fişine dönüştürür. |
| [`mizan-analiz`](https://github.com/taragay-mk/mizan-analiz) | Mizan analitiği ve finansal kontrol aracı. |
| [`bordro-bol`](https://github.com/taragay-mk/bordro-bol) | Luca toplu bordro PDF'ini bireysel dosyalara böler. |

### Document & Data Utilities

| Repository | Description |
| --- | --- |
| [`doc-anon`](https://github.com/taragay-mk/doc-anon) | Deterministically anonymize company names & sensitive data in PDF and XLSX files (TR VKN/TCKN/IBAN/MERSIS). |
| [`xlsx-split`](https://github.com/taragay-mk/xlsx-split) | Split multi-sheet Excel (`.xlsx`) workbooks into standalone files preserving styles & print settings. |

### Agent Skills & Browser Tools

| Repository | Description |
| --- | --- |
| [`tr-muhasebe-skills`](https://github.com/taragay-mk/tr-muhasebe-skills) | Türk Vergi Mevzuatı, TDHP ve Luca MMP iş akışları için açık kaynaklı LLM Agent Skill koleksiyonu. |
| [`instant-pdf`](https://github.com/taragay-mk/instant-pdf) | Bookmarklet for instant print to PDF. |
| [`youtube-auto-subtitles`](https://github.com/taragay-mk/youtube-auto-subtitles) | Violentmonkey userscript for automatic Turkish/English YouTube subtitles. |

---

### Stack

`Python` · `uv` · `openpyxl` · `PyMuPDF` · `lxml` · `Playwright` · `Ollama` · `JavaScript`

*All public repositories are licensed under [MIT](https://opensource.org/licenses/MIT).*
