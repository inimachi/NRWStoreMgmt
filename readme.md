# Sistem Pengurusan Store NRW SP — PBAPP

Portal web statik (GitHub Pages) yang disambungkan terus ke **Google Sheets (Apps Script API)** untuk semakan stok masa nyata, kunci giliran permohonan secara **FIFO**, dan pengurusan katalog barang Store NRW Seberang Perai.

*A static web portal (GitHub Pages) connected directly to **Google Sheets (Apps Script API)** for live stock checks, **FIFO** request queuing, and NRW Seberang Perai store catalog management.*

---

## Pautan Akses / Access Links

Gantikan `<username>` dan `<repo-name>` dengan nama GitHub & repositori anda:

* **Portal Staf & Daerah (Public):**  
  `https://<username>.github.io/<repo-name>/` *(fail: `index.html`)*
* **Panel Kawalan Admin (Restricted):**  
  `https://<username>.github.io/<repo-name>/admin.html` *(fail: `admin.html` — perlukan PIN keselamatan)*

> **Tip:** Simpan pautan `admin.html` dalam bookmark pelayar atau kumpulan admin sahaja. Jangan pautkan secara terbuka pada paparan public.

---

## Ringkasan Fail / File Overview

| Fail | Kegunaan / Purpose |
| :--- | :--- |
| `index.html` | **Portal Public:** Semak baki stok, hantar permohonan barang (kunci giliran FIFO), lihat papan giliran langsung, dan jana laporan PDF. |
| `admin.html` | **Panel Admin:** Log masuk stok baharu (PBA), daftar/padam item katalog, luluskan pelepasan barang (*Release* mengikut FIFO), dan cetak laporan pengeluaran / baki stok. |
| `README.md` | Dokumentasi ringkas dan panduan rujukan repositori. |

---

## Cara Kemas Kini / How to Update

1. Buka fail (`index.html` atau `admin.html`) di GitHub dan klik ikon **Edit (pensel)**, atau *push* perubahan dari komputer anda.
2. Klik **Commit changes**.
3. Tunggu sekitar **1–2 minit** untuk GitHub Pages siap membina semula laman (*Settings → Pages* atau semak tab *Actions*).
4. Jika paparan pada telefon/komputer staf masih menunjukkan versi lama, lakukan **Hard Refresh** (`Ctrl + Shift + R` / `Cmd + Shift + R`) atau kosongkan *cache* pelayar.

---

## Nota Keselamatan / Security Note

* PIN keselamatan pada `admin.html` berfungsi sebagai kawalan antara muka (*client-side UI gate*) untuk kegunaan dalaman pasukan.
* Kawalan akses sebenar terhadap pangkalan data hendaklah diuruskan melalui tetapan **Google Sheets** dan **Apps Script Web App**.
