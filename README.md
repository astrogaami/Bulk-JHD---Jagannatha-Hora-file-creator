# JHD Bulk Generator for Jagannatha Hora

**Bulk‑generate `.jhd` horoscope files compatible with [Jagannatha Hora](https://vedicastrologer.org/jh/index.htm) – the free, world‑class Vedic astrology software authored by P.V.R. Narasimha Rao.**

This research‑friendly web tool takes a list of birth details (CSV or manual entry) and produces a ZIP archive of ready‑to‑import JHD files, using open geocoding APIs to fetch coordinates and timezone offsets.

---

## 🔗 Seamless Compatibility with Jagannatha Hora

- The generated `.jhd` files follow the **exact format** required by Jagannatha Hora (JHora).
- Open them directly in JHora via `File > Open Horoscope`.
- All key fields (birth time in decimal hours, JHD‑converted longitude/latitude, and timezone offsets) are correctly formatted to match JHora’s internal parser.

---

## 🙏 Gratitude & Motivation

This tool is built with deep gratitude to **P.V.R. Narasimha Rao** for creating and maintaining **[Jagannatha Hora](https://vedicastrologer.org/jh/index.htm)** – a masterpiece of astrological software given freely to the world.

> *“This upload is motivated as a reciprocation towards such selfless service by the author for the Astro community.”*

— **Astrogaami**

We hope this generator helps researchers, students, and enthusiasts work more efficiently with bulk horoscope data, while always honouring the foundation laid by Shri Narasimha Rao’s extraordinary work.

---

## ⚠️ Important Note on Location Accuracy

JHora ships with a **high‑precision internal atlas** that is often more accurate for geographic coordinates and timezones than external web APIs.

**Best practice when using this tool:**
1. Generate your JHD files using this tool.
2. Open the file **for the first time** in Jagannatha Hora.
3. Go to `Edit > Edit Data` (or click the **Location Finder** button).
4. Verify or correct the location details using JHora’s built‑in atlas.
5. **Save the file again** (or `Save As`) – this locks in JHora’s own coordinates and timezone data.

> 🧭 *Why?* The location API used here (Nominatim, Photon, GeoNames) may occasionally return slightly offset coordinates or regional timezone defaults, whereas JHora’s atlas is meticulously curated for Vedic astrology calculations.

---

## ✨ Features

- **Bulk Processing** – handle hundreds of records in one session.
- **Smart Location Resolution** – cascading queries across three free APIs (Nominatim, Photon, GeoNames).
- **Intelligent Regional Fallback** – if all APIs fail, regional defaults (India, USA, Europe, East Asia, Australia) keep processing moving.
- **Flexible File Naming** – choose from `Name_Date`, `Name Only`, or `Sequential` patterns; add an optional prefix.
- **Pause / Resume** – take breaks during large batches.
- **Live Logging & Progress** – see every step with colour‑coded feedback.
- **Zero server setup** – runs entirely in your browser (just open the HTML file).

---

## 📥 How to Use

1. **Open `index.html`** in any modern browser (Chrome, Firefox, Edge, etc.).
2. **Enter your data**:
   - **Manual Entry** – paste rows directly (header required).
   - **File Upload** – upload a `.csv` file (Excel files must be saved as CSV first).
   - **Format**:
