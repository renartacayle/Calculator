# CalculatorPage — React Floating-Balls Calculator

Halaman kalkulator sederhana berbasis **React** dengan latar animasi bola (canvas). Mendukung operasi dasar, pangkat (`^`), dan akar kuadrat (`√`). Tampilan terpisah antara ekspresi dan hasil, serta tombol-tombol operator/digit.

---

## Fitur

* Animasi latar **canvas** dengan bola bergerak saling “pantul”.
* Ekspresi matematika diketik via tombol UI.
* Operator: `+  −  ×  ÷  ^  √  .`
* **Pangkat**: `^` diubah ke `**` (operator JavaScript).
* **Akar**: `√(x)` diubah ke `Math.sqrt(x)`.
* Tampilan **expression** dan **result** terpisah.
* Layout responsif; menangani perubahan ukuran jendela.

---

## Struktur Berkas

```
src/
  components/
    Navbar.jsx           # Wajib ada; diimpor oleh halaman
  pages/
    CalculatorPage.jsx   # Kode yang diberikan
  pages/
    CalculatorPage.css   # Gaya untuk kalkulator & canvas
```

> Pastikan komponen `Navbar` tersedia pada `../components/Navbar`.
> Gaya (class) yang digunakan: `.calculator`, `.display`, `.expression`, `.result`, `.buttons`, `.operator`, `.equals`, `.digit`, `.placeholder`. Sediakan di `CalculatorPage.css`.

---

## Prasyarat

* Node.js 18+ dan npm / pnpm / yarn
* Proyek React (Vite/CRA/Next.js—contoh di bawah memakai Vite)

---

## Cara Menjalankan (contoh dengan Vite)

```bash
# 1) Buat proyek (lewati jika sudah punya)
npm create vite@latest my-app -- --template react
cd my-app

# 2) Salin file:
# - simpan CalculatorPage.jsx ke src/pages/CalculatorPage.jsx
# - buat src/pages/CalculatorPage.css
# - sediakan src/components/Navbar.jsx

# 3) Install & jalan
npm install
npm run dev
```

Lalu routingkan halaman ini (mis. via React Router) atau impor langsung di `App.jsx`:

```jsx
import CalculatorPage from './pages/CalculatorPage';

function App() {
  return <CalculatorPage />;
}
export default App;
```

---

## Penggunaan

* Klik tombol untuk menyusun ekspresi.
* Tekan `=` untuk menghitung.
* Tekan `C` untuk mengosongkan ekspresi & hasil.

### Contoh Ekspresi

* `2^3` → hasil `8`
* `√(9)` → hasil `3`
* `5+3*2` → mengikuti **prioritas operator JavaScript** (perkalian lebih dulu) → `11`

> Akar tanpa kurung seperti `√9` tidak ditangani; gunakan `√(9)`.

---

## Cara Kerja (Singkat)

* **Canvas & Animasi**
  Pada `useEffect`, halaman membuat 30 bola acak (radius 30–70 px) lalu menganimasikannya:

  * Tabrakan antar-bola: membalik arah `dx/dy` sederhana (bukan fisika akurat).
  * Tabrakan ke tepi canvas: memantul dengan `dx`/`dy` dibalik.
  * Auto-`resize` saat jendela berubah ukuran.

* **Evaluasi Ekspresi**
  Saat `=`, string `expression` di-*preprocess*:

  * `^` → `**`
  * `√(x)` → `Math.sqrt(x)`
    Lalu dievaluasi dengan `eval`.

---

## Keamanan

Kode menggunakan `eval` untuk evaluasi ekspresi. **Jangan** menerima input bebas dari pengguna tak tepercaya (mis. publik internet) tanpa sandbox. Untuk aplikasi produksi, pertimbangkan **parser math** khusus seperti `mathjs` untuk menghindari eksekusi JavaScript arbitrer.

---

## Kustomisasi

* **Jumlah & ukuran bola**: ubah target `while (balls.length < 30)` dan `radius`.
* **Warna & glow bola**: edit `ctx.fillStyle = '#ad42f5'` dan `ctx.shadowBlur`.
* **Operator tambahan**: tambahkan tombol ke array `buttons` dan mapping regex sebelum `eval`.
* **Keyboard input**: saat ini **belum** diimplementasikan. Tambahkan listener `keydown` bila diperlukan.

---

## Known Limitations

* Penanganan akar hanya mendukung pola `√( ... )`.
* Tidak ada validasi ekspresi kompleks; kesalahan parsing akan memunculkan `Error`.
* Tabrakan bola bersifat heuristik (tidak konservasi momentum).

---

## Lisensi

Bebas digunakan dan dimodifikasi. Cantumkan atribusi jika diinginkan.
