<p align="center">
  <img src="https://img.shields.io/badge/MetaTrader%205-Indicator-blue?style=for-the-badge&logo=meta&logoColor=white" alt="MT5">
  <img src="https://img.shields.io/badge/Version-3.00-success?style=for-the-badge" alt="Version 3.00">
  <img src="https://img.shields.io/badge/SMC-Smart%20Money%20Concepts-orange?style=for-the-badge" alt="SMC">
</p>

<h1 align="center">M4DI~UciH4 SMC Scalper v3.0</h1>

<p align="center">
  <strong>Smart Money Concepts Scalper with Dynamic Zone Engine</strong><br>
  Order Blocks • Fair Value Gaps • Liquidity Sweeps • BOS/CHoCH • Smart Entry Logic
</p>

<p align="center">
  <a href="https://github.com/RizkyEvory">🌐 Repository</a> •
  <a href="#features">✨ Features</a> •
  <a href="#installation">📥 Installation</a> •
  <a href="#settings">⚙️ Settings</a> •
  <a href="#how-to-use">🎯 Cara Pakai</a>
</p>

<hr>

## ✨ Fitur Utama

- Deteksi **Order Block** (Bullish & Bearish) dengan body ratio filter
- **Fair Value Gap** (FVG) otomatis dengan strength scoring
- **Liquidity Zones** di swing high/low + sweep detection
- **Market Structure** real-time (BOS, CHoCH, trend direction)
- **Dynamic Zone Management**:
  - Expiry otomatis
  - Auto-delete invalid/touched/expired zones
  - Extend zones ke kanan (opsional)
  - Max active zones limit
- **Smart Entry Logic** dengan konfirmasi:
  - BOS required (opsional)
  - Liquidity sweep required (opsional)
  - Price in zone (MIT)
  - Candle rejection confirmation
  - Min zone strength filter
- Arrow signal + garis BOS/CHoCH + zona rectangle semi-transparan
- Dashboard informatif:
  - Active zones list + status (warning/expiring)
  - Market structure (trend + BOS/CHoCH)
  - Current signal + zone info
  - Zone statistics (created/expired/invalidated)
- Alert saat zona baru terdeteksi & sinyal entry valid

## 📸 Preview (sangat direkomendasikan ditambahkan)

- Dashboard saat ada BUY signal di Bullish OB + BOS confirmed
- Multiple FVG + Liquidity zones aktif dengan expiry countdown
- CHoCH terdeteksi + zona invalidasi otomatis
- Liquidity sweep di swing high → zona LIQ_HIGH muncul
- Candle rejection bullish di zona OB → arrow BUY + alert

## 📥 Instalasi

1. Download → `M4DI_UciH4_SMC_Scalper_v3.mq5`
2. Buka MT5 → **File → Open Data Folder**
3. Masuk folder → `MQL5/Indicators`
4. Paste file `.mq5`
5. Restart MT5 atau refresh Navigator (klik kanan → Refresh)
6. Drag ke chart **M5 – M15** (M5 paling responsif)

## ⚙️ Pengaturan Rekomendasi (SMC Scalping)

| Kelompok                  | Parameter                     | Nilai Umum          | Keterangan                                      |
|---------------------------|-------------------------------|----------------------|--------------------------------------------------|
| Zone Detection            | Order Block Lookback          | 15–30               | Lebih besar = lebih banyak OB historis           |
|                           | OB Min Body Ratio             | 0.55–0.70           | Filter candle body kuat                          |
|                           | FVG Lookback                  | 40–70               | Jumlah candle yang dicek untuk gap               |
|                           | Sweep Distance                | 8–15 points         | Jarak sweep liquidity yang dianggap valid        |
| Zone Management           | Zone Expiry Bars              | 20–50               | Berapa bar zona tetap aktif                      |
|                           | Auto Delete Invalid Zones     | true                | Membersihkan chart otomatis                      |
|                           | Max Active Zones              | 15–25               | Hindari chart terlalu penuh                      |
| Entry Confirmation        | Require BOS                   | true                | Filter entry tanpa break of structure            |
|                           | Require Liquidity Sweep       | false / true        | Opsional – lebih agresif jika true               |
|                           | Require MIT (Price in Zone)   | true                | Entry hanya saat harga masuk zona                |
|                           | Min Zone Strength             | 65–80%              | Filter zona lemah                                |
|                           | Require Candle Confirmation   | true                | Pinbar / rejection candle                        |
| Visual                    | Show Dashboard                | true                | Sangat membantu                                  |
|                           | Show Zone Labels + Countdown  | true                | Lihat expiry zona langsung di chart              |
| Alerts                    | Enable Alerts + OnSignal      | true                | Penting untuk tidak ketinggalan sinyal           |

## 🎯 Cara Membaca & Trading

### 1. Aturan Utama SMC Scalper

- **Hanya entry searah struktur pasar** (Bullish → BUY di zona bullish, Bearish → SELL di zona bearish)
- **Minimal 2 konfirmasi kuat**:
  - BOS terkonfirmasi (atau CHoCH baru)
  - Harga masuk zona (MIT)
  - Rejection candle (pinbar/engulfing)
  - Zona strength ≥ 70–75%
- **Hindari entry jika**:
  - Zona sudah di-sweep / invalidated
  - Zona hampir expired (warning ⚠️)
  - Tidak ada BOS / struktur ranging
  - Candle tidak konfirmasi (doji / small body)

### 2. Sinyal Ideal

| Arah | Zona Utama                  | Konfirmasi Tambahan               | Strength | Keterangan                              |
|------|-----------------------------|------------------------------------|----------|------------------------------------------|
| BUY  | Bullish OB + FVG            | BOS bullish + rejection candle     | 80–95%   | Entry paling aman                        |
| SELL | Bearish OB + Liquidity High | CHoCH bearish + sweep BSL          | 78–92%   | Tunggu candle close di bawah zona        |

### 3. Dashboard – Apa yang Harus Diperhatikan

- **ACTIVE ZONES** → jumlah zona aktif + status (✓ aktif, ⚠️ expiring soon)
- **MARKET STRUCTURE** → BULLISH / BEARISH + BOS/CHoCH status
- **ENTRY SIGNALS** → muncul hanya saat sinyal valid + zona terkait
- **STATISTICS** → total zona dibuat + expired/invalidated (pantau performa)

### 4. Tips SMC Scalping

- Timeframe terbaik: **M5** (agresif) atau **M15** (lebih stabil)
- Pair ideal: **XAUUSD, EURUSD, GBPUSD, NAS100** (likuid & struktur jelas)
- Jam terbaik WIB: **14:00–20:00** (sesi London–New York)
- Gunakan **H1/H4** hanya untuk bias besar (jangan entry berlawanan H4)
- Jangan force entry jika **zona strength < 70%** atau **tidak ada BOS**

## ⚠️ Peringatan

- Indikator ini mengikuti konsep **SMC umum** (Smart Money Concepts) — bukan copy 1:1 dari mentor tertentu
- Scalping sangat bergantung pada eksekusi cepat & spread rendah
- Backtest minimal 6–12 bulan + forward test dulu
- Risiko per trade **maks 0.5–1%** (sangat disarankan)

## 📜 Lisensi

Distributed under **MIT License**  
Copyright © 2024 M4DI~UciH4 (RizkyEvory)

## 📬 Kontak & Dukungan

GitHub: https://github.com/RizkyEvory  
Buka **Issue** untuk bug, saran fitur, atau diskusi SMC.

---

⭐ Jika indikator ini membantu trading SMC Anda, jangan lupa **star** repository ini! ⭐

Semoga zona-zona Anda selalu akurat & profit konsisten!  
M4DI~UciH4 SMC Scalper Team
