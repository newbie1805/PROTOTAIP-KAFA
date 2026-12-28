# Pusat KAFA Seri Cahaya (prototaip)

Sistem contoh untuk tatapan umum. Semua nama dan rekod adalah rekaan.

## Pasang (sekali sahaja)

### A. Akaun Google baharu
1. Log masuk akaun Google baharu, buka https://sheets.new dan namakan Sheet itu `KAFA Demo`.
2. Menu **Extensions → Apps Script**.
3. Padam kod sedia ada, tampal keseluruhan `Code.gs`, kemudian Save.
4. Project Settings → Time zone: **(GMT+08:00) Kuala Lumpur**.
5. Di editor, pilih fungsi `setup` → **Run** → beri kebenaran (jika ada amaran "unverified": Advanced → Go to project).
6. **Deploy → New deployment → Web app**. Execute as: **Me**. Who has access: **Anyone**. Salin URL yang berakhir dengan `/exec`.

### B. GitHub Pages
1. Dalam `index.html`, cari `TAMPAL_URL_WEB_APP_DI_SINI` dan ganti dengan URL `/exec` tadi.
2. Cipta repositori **public** baharu di GitHub (contoh: `kafa-demo`).
3. **Add file → Upload files**: muat naik semua fail dalam folder ini.
4. **Settings → Pages → Deploy from a branch → main / (root) → Save**.
5. Tunggu 1–2 minit. URL: `https://NAMA-PENGGUNA.github.io/kafa-demo/`

## Akaun demo (kata laluan: Demo12345)
| ID | Peranan |
|---|---|
| admin | Pentadbir |
| guru | Guru (SPBT, Media) |
| guru2 | Guru Bendahari |
| ibubapa | Ibu Bapa |

## Perlindungan demo (`DEMO = true` dalam Code.gs)
- Tiada e-mel dihantar dan fail muat naik tidak disimpan.
- Pendaftaran, lupa kata laluan dan tukar kata laluan dimatikan; akaun demo tidak boleh diubah atau dipadam.
- Data ditetapkan semula setiap hari (sekitar 4 pagi). Untuk set semula segera, jalankan `resetDemo` dari editor.

Pelawat berkongsi data yang sama: apa yang ditaip seorang pelawat boleh dilihat pelawat lain sehingga data ditetapkan semula.

Jika `Code.gs` diubah kemudian: **Deploy → Manage deployments → Edit → New version**, supaya URL kekal sama.
