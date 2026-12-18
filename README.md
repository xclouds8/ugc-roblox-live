# Pantauan UGC Roblox

Web publik untuk memantau stok UGC limited gratis Roblox secara live.

- Gambar item terpanggang di `data.json` (gambar katalog terkompresi WebP tertanam untuk semua 321 item) — tampil seketika saat halaman dibuka, tanpa menunggu fetch thumbnail async.
- Katalog & info misi diperbarui live dari https://nannxyz.pages.dev/ di latar; item live dicocokkan ke peta gambar terpanggang (assetId/nama) supaya gambar tidak hilang.
- Stok live: API ekonomi Roblox lewat cermin `economy.roproxy.com`, refresh otomatis tiap 5 menit + tombol Refresh.
- Fitur: pencarian, filter Tersedia/Hari ini/Habis, stok minimum, urutan, badge TERSEDIA/MENIPIS/HABIS, bar stok, tombol Main, detail misi klaim, seksi Paling Laris, Semua Game, Panduan Cara Klaim, tanda Sudah Claim tersimpan di browser pengunjung.

Situs statis (`index.html` + `data.json`), hosting gratis GitHub Pages. Tidak berafiliasi dengan Roblox Corporation.
