# PRODUCT REQUIREMENTS DOCUMENT (PRD)
# ACEN STOCK: Decision-First Quantitative & AI-Optional Stock Super App (Rust-Native)

**Metadata Dokumen**
- **Nama Produk:** Acen Stock
- **Versi Dokumen:** 1.0 (Master Planning & Architecture Blueprint)
- **Status:** Ready for Engineering & Prototyping
- **Tanggal:** 7 Desember 2026
- **Target Platform:** Self-Hosted Single Binary (Linux / Windows / macOS), Web UI Ringan, CLI/TUI, dan Agent-First REST + MCP API
- **Bahasa Pemrograman Inti:** Rust (100% Backend, Quant Engine, Risk Engine, API Server)

---

## 1. Ringkasan Eksekutif & Visi Produk

### 1.1 Latar Belakang Masalah
Sebagian besar aplikasi saham di pasaran saat ini terbagi menjadi dua ekstrem yang sama-sama kurang optimal untuk pengambilan keputusan nyata:
1. Aplikasi sekuritas ritel yang dipenuhi kebisingan (*noise*), tampilan ramai, minim manajemen risiko, dan mendorong transaksi impulsif (FOMO).
2. Platform kuantitatif/institusional yang sangat berat, mahal, rumit dikonfigurasi, membutuhkan infrastruktur besar, dan tidak terintegrasi dengan alur kerja AI Agent pribadi.

Di sisi lain, banyak trader dan investor mengalami kerugian bukan karena tidak punya data, melainkan karena keputusan jual-beli masih bercampur emosi, tidak menghitung ukuran posisi (*position sizing*) dengan benar, tidak tahu kapan harus berhenti (*stop-loss/invalidation*), serta tidak pernah mengaudit kualitas keputusan mereka secara sistematis.

### 1.2 Visi Produk
Menjadikan **Acen Stock** sebagai *Decision Operating System* untuk jual-beli saham yang super ringan, ultra-cepat, transparan, dan pertama di kelasnya yang menggabungkan:
- **Dual-Brain Engine:** Dapat bekerja 100% secara matematis-deterministik (*zero AI, zero hallucination, zero biaya token*) **ATAU** mengaktifkan lapisan AI opsional sebagai analis konteks dan penguji tandingan (*Devil's Advocate*).
- **Emotional Firewall:** Sistem pengaman psikologi trading bawaan yang mencegah keputusan impulsif.
- **Agent-Native Architecture:** Dirancang sejak awal dengan API Key bertingkat dan protokol siap-pakai (REST JSON hemat token + MCP) sehingga AI Agent pribadi dapat mengakses analisis, memantau portofolio, dan menjalankan skenario secara aman.

### 1.3 Nilai Inti Produk (*Product Principles*)
1. **Ringan & Tanpa Bloat:** Satu file binary Rust yang berjalan mulus di perangkat spesifikasi rendah (target RAM idle $< 60\text{ MB}$) tanpa kewajiban memasang database eksternal yang berat.
2. **Matematika Selalu Jadi Panglima:** AI bersifat opsional dan berfungsi sebagai penasihat konteks; AI tidak pernah diizinkan menimpa batas risiko matematis, mengarang harga, atau menghapus *stop-loss*.
3. **Keputusan dalam 3 Detik:** Output utama bukan sekadar grafik rumit, melainkan **"Decision Card"** yang menjawab 5 hal: Aksi (Beli/Tahan/Jual/Hindari), Harga Entry, Stop-Loss, Target Profit, Ukuran Lot ideal, serta alasan pro dan kontra.
4. **Kepatuhan Pasar Lokal & Global:** Mendukung mekanisme khusus Bursa Efek Indonesia (IDX/BEI: satuan lot 100 lembar, fraksi harga/*tick size*, batas ARA/ARB, fee beli/jual dan pajak final) sekaligus pasar saham global (US Equities/ETF).

---

## 2. Inovasi "Super App" (Diferensiator yang Belum Ada di Pasar)

Untuk menjadikan Acen Stock benar-benar berbeda dari aplikasi *charting* atau *screener* biasa, berikut adalah 6 fitur unggulan yang menjadi inti keunggulan produk:

1. **Dual-Brain Switchable Decision Engine (Pure Math vs. Hybrid AI)**  
   Pengguna dapat menekan satu tombol (atau mengatur per strategi) untuk memilih:
   - **Mode Pure Quant (`AI OFF`):** 100% kalkulasi matematis, hasil identik untuk input yang sama (*reproducible*), latensi $< 10\text{ ms}$ per saham, bisa berjalan *offline* setelah data tersinkronisasi.
   - **Mode Hybrid AI (`AI ON`):** Menambahkan analisis berita, laporan keuangan, anomali sentimen, dan narasi risiko dari LLM lokal (Ollama) maupun cloud API (OpenRouter/OpenAI-compatible) dengan bobot terkontrol.

2. **Devil's Advocate / Counter-Thesis Engine**  
   Aplikasi biasa hanya mengonfirmasi bias pengguna (*"saham ini bagus!"*). Acen Stock secara otomatis selalu menghasilkan daftar **"Alasan Terkuat untuk TIDAK Membeli Saham Ini"** sebelum tombol keputusan muncul—baik dari deteksi anomali kuantitatif (volume menipis saat harga naik, valuasi terlalu mahal dibanding historis 5 tahun, rasio utang tinggi, likuiditas harian kecil) maupun kritik tajam dari AI jika diaktifkan.

3. **Emotional Firewall (Anti-FOMO & Anti-Revenge Trading Lock)**  
   Lapisan proteksi perilaku yang dapat dikonfigurasi:
   - Mendeteksi kondisi rawan emosi (misalnya: pengguna baru saja mengalami 2–3 kali *stop-loss* beruntun, atau saham sudah naik terlalu jauh dari rata-rata bergerak/*overextended*).
   - Mengaktifkan *"Cooling-Off Timer"* dan *"Pre-Trade Friction Checklist"* sehingga pengguna tidak bisa asal menandai rencana beli sebagai *"Approved"* saat sedang panik atau FOMO.

4. **What-If Portfolio Stress Simulator**  
   Sebelum memutuskan beli, Acen Stock mensimulasikan secara instan apa yang terjadi pada keseluruhan portofolio jika saham tersebut dibeli: seberapa besar konsentrasi sektor melonjak, seberapa tinggi korelasi dengan saham yang sudah dimiliki, dan berapa total kerugian maksimal (*Portfolio Heat*) jika semua *stop-loss* tersentuh bersamaan.

5. **Decision DNA & Auto-Postmortem Journal**  
   Setiap kali pengguna mencatat transaksi, sistem menyimpan **"DNA Keputusan"** (*snapshot* indikator teknikal, skor fundamental, rezim pasar, kondisi psikologis, dan rekomendasi sistem saat itu). Ketika posisi ditutup, Acen Stock otomatis melakukan postmortem: membedakan antara *"Good Decision, Bad Outcome"* (disiplin sistem tapi pasar berbalik) versus *"Bad Decision, Lucky Outcome"* (melanggar aturan tapi kebetulan untung), serta membantu kalibrasi bobot indikator secara objektif.

6. **Agent-First Intelligence Gateway (API Key + MCP + Low-Token Briefings)**  
   Alih-alih memaksa AI Agent mengunduh ribuan baris data mentah yang boros token, Acen Stock menyediakan endpoint khusus agent yang mengembalikan ringkasan terstruktur siap-nalar (*compact JSON*) dan dukungan **Model Context Protocol (MCP)**, dilengkapi API Key dengan izin granular (*read-only, paper-trade, webhook trigger*).

---

## 3. Target Pengguna & Persona

| Persona | Profil Singkat | Kebutuhan Utama | Fitur Kunci yang Dipakai |
| :--- | :--- | :--- | :--- |
| **Solo Quant / Tech-Savvy Trader** | Pengguna mandiri yang ingin sistem cepat, *self-hosted*, bebas langganan mahal, dan bisa dikustomisasi. | Keputusan objektif berbasis angka, backtest cepat, dan integrasi dengan AI Agent pribadi. | Pure Quant Engine, Agent API/MCP, Strategy Profiles, Backtest Sandbox. |
| **Busy Swing & Position Investor** | Profesional yang tidak punya waktu memantau layar sepanjang hari. | Ringkasan harian dalam 3 detik, kalkulasi lot otomatis, peringatan entry/exit via Telegram/Discord. | 3-Second Decision Card, ATR Position Sizing, Webhook Alerts, Devil's Advocate. |
| **Disciplined Portfolio Builder** | Investor yang fokus menjaga modal dari kerugian besar (*drawdown*). | Kontrol eksposur sektor, batas risiko portofolio, dan pencegahan keputusan emosional. | Emotional Firewall, Portfolio Stress Simulator, Decision DNA Journal. |
| **AI Agent / Autonomous Co-Pilot** | Sistem agen otonom milik pengguna yang memantau pasar dan menyusun laporan harian. | Akses API aman ber-*scope*, respons deterministik hemat token, dan *event streaming*. | Scoped API Keys, Agent Briefing Endpoint, MCP Server, Audit Logs. |

---

## 4. Lingkup Fitur Lengkap (*Functional Requirements*)

### 4.1 Modul Ingestion & Normalisasi Data Pasar
- Adapter multi-sumber (*pluggable data providers*): Yahoo Finance / yfinance-compatible endpoint, penyedia data IDX/BEI, CSV/JSON import manual untuk data lokal/*offline*, dan ekstensi feed broker/API pihak ketiga.
- Penyimpanan cache lokal OHLCV (`15m`, `1h`, `1d`, `1w`) serta *snapshot* fundamental (EPS, PER, PBV, ROE, DER, Revenue Growth, Free Cash Flow, Dividend Yield).
- **Normalisasi aturan pasar (*Market Rules Engine*):**
  - **Pasar IDX/BEI:** 1 lot = 100 lembar, pembulatan fraksi harga sesuai rentang harga IDX, estimasi fee beli (default $0.15\%$) dan fee jual + pajak final (default $0.25\%$), deteksi batas ARA/ARB, filter likuiditas (rata-rata nilai transaksi harian minimal agar terhindar dari saham gorengan tidak likuid).
  - **Pasar US/Global:** mendukung *fractional/whole shares*, mata uang USD, konversi kurs opsional untuk konsolidasi portofolio multi-mata uang.

### 4.2 Modul Decision & Quantitative Engine (*Pure Math Core*)
- Evaluasi saham menghasilkan **Composite Score ($0$ sampai $100$)** yang dapat diaudit sampai ke rumus paling dasar.
- Profil Strategi Bawaan yang dapat dikustomisasi bobotnya:
  - **Swing Momentum:** fokus tren jangka pendek-menengah, *breakout* volume, ATR *stop-loss*.
  - **Value + Quality Investing:** fokus *margin of safety*, ROE, valuasi di bawah rata-rata historis, kesehatan utang.
  - **Mean Reversion / Buy on Weakness:** fokus area *support* kuat, RSI *oversold* terkonfirmasi, divergensi positif.
  - **Custom Formula Profile:** pengguna mengatur bobot dan ambang batas sendiri dalam format konfigurasi JSON/TOML.
- Semua perhitungan uang dan harga menggunakan tipe desimal presisi tetap (`rust_decimal`), bukan *floating-point* biner, untuk mencegah galat pembulatan finansial.

### 4.3 Modul Risk Management & Position Sizing
Menghitung otomatis sebelum keputusan diambil:
- Harga Entry Optimal (*Market / Limit* di zona *support* atau *breakout*).
- Harga Stop-Loss (berbasis *ATR multiplier* atau struktur *Swing Low* terakhir, dibulatkan ke fraksi harga pasar).
- Target Profit Bertingkat (`TP1`, `TP2`, `TP3`) serta opsi *Trailing Stop* otomatis.
- **Risk-to-Reward Ratio (R:R):** Sistem memberi peringatan keras atau menolak sinyal beli jika R:R di bawah ambang minimum (default $1:2$).
- Kalkulasi Ukuran Lot Maksimal berbasis batas risiko per transaksi (misalnya maksimal $1\%$ atau $2\%$ dari total ekuitas) dan batas maksimal alokasi per saham (misalnya maksimal $15\%$ portofolio).
- **Portfolio Heat Monitor:** menghitung total risiko terbuka seluruh posisi aktif terhadap ekuitas.

### 4.4 Modul AI Decision Layer (Opsional & Pluggable)
- Dapat dihidupkan/dimatikan secara global, per strategi, atau per permintaan analisis.
- Mendukung **3 mode operasi AI**:
  1. **`OFF` (Pure Calculation):** $0\%$ keterlibatan AI, $100\%$ kalkulasi Rust.
  2. **`ADVISORY` (Co-Pilot Narasi & Counter-Thesis):** AI membaca hasil kalkulasi kuantitatif + ringkasan berita/katalis terbaru untuk menyusun narasi bahasa manusia dan *Devil's Advocate*, tanpa mengubah skor matematis.
  3. **`HYBRID` (Weighted Signal + Risk Veto):** AI menghasilkan skor sentimen kualitatif terstruktur ($-10$ sampai $+10$) yang hanya memengaruhi maksimal $15\%\text{–}20\%$ dari skor akhir, serta memiliki **Veto Warning** jika mendeteksi risiko kritis (misalnya kasus hukum, suspensi bursa, isu gagal bayar, dilusi ekstrem).
- **Aturan Pagar AI (*Hard Guardrails*):**
  - AI menerima data angka yang sudah dihitung Rust dalam format JSON terverifikasi; AI dilarang menghitung ulang harga/lot sendiri.
  - AI tidak dapat meloloskan saham yang gagal filter likuiditas atau gagal rasio Risk-to-Reward.
  - Output AI divalidasi dengan skema JSON ketat; jika provider AI *timeout* atau *error*, sistem otomatis melakukan *fallback* mulus ke Mode Pure Calculation tanpa membuat aplikasi gagal.
- Mendukung penyedia LLM fleksibel: **Ollama lokal** (*offline*/hemat biaya), **OpenRouter**, **OpenAI-compatible API**, **Anthropic**, atau **Gemini API**.

### 4.5 Modul Emotional Firewall & Pre-Trade Discipline
Aturan proteksi otomatis yang dapat diatur pengguna:
- **Overextended Guard:** Peringatan jika harga berada di atas batas wajar (misalnya $> 2.5 \times \text{ATR}$ di atas EMA 20) untuk mencegah beli di pucuk.
- **Loss Streak Cooldown:** Jika pengguna mengalami $N$ kali *loss* beruntun dalam $X$ hari, sistem otomatis memotong rekomendasi ukuran posisi menjadi $50\%$ (*defensive sizing*) atau mengaktifkan jeda waktu evaluasi.
- **Max Daily/Weekly Trades:** Mencegah *overtrading*.
- **Pre-Trade Checklist:** Konfirmasi singkat sebelum posisi dicatat ke portofolio aktif (Alasan entry jelas, Stop-loss diterima secara mental, Tidak melanggar batas sektor).

### 4.6 Modul Portofolio, Paper Trading & Decision Journal
- Pencatatan portofolio real (*manual entry* / import mutasi) dan portofolio simulasi (*Paper Trading Sandbox*).
- Pelacakan *real-time/periodic* PnL (*Realized & Unrealized*), *net return* setelah fee & pajak, *win rate*, *profit factor*, *expectancy*, dan *max drawdown*.
- **Decision DNA Snapshot:** Setiap entry/exit menyimpan JSON lengkap kondisi sistem saat transaksi dibuat.
- **Auto-Postmortem Report:** Analisis berkala (mingguan/bulanan) yang membandingkan performa keputusan yang mengikuti sinyal sistem versus keputusan yang melanggar sinyal.

### 4.7 Modul Backtest & Time-Travel Replay (*Fast Rust Engine*)
- Menguji profil strategi (bobot indikator, parameter SL/TP, filter rezim) pada data historis bertahun-tahun dalam hitungan milidetik menggunakan paralelisme CPU Rust.
- Metrik evaluasi: CAGR, Max Drawdown, Sharpe/Sortino Ratio, Win Rate, Average R-Multiple, dan Equity Curve.
- Mendukung perbandingan A/B antara dua profil strategi secara langsung.

### 4.8 Modul Agent API, API Key Management & Notifikasi
- Panel manajemen API Key mandiri dengan kontrol izin (*scopes*), masa berlaku, *rate limit*, dan tombol pencabutan instan (*revoke*).
- Endpoint REST API v1 lengkap dengan dokumentasi OpenAPI/Swagger otomatis.
- Endpoint khusus **MCP (Model Context Protocol)** agar AI Agent pribadi dapat memanggil fungsi Acen Stock sebagai *native tools*.
- Webhook keluar (*outbound webhooks*) ke Discord, Telegram, n8n, atau endpoint kustom untuk alert harga, perubahan sinyal (misal `WAIT` menjadi `BUY`), dan peringatan Stop-Loss/Take-Profit.

---

## 5. Logika Pengambilan Keputusan (*Decision & Scoring Logic*)

### 5.1 Alur Pipeline Pengambilan Keputusan
Setiap permintaan evaluasi saham melewati **6 gerbang berurutan (*Deterministic Pipeline*)**:

1. **Gerbang 1 — Data Integrity & Liquidity Gate (*Hard Filter*)**
   - Memeriksa kelengkapan data historis (minimal 60–200 candle untuk indikator jangka panjang).
   - Memeriksa likuiditas minimum (misalnya rata-rata nilai transaksi 20 hari terakhir minimal Rp 1 Miliar untuk saham IDX agar mudah masuk-keluar).
   - Jika gagal: keputusan langsung berstatus **`AVOID` (Illiquid / Data Insufficient)**.

2. **Gerbang 2 — Market Regime Detection**
   - Mengevaluasi indeks acuan (IHSG untuk pasar Indonesia, S&P 500 untuk US) menggunakan posisi terhadap EMA 50 & EMA 200 serta volatilitas (ATR relatif).
   - Klasifikasi rezim: `BULL_TREND`, `SIDEWAYS_CHOP`, `BEAR_DEFENSIVE`, atau `HIGH_VOLATILITY_CRASH`.
   - Pada rezim `BEAR_DEFENSIVE`, ambang skor beli otomatis dinaikkan (lebih selektif) dan batas ukuran posisi dikurangi otomatis.

3. **Gerbang 3 — Multi-Factor Quantitative Scoring (Skala 0 – 100)**  
   Skor komposit dihitung dari 5 pilar terukur dengan bobot default (dapat diubah per profil strategi):

   | Pilar Analisis | Bobot Default (Swing) | Bobot Default (Value) | Indikator & Logika Kuantitatif |
   | :--- | :---: | :---: | :--- |
   | **1. Tren & Struktur Harga** | 30% | 15% | Alignment EMA 20 / EMA 50 / EMA 200, kemiringan (*slope*) tren, posisi harga terhadap struktur *Higher High / Higher Low*, jarak dari Support & Resistance terdekat. |
   | **2. Momentum & Timing** | 20% | 10% | RSI 14 (zona sehat 45–68 untuk *trend-following*; $< 35$ dengan divergensi untuk *mean reversion*), MACD Histogram momentum, Stochastic/ADX untuk kekuatan tren. |
   | **3. Volume & Order Flow** | 20% | 10% | Volume Z-Score (lonjakan volume dibanding rata-rata 20 hari), On-Balance Volume (OBV) trend, posisi harga terhadap VWAP, serta rasio akumulasi/distribusi (termasuk *net foreign flow* jika tersedia pada data IDX). |
   | **4. Fundamental & Valuasi** | 15% | 50% | PER & PBV relatif terhadap median historis/sektor, ROE, Debt-to-Equity Ratio (DER), pertumbuhan laba/pendapatan YoY, Free Cash Flow positif, serta Dividend Yield. |
   | **5. Kualitas Risiko & Reward** | 15% | 15% | Rasio Risk-to-Reward (jarak ke Resistance/TP1 dibagi jarak ke Support/SL), rasio volatilitas ATR terhadap harga, serta penalti jika harga terlalu jauh dari EMA 20 (*overextended*). |

4. **Gerbang 4 — Risk & Position Sizing Calculation**
   - **Penentuan Stop-Loss:** memilih nilai paling konservatif antara $(\text{Entry\_Price} - k \times \text{ATR}_{14})$ dan $(\text{Support / Swing Low} - \text{buffer } 1\text{–}2\text{ tick})$.
   - **Perhitungan Risiko per Lembar:**
     $$\text{Risk\_Per\_Share} = \text{Entry\_Price} - \text{Stop\_Loss\_Price} + \text{Estimasi\_Fee\_Dan\_Slippage}$$
   - **Perhitungan Risiko Maksimal dalam Uang:**
     $$\text{Max\_Risk\_Money} = \text{Total\_Equity} \times \text{Risk\_Percent\_Per\_Trade}$$
   - **Jumlah Lembar Ideal:**
     $$\text{Raw\_Shares} = \frac{\text{Max\_Risk\_Money}}{\text{Risk\_Per\_Share}}$$
   - **Untuk IDX:**
     $$\text{Ideal\_Lots} = \left\lfloor \frac{\text{Raw\_Shares}}{100} \right\rfloor$$
     *(dibatasi lagi oleh `Max_Allocation_Per_Stock`, misal maksimal $15\%$ dari ekuitas, dan sisa kapasitas Portfolio Heat).*
   - **Perhitungan Risk-to-Reward:**
     $$\text{RR\_Ratio} = \frac{\text{TP1\_Price} - \text{Entry\_Price}}{\text{Entry\_Price} - \text{Stop\_Loss\_Price}}$$
     Jika $\text{RR\_Ratio} < 2.0$ (default), status sinyal beli otomatis diturunkan menjadi **`WAIT` (Poor Risk-Reward)**.

5. **Gerbang 5 — Optional AI Context & Devil's Advocate Layer**
   - Jika Mode AI = `OFF`: langkah ini dilewati penuh; *Devil's Advocate* diisi oleh daftar *red flags* kuantitatif deterministik.
   - Jika Mode AI = `ADVISORY` atau `HYBRID`:
     - Rust menyusun prompt terstruktur berisi ringkasan skor kuantitatif, level teknikal, rasio fundamental, dan potongan berita/katalis terbaru.
     - LLM mengembalikan JSON tervalidasi berisi: `sentiment_score` ($-10$ sampai $+10$), `thesis_summary`, `counter_thesis_points` (minimal 3 risiko tandingan), `catalyst_watch`, dan `veto_flag` (boolean + alasan).
     - Pada Mode `HYBRID`, skor akhir disesuaikan sebesar:
       $$\text{Final\_Score} = (\text{Quant\_Score} \times 0.85) + (\text{Normalized\_AI\_Score} \times 0.15)$$
     - Jika `veto_flag == true`, keputusan beli diturunkan menjadi **`HOLD / REVIEW REQUIRED`** disertai alasan jelas.

6. **Gerbang 6 — Emotional Firewall & Final Verdict Mapping**
   - Memetakan `Final_Score` + status gerbang risiko ke keputusan akhir:
     - $80 \text{ – } 100$ (semua gerbang lulus): **`STRONG BUY`**
     - $65 \text{ – } 79$ (semua gerbang lulus): **`BUY / ACCUMULATE`**
     - $45 \text{ – } 64$ (atau gagal R:R / menunggu *pullback*): **`WAIT / HOLD`**
     - $30 \text{ – } 44$ (untuk saham yang dimiliki): **`REDUCE / TIGHTEN STOP`**
     - $0 \text{ – } 29$ (atau menembus *stop-loss*/invalidasi): **`SELL / AVOID`**
   - Jika *Emotional Firewall* aktif (misalnya pengguna sedang dalam *loss streak* atau saham *overextended*), status tetap ditampilkan namun disertai label peringatan perilaku dan rekomendasi penyesuaian ukuran posisi.

### 5.2 Logika Keputusan Jual (*Exit & Position Management*)
Keputusan jual sering lebih sulit daripada beli. Acen Stock menyediakan aturan keluar deterministik untuk setiap posisi aktif:
1. **Hard Stop-Loss:** Harga penutupan atau intraday menyentuh level invalidasi awal $\rightarrow$ Sinyal **`SELL` (Cut Loss)**.
2. **Trailing Stop Dinamis (*Chandelier Exit / ATR Trail*):** Saat profit mencapai minimal $1R$ (1 kali risiko awal), *stop-loss* otomatis digeser ke titik impas (*Breakeven + fee*). Saat tren berlanjut, *trailing stop* mengikuti $(\text{Highest High sejak entry} - 2 \times \text{ATR})$.
3. **Partial Take Profit:** Opsi jual sebagian (misal $50\%$ posisi di `TP1` saat R:R $1:2$ tercapai) dan membiarkan sisanya berjalan dengan *trailing stop*.
4. **Time-Stop:** Jika setelah $N$ hari bursa harga tidak bergerak signifikan dan momentum melemah, sistem menyarankan rotasi modal ke peluang lebih baik.
5. **Fundamental Deterioration Alert:** Jika laporan keuangan terbaru memicu penurunan skor fundamental drastis (misalnya laba turun tajam atau DER melonjak melampaui batas).

---

## 6. Arsitektur Sistem (*Rust-Native Modular Monolith*)

### 6.1 Filosofi Arsitektur
Acen Stock menggunakan pola **Hexagonal Architecture (Ports & Adapters)** yang dikemas sebagai **Modular Monolith** dalam satu *executable binary* Rust. Pendekatan ini dipilih agar:
- Instalasi cukup satu perintah atau satu Docker container super kecil (*image* $< 30\text{–}50\text{ MB}$).
- Tidak ada latensi jaringan antar-*microservice* untuk perhitungan kuantitatif.
- Setiap modul terpisah tegas lewat *Rust Traits* sehingga mudah diuji (*unit/integration test*) dan mudah diperluas (misalnya menambah broker baru, data feed baru, atau AI provider baru).

### 6.2 Lapisan & Komponen Sistem
1. **Presentation & Interface Layer**
   - **Embedded Web UI:** Antarmuka web ringan (Vanilla HTML/CSS/JS + HTMX tanpa *framework* raksasa) yang dibundel langsung ke dalam binary menggunakan `rust-embed`.
   - **REST API & OpenAPI Server:** Berbasis `axum` untuk UI, integrasi eksternal, dan AI Agent.
   - **MCP Server Endpoint:** Endpoint JSON-RPC / SSE sesuai spesifikasi *Model Context Protocol* agar AI Agent dapat langsung menemukan dan memanggil *tool* Acen Stock.
   - **CLI / TUI Mode:** Perintah terminal cepat (misalnya `acen eval BBCA.JK --no-ai` atau `acen serve`) untuk pengguna *power-user* dan skrip otomasi.

2. **Security & Gateway Middleware Layer**
   - Autentikasi ganda: Session/JWT untuk Web UI pengguna lokal, serta Scoped API Key (`Authorization: Bearer acen_...`) untuk AI Agent & integrasi pihak ketiga.
   - Rate Limiter per API Key (berbasis *token bucket*).
   - Audit Logger otomatis untuk setiap pemanggilan endpoint sensitif.

3. **Core Application & Domain Layer (Pure Rust)**
   - **Market Data Service:** Scheduler sinkronisasi data, cache manager, normalisasi fraksi harga IDX/US.
   - **Quant Engine:** Komputasi indikator teknikal, skor fundamental, *market regime*, dan *composite scoring*. Memanfaatkan `rayon` untuk pemindaian (*screening*) ratusan saham secara paralel di semua core CPU.
   - **Risk & Simulation Engine:** Kalkulasi lot, ATR *stop-loss*, R:R, Portfolio Heat, dan What-If Stress Simulator.
   - **Emotional Firewall Engine:** Evaluasi riwayat transaksi terbaru, frekuensi trading, dan *overextension check*.
   - **Backtest & Replay Engine:** Simulator historis deterministik dengan model biaya transaksi dan *slippage* realistis.
   - **AI Orchestrator (Optional Module):** Trait `AiAdvisor` dengan implementasi adapter untuk Ollama, OpenRouter, dan OpenAI-compatible endpoints, dilengkapi *circuit breaker*, timeout ketat, dan validasi JSON schema.
   - **Notification & Webhook Dispatcher:** Pengirim alert asinkron ke Telegram, Discord, dan webhook kustom dengan mekanisme *retry*.

4. **Infrastructure & Persistence Layer**
   - **Primary Database:** SQLite 3 dengan mode **WAL (Write-Ahead Logging)**, *foreign keys* aktif, dan *connection pool* asinkron (`sqlx`).
   - **In-Memory Cache:** Cache ringkas (`moka`) untuk menyimpan hasil evaluasi terakhir dan *market snapshot* agar respons API berulang selesai dalam $< 1\text{ ms}$.
   - **Secret Vault:** Enkripsi lokal untuk menyimpan API Key penyedia LLM atau data provider pihak ketiga menggunakan enkripsi simetris (`ChaCha20-Poly1305` / `AES-256-GCM`) dengan *master key* dari *environment variable*.

### 6.3 Alur Data End-to-End
1. Scheduler atau permintaan user/agent memicu pengambilan data pasar terbaru $\rightarrow$ disimpan & dinormalisasi di SQLite.
2. Quant Engine memuat seri OHLCV + fundamental $\rightarrow$ menghitung indikator dan skor 5 pilar secara deterministik.
3. Risk Engine membaca *state* portofolio aktif $\rightarrow$ menghitung lot, SL/TP, R:R, dan dampak *stress-test* portofolio.
4. Jika AI diaktifkan $\rightarrow$ AI Orchestrator mengirim ringkasan terstruktur ke LLM $\rightarrow$ menerima sentimen & Counter-Thesis $\rightarrow$ divalidasi oleh Hard Guardrails.
5. Emotional Firewall memeriksa kondisi disiplin trader $\rightarrow$ melampirkan status/peringatan psikologis.
6. Hasil akhir (*Decision Card*) disimpan ke tabel `decision_signals`, dikirim ke UI/API/Agent, dan memicu Webhook jika kondisi alert terpenuhi.

---

## 7. Desain Database Lengkap

### 7.1 Pemilihan Database
- **Default:** **SQLite (WAL Mode)** via `sqlx` (*compile-time checked SQL queries*). Sangat ideal untuk aplikasi super ringan: satu file `.db` mudah dibackup, tidak perlu instal server DB terpisah, mendukung jutaan baris OHLCV dengan indeks komposit yang tepat.
- **Skalabilitas Opsional:** Karena menggunakan abstraksi *repository* dan SQL standar, sistem disiapkan agar di masa depan dapat bermigrasi ke PostgreSQL / TimescaleDB bila digunakan multi-user skala besar.

### 7.2 Skema Tabel Inti

| Nama Tabel | Deskripsi & Fungsi | Kolom Kunci & Tipe Data Utama | Indeks Penting |
| :--- | :--- | :--- | :--- |
| **`assets`** | Master daftar saham/ETF (IDX & Global). | `id` (TEXT PK), `ticker` (TEXT UNIQUE, mis. `BBCA.JK`), `name`, `market` (IDX/US), `sector`, `currency`, `lot_size` (INT: 100 IDX, 1 US), `is_active` (BOOL), `updated_at` | `idx_assets_market_sector` |
| **`ohlcv_candles`** | Data historis harga & volume per timeframe. | `asset_id` (FK), `timeframe` (15m/1h/1d/1w), `ts` (INT Unix epoch), `open`, `high`, `low`, `close` (TEXT/NUMERIC desimal), `volume` (INT), `value_traded` (TEXT), `net_foreign` (TEXT nullable) | `PRIMARY KEY (asset_id, timeframe, ts)` |
| **`fundamental_snapshots`** | Data fundamental periodik emiten. | `id` (PK), `asset_id` (FK), `period` (mis. `2026-Q3`), `per`, `pbv`, `roe`, `der`, `eps`, `revenue_growth_yoy`, `net_margin`, `fcf`, `dividend_yield`, `fetched_at` | `idx_fund_asset_period` |
| **`strategy_profiles`** | Konfigurasi bobot indikator, parameter risiko, dan pengaturan AI. | `id` (PK), `name`, `description`, `weights_json` (bobot 5 pilar), `risk_params_json` (risk_pct, min_rr, atr_mult), `ai_mode` (OFF/ADVISORY/HYBRID), `ai_max_weight`, `is_default` | `idx_strategy_default` |
| **`decision_signals`** | Riwayat hasil evaluasi & Decision Card per saham. | `id` (PK), `asset_id` (FK), `strategy_id` (FK), `evaluated_at`, `market_regime`, `quant_score`, `ai_adjustment`, `final_score`, `verdict` (STRONG_BUY/BUY/WAIT/REDUCE/SELL/AVOID), `entry_price`, `stop_loss`, `tp1`, `tp2`, `rr_ratio`, `suggested_lots`, `breakdown_json`, `counter_thesis_json`, `firewall_flags_json` | `idx_signals_asset_time`, `idx_signals_verdict` |
| **`ai_analyses`** | Log audit pemanggilan AI untuk transparansi & kontrol biaya token. | `id` (PK), `signal_id` (FK), `provider` (ollama/openrouter/dll), `model_name`, `prompt_tokens`, `completion_tokens`, `latency_ms`, `sentiment_score`, `veto_flag`, `raw_structured_json`, `created_at` | `idx_ai_signal` |
| **`portfolios`** | Mendukung banyak portofolio (Real IDX, Real US, Paper Sandbox). | `id` (PK), `name`, `mode` (REAL/PAPER), `base_currency`, `initial_capital`, `cash_balance`, `max_portfolio_heat_pct`, `max_sector_exposure_pct`, `created_at` | — |
| **`positions`** | Posisi saham yang sedang terbuka (*open positions*). | `id` (PK), `portfolio_id` (FK), `asset_id` (FK), `quantity_shares`, `avg_entry_price`, `current_stop_loss`, `trailing_stop_active`, `tp1_price`, `tp2_price`, `opened_at`, `entry_signal_id` (FK) | `idx_pos_portfolio_asset` |
| **`trade_journal`** | Catatan transaksi & Decision DNA untuk Auto-Postmortem. | `id` (PK), `portfolio_id` (FK), `asset_id` (FK), `side` (BUY/SELL), `quantity_shares`, `exec_price`, `fees_and_tax`, `executed_at`, `followed_system` (BOOL), `emotion_tag`, `user_notes`, `decision_dna_json`, `realized_pnl`, `r_multiple`, `postmortem_grade` | `idx_journal_portfolio_time` |
| **`emotional_firewall_events`** | Log pemicu proteksi psikologis. | `id` (PK), `portfolio_id` (FK), `rule_triggered` (LOSS_STREAK/OVEREXTENDED/OVERTRADING), `severity`, `cooldown_until`, `override_by_user` (BOOL), `created_at` | `idx_firewall_time` |
| **`api_keys`** | Kunci akses API untuk AI Agent & integrasi eksternal. | `id` (PK), `name`, `key_prefix` (8 karakter pertama untuk lookup), `key_hash` (Argon2id/SHA-256), `scopes_json`, `rate_limit_rpm`, `allowed_ips_json`, `expires_at`, `last_used_at`, `is_revoked` (BOOL), `created_at` | `idx_apikey_prefix` |
| **`api_audit_logs`** | Jejak audit setiap request API/Agent. | `id` (PK), `api_key_id` (FK nullable), `method`, `path`, `status_code`, `latency_ms`, `client_ip`, `request_summary`, `created_at` | `idx_audit_key_time` |
| **`webhooks`** | Konfigurasi notifikasi keluar (Discord/Telegram/Custom). | `id` (PK), `name`, `target_type`, `target_url_encrypted`, `events_json`, `is_active`, `last_triggered_at` | — |

---

## 8. Tech Stack & Daftar Library (*Crates*) Rust Lengkap

Seluruh backend dan engine dibangun menggunakan **Rust (Edition 2021/2024, MSRV 1.82+)**. Pemilihan crate diprioritaskan pada stabilitas, performa tinggi, keamanan memori, dan ukuran binary yang tetap ramping.

| Kategori | Crate Rust | Fungsi Utama | Alasan Pemilihan |
| :--- | :--- | :--- | :--- |
| **Async Runtime** | `tokio` | Runtime asinkron multi-thread untuk I/O jaringan, scheduler, dan server HTTP. | Standar industri ekosistem Rust, sangat stabil dan cepat. |
| **Web & API Server** | `axum`, `tower`, `tower-http` | Routing REST API, middleware auth, CORS, kompresi gzip/brotli, dan SSE/WebSocket. | Ergonomis, modular, *zero-cost abstraction*, terintegrasi penuh dengan Tokio. |
| **Dokumentasi API** | `utoipa`, `utoipa-swagger-ui` | Menghasilkan skema OpenAPI 3.1 otomatis dari struct Rust + UI Swagger interaktif. | Memastikan dokumentasi API untuk AI Agent dan developer selalu sinkron dengan kode. |
| **Database & Migrasi** | `sqlx` (`sqlite`, `runtime-tokio`, `migrate`, `macros`) | Akses SQLite asinkron, migrasi skema otomatis saat startup, verifikasi query saat *compile-time*. | Ringan, tanpa ORM berat, mencegah kesalahan tipe data SQL sejak kompilasi. |
| **Presisi Finansial** | `rust_decimal`, `rust_decimal_macros` | Aritmetika harga saham, lot, fee, pajak, dan PnL dengan presisi desimal eksak. | Menghindari galat pembulatan *floating-point* (seperti $0.1 + 0.2 \neq 0.3$) pada uang. |
| **Komputasi Kuantitatif & Paralelisme** | Modul internal `acen-quant` (pure Rust) + `rayon` + `statrs` | Indikator teknikal (EMA, SMA, RSI, MACD, ATR, VWAP, OBV), statistik (Z-score, korelasi, Sharpe), dan pemindaian paralel multi-core. | Menjaga binary tetap kecil & compile cepat tanpa dependensi raksasa, namun tetap ultra-cepat via paralelisme `rayon`. |
| **Serialisasi & Skema** | `serde`, `serde_json`, `toml`, `schemars` | Parsing/serialisasi JSON API, konfigurasi profil strategi, dan validasi skema output LLM/MCP. | Standar *de-facto* Rust dengan performa serialisasi sangat tinggi. |
| **HTTP Client (Data & AI)** | `reqwest` (`json`, `rustls-tls`, `gzip`) | Mengambil data pasar, memanggil API Ollama/OpenRouter/OpenAI, dan mengirim webhook. | Menggunakan `rustls` murni Rust (tanpa ketergantungan OpenSSL sistem), mudah untuk *static build*. |
| **Keamanan & Kriptografi** | `argon2`, `sha2`, `hmac`, `chacha20poly1305`, `rand`, `zeroize` | Hashing API Key, generasi token aman, enkripsi rahasia (LLM key/webhook URL) di database, dan penghapusan memori sensitif. | Keamanan kelas produksi dengan algoritma kriptografi modern. |
| **Rate Limiting & Cache** | `governor`, `moka` | Pembatasan laju request per API Key dan caching in-memory ber-TTL dengan *concurrent access*. | Melindungi server dari loop tak sengaja oleh AI Agent dan mempercepat respons berulang. |
| **Waktu & Scheduler** | `chrono`, `chrono-tz`, `tokio-cron-scheduler` | Penanganan zona waktu pasar (`Asia/Jakarta` untuk IDX, `America/New_York` untuk US) dan penjadwalan sinkronisasi data otomatis. | Krusial untuk akurasi jam buka-tutup bursa dan perhitungan candle harian. |
| **CLI & Konfigurasi** | `clap`, `dotenvy`, `figment` | Antarmuka baris perintah (`acen serve`, `acen eval`, `acen key create`) dan konfigurasi hierarkis (file + env). | Memudahkan penggunaan baik secara interaktif maupun via skrip/headless server. |
| **Observability** | `tracing`, `tracing-subscriber` | Logging terstruktur (JSON/pretty) untuk melacak latensi kalkulasi, panggilan AI, dan audit keamanan. | Memudahkan debugging dan pemantauan performa di server pribadi. |
| **Asset Bundling** | `rust-embed` | Menyematkan seluruh file Web UI (HTML/CSS/JS) langsung ke dalam binary Rust. | Menghasilkan benar-benar satu file executable tanpa repot mengatur folder statis. |
| **Pengujian & Validasi** | `wiremock`, `proptest`, `criterion` | Mock API eksternal saat testing, *property-based testing* untuk rumus risiko, dan *benchmarking* kecepatan engine. | Menjamin logika hitung uang dan sinyal tidak memiliki bug tersembunyi. |

---

## 9. Desain API & Sistem API Key untuk AI Agent

### 9.1 Manajemen & Keamanan API Key
Agar AI Agent pribadi (maupun automasi n8n/Discord/Telegram) dapat terhubung dengan aman tanpa membahayakan data atau portofolio:
- **Format Key:** `acen_live_<8_char_prefix>_<32_char_random_base62>` (atau `acen_test_` untuk sandbox).
- **Penyimpanan Aman:** Kunci penuh hanya ditampilkan **satu kali** saat dibuat. Database hanya menyimpan `key_prefix` (untuk pencarian cepat) dan `key_hash` (hash Argon2id atau HMAC-SHA256).
- **Scoped Permissions (RBAC Granular):**
  - `market:read` — Membaca harga, indikator teknikal, fundamental, dan daftar watchlist.
  - `signal:read` — Mengambil hasil evaluasi dan Decision Card yang sudah ada.
  - `signal:run` — Memicu evaluasi baru (dengan opsi batas apakah diizinkan memakai mode AI agar tidak menguras kuota token).
  - `portfolio:read` — Membaca posisi aktif, ekuitas, dan Portfolio Heat.
  - `portfolio:simulate` — Menjalankan What-If Portfolio Stress Simulator (tanpa mengubah data).
  - `journal:write` — Mencatat catatan analisis atau transaksi paper trading.
  - `admin:keys` — Membuat/mencabut API Key (hanya untuk admin lokal, tidak disarankan untuk agent).
- **Proteksi Tambahan:** Rate limit per menit (misalnya 60 req/menit per key), batas tanggal kedaluwarsa opsional, tombol **Instant Kill-Switch** untuk menonaktifkan seluruh akses agent dalam 1 klik, serta audit log lengkap untuk setiap panggilan.

### 9.2 Daftar Endpoint REST API v1 Utama

| Method & Endpoint | Scope Wajib | Fungsi |
| :--- | :--- | :--- |
| `GET /api/v1/health` | Public | Cek status server, versi, mode AI, dan status sinkronisasi database. |
| `POST /api/v1/signals/evaluate` | `signal:run` | Evaluasi *real-time*/terbaru untuk 1 ticker atau batch ticker dengan parameter `ai_mode: off / advisory / hybrid` dan `strategy_id`. |
| `GET /api/v1/agent/briefing/{ticker}` | `signal:read` | Endpoint **khusus AI Agent**: mengembalikan JSON ultra-ringkas (hemat token) berisi skor, verdict, entry/SL/TP, lot, pro/kontra, dan status firewall. |
| `GET /api/v1/screener/top` | `signal:read` | Mengambil daftar saham dengan skor tertinggi yang lulus seluruh gerbang risiko pada rezim pasar saat ini. |
| `POST /api/v1/portfolio/simulate` | `portfolio:simulate` | Menjalankan What-If Stress Test sebelum membeli saham tertentu. |
| `GET /api/v1/portfolio/summary` | `portfolio:read` | Ringkasan ekuitas, kas, posisi terbuka, eksposur sektor, dan total Portfolio Heat. |
| `POST /api/v1/journal/entries` | `journal:write` | Mencatat transaksi baru (real/paper) lengkap dengan Decision DNA otomatis. |
| `GET /api/v1/journal/postmortem` | `portfolio:read` | Laporan evaluasi disiplin dan performa historis. |
| `POST /api/v1/backtest/run` | `signal:run` | Menjalankan simulasi historis strategi pada rentang tanggal dan daftar ticker tertentu. |
| `POST /api/v1/keys` & `DELETE /api/v1/keys/{id}` | `admin:keys` | Membuat atau mencabut API Key. |
| `GET/POST /api/v1/mcp` | Sesuai tool | Endpoint **Model Context Protocol (MCP)** agar AI Agent bisa memanggil tool seperti `evaluate_stock`, `simulate_buy`, `get_portfolio_risk`, dan `screen_market`. |

### 9.3 Contoh Respons JSON Hemat Token untuk AI Agent (`GET /api/v1/agent/briefing/BBCA.JK`)

```json
{
  "ticker": "BBCA.JK",
  "market": "IDX",
  "evaluated_at": "2026-12-07T09:15:00+07:00",
  "engine_mode": "PURE_QUANT",
  "market_regime": "BULL_TREND",
  "verdict": "BUY",
  "scores": {
    "final": 78,
    "trend": 85,
    "momentum": 74,
    "volume_flow": 72,
    "fundamental": 82,
    "risk_reward": 75
  },
  "trade_plan": {
    "entry_zone": ["9850", "9950"],
    "stop_loss": "9500",
    "tp1": "10650",
    "tp2": "11200",
    "rr_ratio": "2.14",
    "suggested_lots": 2,
    "estimated_cost_idr": "1982970",
    "risk_pct_of_equity": "0.95"
  },
  "key_reasons": [
    "Harga berada di atas EMA20 dan EMA50 dengan struktur Higher Low utuh",
    "Volume akumulasi 1.4x rata-rata 20 hari terakhir",
    "ROE 21.4% dengan valuasi mendekati rata-rata historis 5 tahun"
  ],
  "devils_advocate": [
    "Resistance kuat terdekat berada di area psikologis 10200",
    "Eksposur sektor perbankan di portofolio aktif akan naik menjadi 38% (mendekati batas 40%)"
  ],
  "emotional_firewall": {
    "status": "CLEAR",
    "warnings": []
  }
}
```

---

## 10. Pengalaman Pengguna (UX/UI) & Alur Kerja Utama

### 10.1 Prinsip Desain Antarmuka
- **Ringan & Responsif:** Tanpa bundle JavaScript raksasa; halaman utama terbuka instan bahkan melalui koneksi seluler atau browser HP.
- **Dark Mode Default + Light Mode Toggle:** Nyaman dipantau malam hari untuk persiapan rencana trading esok hari.
- **Zero Clutter:** Menghindari 20 indikator tumpang tindih di layar. Semua indikator disintesis ke dalam **3-Second Decision Card**, dengan tombol *"Lihat Detail Perhitungan"* bagi pengguna yang ingin mengaudit angka mentahnya.

### 10.2 Halaman Utama Aplikasi
1. **Command Dashboard:** Menampilkan Status Market Regime hari ini, Portfolio Heat Meter, Top 5 Sinyal Siap Eksekusi, dan Peringatan Posisi Aktif (mendekati SL/TP).
2. **Decision Card & Analyzer:** Kolom pencarian ticker cepat, tombol sakelar **`AI: OFF (Pure Math) / ADVISORY / HYBRID`**, kartu rencana trading lengkap (Entry, SL, TP, Lot), panel **Devil's Advocate**, dan tombol **Simulasikan Dampak ke Portofolio**.
3. **Portfolio & Emotional Firewall:** Daftar posisi aktif, trailing stop tracker, indikator konsentrasi sektor, dan panel status psikologi/disiplin.
4. **Decision Journal & Postmortem:** Riwayat transaksi beserta skor disiplin dan grafik perbandingan kinerja (Ikut Sistem vs. Melanggar Sistem).
5. **Backtest & Strategy Lab:** Slider interaktif untuk mengubah bobot 5 pilar, melihat hasil backtest dalam hitungan milidetik, dan menyimpan profil strategi.
6. **Agent & API Settings:** Manajemen API Key, log aktivitas agent, konfigurasi AI provider (Ollama/OpenRouter/API Key), dan pengaturan Webhook Telegram/Discord.

---

## 11. Kebutuhan Non-Fungsional (NFR) & Keamanan

| Aspek | Target Spesifikasi |
| :--- | :--- |
| **Konsumsi Memori (RAM)** | $< 60\text{ MB}$ saat idle; $< 180\text{ MB}$ saat screening paralel 500+ saham. |
| **Latensi Evaluasi** | $< 10\text{ ms}$ per saham pada Mode Pure Quant; $< 500\text{ ms}$ untuk screening 200 saham secara paralel (multi-core). |
| **Ukuran Binary** | $< 25\text{ MB}$ (*release build* dengan LTO & strip) sudah termasuk *embedded* Web UI. |
| **Keandalan & Offline Resilience** | Mode Pure Quant tetap berfungsi 100% menggunakan data cache SQLite meski koneksi internet atau server LLM sedang mati. |
| **Backup & Portabilitas** | Backup otomatis file SQLite harian via perintah `VACUUM INTO` agar aman dari korupsi data saat aplikasi tetap berjalan. |
| **Keamanan Data** | Bind default ke `127.0.0.1` (localhost) kecuali dikonfigurasi untuk reverse proxy HTTPS; seluruh API Key ter-hash; kredensial pihak ketiga terenkripsi *at-rest*. |
| **Kepatuhan & Disclaimer** | Aplikasi berfungsi sebagai sistem pendukung keputusan (*Decision Support System*) dan edukasi analisis kuantitatif, bukan penasihat investasi berlisensi. Eksekusi order nyata ke sekuritas tetap berada di kendali pengguna (*Human-in-the-Loop*). |

---

## 12. Blueprint Struktur Proyek Rust (*Cargo Workspace*)

Struktur workspace modular ini disiapkan agar kode tetap bersih, mudah dikembangkan bertahap, dan ramah untuk kolaborasi dengan *coding agent*:

```text
acen-stock/
├── Cargo.toml                  # Workspace definition
├── config/
│   └── default.toml            # Default strategy weights, IDX/US rules, server config
├── migrations/                 # SQLx SQLite migration files (001_init.sql, dst.)
├── web-ui/                     # Frontend ringan (HTML/CSS/JS/HTMX) yang di-embed ke binary
└── crates/
    ├── acen-core/              # Domain models, Decimal types, Market Rules (IDX/US), Error types
    ├── acen-quant/             # Pure-Rust indicators, 5-pillar scoring, Market Regime, Devil's Advocate quant rules
    ├── acen-risk/              # Position sizing, ATR SL/TP, Portfolio Heat, What-If Stress Simulator, Emotional Firewall
    ├── acen-backtest/          # Fast historical replay engine & performance metrics
    ├── acen-data/              # Market data provider traits & adapters (Yahoo/IDX/CSV) + sync scheduler
    ├── acen-ai/                # Optional AI Advisor trait, Ollama/OpenRouter adapters, JSON guardrail validator
    ├── acen-storage/           # SQLx SQLite repository, migrations, backup utility, secret encryption
    ├── acen-api/               # Axum REST API, Scoped API Key auth, Rate Limiter, OpenAPI, MCP server, Webhooks
    └── acen-bin/               # Main entry point (CLI via clap + HTTP server launcher)
```

---

## 13. Roadmap Pengembangan & Kriteria Keberhasilan

### Fase 1: MVP — Pure Quant Core & CLI/API (Minggu 1 – 3)
- **Deliverables:** Setup Cargo workspace, skema SQLite + migrasi, adapter data harian IDX & US, engine indikator teknikal + 5 pilar (Pure Math), kalkulator Risk & Lot IDX (100 lembar + fraksi harga + fee), perintah CLI (`acen eval`), dan REST API dasar + Scoped API Key.
- **Target Validasi:** Akurasi perhitungan 100% cocok dengan pengujian manual di spreadsheet; evaluasi 1 saham selesai di bawah $10\text{ ms}$.

### Fase 2: Super App Core — Risk Simulator, Firewall & Embedded Web UI (Minggu 4 – 6)
- **Deliverables:** Web UI ringan ter-embed dalam binary (Decision Card, Watchlist, Portfolio Tracker), What-If Portfolio Stress Simulator, Emotional Firewall (Overextended & Loss Streak guard), Devil's Advocate deterministik, serta Decision DNA Journal.
- **Target Validasi:** Pengguna dapat menentukan rencana beli/jual lengkap (Entry/SL/TP/Lot + Pro/Kontra) dalam waktu kurang dari 3 detik di UI.

### Fase 3: Optional AI Layer & Agent-First Ecosystem (Minggu 7 – 9)
- **Deliverables:** Modul `acen-ai` (*switchable* `OFF` / `ADVISORY` / `HYBRID`) dengan dukungan Ollama lokal & OpenRouter, validasi guardrail ketat, endpoint `/api/v1/agent/briefing/{ticker}`, MCP Server, Audit Log API Key, dan Webhook alert ke Discord/Telegram.
- **Target Validasi:** AI Agent pribadi dapat terhubung via API Key *read-only/briefing*, meminta analisis saham, dan menerima respons JSON valid dengan *fallback* mulus saat LLM mati.

### Fase 4: Fast Backtest Lab & Auto-Postmortem Intelligence (Minggu 10 – 12)
- **Deliverables:** Engine backtest paralel (`rayon`), Strategy Lab UI (perbandingan A/B bobot indikator), Auto-Postmortem bulanan otomatis, dan packaging release lintas platform (Linux binary + Dockerfile super ringan).
- **Target Validasi:** Backtest 5 tahun data harian untuk 50 saham selesai dalam hitungan detik dengan laporan Drawdown, Win Rate, dan Expectancy lengkap.

---

## 14. Risiko Teknis & Strategi Mitigasi

1. **Ketidakstabilan Sumber Data Gratis (Rate Limit / Perubahan Format)**
   - *Mitigasi:* Gunakan abstraksi trait `MarketDataProvider` dengan dukungan *multi-provider fallback*, caching agresif di SQLite, serta fitur import CSV/JSON lokal agar aplikasi tidak pernah lumpuh hanya karena satu penyedia data bermasalah.
2. **Halusinasi atau Latensi Tinggi dari AI**
   - *Mitigasi:* Terapkan arsitektur *"Quant First, AI Second"*. AI hanya menerima angka terverifikasi, memiliki timeout ketat (misalnya 12 detik), validasi skema JSON wajib, dan *fallback* otomatis ke Mode Pure Quant jika gagal.
3. **Overfitting Strategi saat Backtest**
   - *Mitigasi:* Sertakan biaya transaksi (fee + pajak + *slippage* realistis) pada setiap simulasi serta dukung pemisahan data *In-Sample* dan *Out-of-Sample* di Strategy Lab.
4. **Penyalahgunaan atau Kebocoran API Key oleh Agent**
   - *Mitigasi:* Prinsip *least privilege* (default API Key hanya *read-only*), *rate limiting* ketat, audit log per panggilan, dan tombol *kill-switch* instan di dashboard.