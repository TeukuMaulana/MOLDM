Pengelola unduhan ringan untuk Windows: unduhan bersegmen dengan banyak koneksi, jeda dan lanjut, dan penangkapan unduhan dari Chrome/Edge.

### Unduh

- **MOLDM-Setup-x64.exe** — installer untuk Windows 10/11 64-bit (±3 MB).
- **moldm-extension-0.2.2.zip** — ekstensi Chrome/Edge untuk pemasangan manual. Folder ekstensi juga sudah ada di folder instalasi MOLDM (Pengaturan → Ekstensi browser → Buka folder ekstensi).

### Isi versi ini

- Unduhan bersegmen sampai 16 koneksi per file, sampai 10 unduhan bersamaan, batas kecepatan total.
- Jeda, lanjut, coba lagi dari posisi terakhir; daftar unduhan bertahan setelah MOLDM ditutup.
- Toolbar, sidebar status dan jenis file, pilih banyak baris, pintasan keyboard.
- Peta potongan file dan grafik kecepatan langsung.
- Ekstensi Chrome/Edge: unduhan di browser langsung dibuka di MOLDM, lengkap dengan cookie agar file yang butuh login tetap bisa diunduh. Bila MOLDM tidak berjalan, browser mengunduh seperti biasa.
- Tema terang/gelap mengikuti Windows; berjalan di tray saat jendela ditutup.

### Saat memasang

Installer belum ditandatangani (code signing), jadi Windows SmartScreen bisa menampilkan "Windows protected your PC". Klik **More info → Run anyway** bila Anda mengunduhnya dari halaman rilis ini. Bandingkan sidik jari berkas dengan `SHA256SUMS.txt`:

```powershell
Get-FileHash .\MOLDM-Setup-x64.exe -Algorithm SHA256
```

### Lisensi pihak ketiga

MOLDM menyertakan aria2 1.37.0 (GPL-2.0, tidak diubah) sebagai engine unduh. Kode sumbernya: **aria2-1.37.0.tar.xz** di rilis ini. Teks lisensi lengkap ada di folder `licenses\` di folder instalasi MOLDM.

Dev by Maulana
