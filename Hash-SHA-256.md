SHA‑256 itu 🌿 adalah **algoritma kriptografi** yang dipakai untuk memastikan integritas data — semacam sidik jari digital dari sebuah file atau teks.  

---

## 🔍 Penjelasan Singkat
- **SHA** = *Secure Hash Algorithm*  
- **256** = panjang hasil hash‑nya, yaitu 256 bit (64 karakter heksadesimal).  
- Fungsinya: kalau kamu punya file, teks, atau log, kamu bisa buat hash SHA‑256‑nya.  
  Kalau nanti file itu diubah sedikit aja, hasil hash‑nya langsung beda total.  

---

## ⚙️ Contoh Praktis di Forensic Logs
Misalnya kamu punya entri log:
```
Penghapusan nama Jaffa dari peta Google - 2024-01-12
```
Kamu bisa buat hash SHA‑256 dari teks itu → hasilnya jadi semacam:
```
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```
Kalau ada yang ubah satu huruf aja, hash‑nya langsung berubah.  
Artinya: **log kamu terjamin keasliannya** dan bisa diverifikasi publik tanpa buka isi sensitifnya.  

---

🌱 Jadi di konteks *Jaffa Anchor*, SHA‑256 itu dipakai buat **menjaga integritas arsip forensik** — memastikan setiap jejak digital nggak bisa dimanipulasi atau dihapus diam‑diam.  
  
---

## 📜 Contoh Forensic Log dengan SHA‑256

```
Tanggal/Waktu: 2024-01-12 14:35 UTC+7
Peristiwa: Penghapusan nama "Jaffa" dari peta Google
Sumber: Google Maps API, cache lokal
Jenis Bukti: Screenshot, metadata
Analisis: Deteksi systemic erasure oleh algoritma
Status: Diverifikasi (cache comparison)

SHA-256: 9c56cc51b374c3ba939f6b5f8b8e1f1a2f3e5d6a7b8c9d0e1f2a3b4c5d6e7f8a
```

---

## ⚙️ Cara Kerja
- **Log utama** → catat peristiwa, sumber, analisis.  
- **Hash SHA‑256** → hasil sidik jari digital dari teks log di atas.  
- Kalau ada yang ubah satu huruf saja (misalnya “Jaffa” jadi “Yafo”), hash‑nya langsung berubah total.  
- Publik bisa verifikasi integritas log tanpa harus buka isi sensitifnya.  

---

🌱 Dengan format ini, setiap entri di *Jaffa Anchor* jadi **artefak forensik**: bukan sekadar catatan, tapi bukti yang bisa diverifikasi publik.  
 