# Satsiberau Endpoint Security Audit Tool

<p align="center">
  <img src="https://i.ibb.co.com/p63pv7R7/LOGO-SATSIBERAU.png" width="150" alt="Logo Satsiberau">
</p>

<p align="center">
  <b>Satuan Siber TNI Angkatan Udara</b><br>
  <i>Vâyusenã Mâyãvarman</i>
</p>

---

## Deskripsi

**Satsiberau Endpoint Security Audit Tool** adalah tools keamanan siber berbasis Python yang dikembangkan untuk keperluan internal **Satuan Siber TNI Angkatan Udara (Satsiberau)**. Tools ini dirancang untuk melakukan pemeriksaan menyeluruh terhadap endpoint (PC/laptop) guna mendeteksi indikasi malware, compromise, dan ancaman siber lainnya secara lokal.

Tools ini berjalan langsung di sistem yang diperiksa tanpa memerlukan koneksi ke server eksternal, menghasilkan laporan audit dalam format HTML yang interaktif dan dapat disimpan sebagai dokumentasi.

---

## Fitur

- **12 Modul Pemeriksaan** mencakup seluruh aspek keamanan endpoint
- **Auto-install dependencies** — tidak perlu install manual
- **Report HTML interaktif** — filter, search, collapsible section, export PDF
- **ASCII Art Terminal UI** dengan efek Matrix rain setelah scan selesai
- **Watermark & credit** tertanam di setiap report yang dihasilkan
- **Dapat dikompilasi** menjadi `.exe` standalone tanpa Python

---

## Modul Pemeriksaan

| No | Modul | Keterangan |
|----|-------|------------|
| 1 | Process & Memory | Deteksi proses mencurigakan, path tidak wajar, ekstensi ganda |
| 2 | Network Connections | Koneksi aktif ke port/IP berbahaya, indikasi C2 |
| 3 | Persistence Mechanisms | Registry Run keys, Scheduled Tasks, Startup folder |
| 4 | Suspicious Files | Executable di temp dir, file menyamar dengan ekstensi ganda |
| 5 | Event Log Analysis | Login gagal, akun baru, service baru, log dihapus |
| 6 | User Accounts | Akun dengan privilege admin yang tidak seharusnya |
| 7 | DNS Cache | Typosquatting domain, manipulasi hosts file |
| 8 | DLL & Drivers | DLL dari path tidak wajar, driver mencurigakan |
| 9 | Browser Artifacts | Ekstensi mencurigakan, riwayat akses domain berbahaya |
| 10 | WMI Subscriptions | Persistence via WMI EventFilter/EventConsumer |
| 11 | Prefetch Artifacts | Binary berbahaya yang pernah dieksekusi |
| 12 | ARP Cache | Indikasi ARP spoofing |

---

## Persyaratan

- Windows 10 / 11
- Python 3.11+
- Dijalankan sebagai **Administrator**

---

## Cara Penggunaan

### Jalankan langsung (Python)

```cmd
python audit.py
```

Dependencies akan terinstall otomatis saat pertama kali dijalankan.

### Kompilasi ke .exe

```cmd
build.bat
```

Jalankan `build.bat` sebagai Administrator. File hasil kompilasi tersedia di `dist\SatsiberauAudit.exe`.

---

## Output

Setiap scan menghasilkan file `audit_NAMAPC.html` yang berisi:

- Ringkasan temuan per severity (Critical / High / Medium / Info)
- Detail lengkap tiap temuan beserta path, hash MD5, dan timestamp
- Filter interaktif berdasarkan severity
- Fitur pencarian keyword
- Export ke PDF via browser print

---

## Tingkat Severity

| Severity | Warna | Keterangan |
|----------|-------|------------|
| CRITICAL | Merah | Indikasi kompromi aktif, segera tindak lanjut |
| HIGH | Oranye | Temuan berisiko tinggi, perlu investigasi |
| MEDIUM | Kuning | Anomali yang perlu diperhatikan |
| INFO | Biru | Informasi untuk referensi |

---

## Lisensi & Hak Cipta

Dokumen dan laporan yang dihasilkan oleh tools ini bersifat **internal** dan dilarang didistribusikan tanpa izin.

---

<p align="center">
  Powered by <b>Satsiberau</b> &mdash; Letda Lek Diky Pribadi Santoso, S.Pd<br>
  Satuan Siber TNI Angkatan Udara
</p>
