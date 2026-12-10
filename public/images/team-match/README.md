# Foto Maskot Tim untuk Flyer Tim dalam Match

Folder ini digunakan untuk menyimpan foto/ilustrasi maskot yang dipilih secara khusus untuk setiap pertandingan. Satu tim boleh memiliki beberapa foto dan menggunakan foto yang berbeda pada pekan yang berbeda.

## Struktur folder

Buat satu subfolder untuk setiap tim menggunakan nama singkat/slug tim:

```text
public/images/team-match/
├── trivoli/
│   ├── maskot-01.webp
│   ├── maskot-02.webp
│   └── maskot-03.webp
└── noxious-team/
    ├── maskot-01.webp
    └── maskot-02.webp
```

## Aturan unggah

1. Unggah foto ke subfolder tim yang sesuai.
2. Gunakan nama file berurutan: `maskot-01`, `maskot-02`, dan seterusnya.
3. Format yang disarankan: WebP atau PNG; gunakan JPG jika memang diperlukan.
4. Usahakan subjek maskot terlihat jelas dan tidak terpotong.
5. Jangan menimpa foto lama jika foto tersebut masih mungkin dipakai pada flyer pertandingan sebelumnya.
6. Simpan perubahan pada branch `feature/flyer-jadwal-generator`.

## Catatan integrasi

Generator nantinya akan menampilkan galeri foto berdasarkan tim yang bertanding. Pilihan foto disimpan per pertandingan dan per tim, sehingga foto tim yang sama dapat berbeda pada pekan lain.

Untuk sementara, folder ini hanya menyiapkan lokasi penyimpanan. Pemilih galeri dan penyimpanan pilihan ke database akan dibuat pada tahap integrasi berikutnya.
