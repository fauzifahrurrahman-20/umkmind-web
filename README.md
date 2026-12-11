# UMKMind Web Frontend (Siap Deploy Gratis di Vercel / Netlify)

## Struktur Folder
```text
umkmind-web/
├── index.html                 # Aplikasi Web Portal Lengkap (Light Mode + CRUD + Plotly)
├── convert_excel_to_json.py   # Skrip konversi hasil_umkmmind.xlsx -> data/umkmind_data.json
├── vercel.json                # Konfigurasi routing statis Vercel
├── data/
│   └── umkmind_data.json      # Dihasilkan otomatis oleh convert_excel_to_json.py
└── assets/
    └── charts/                # 8 grafik PNG otomatis disalin oleh convert_excel_to_json.py
```

## Cara Menjalankan & Deploy ke Vercel / Netlify
1. Letakkan `convert_excel_to_json.py` di folder proyek yang sama dengan folder `output_umkmmind/`.
2. Jalankan perintah:
   ```bash
   python convert_excel_to_json.py
   ```
3. Upload seluruh folder (`index.html`, `vercel.json`, `data/`, dan `assets/`) ke repository GitHub baru atau drag-and-drop langsung ke **Netlify Drop** / **Vercel**.
