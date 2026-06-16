# ⚡ QUICK REFERENCE - COMMON CUSTOMIZATIONS

> **Print this or bookmark it!** Quick answers untuk yang paling sering dicari.

---

## 🎨 COLORS

### Mengubah Warna Utama

```css
:root {
  --yellow: #FFE34D;   /* ← Ganti ini */
  --pink: #FF6B9D;     /* ← Atau ini */
  --purple: #9B5DE5;   /* ← Atau ini */
  --blue: #48CAE4;
  --green: #57CC99;
  --orange: #FF9F1C;
}
```

### Mengubah Warna Background

```css
:root {
  --bg: #FFFBF2;  /* Light mode background */
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0F0F1A;  /* Dark mode background */
  }
}
```

### Mengubah Warna Text

```css
:root {
  --dark: #181827;      /* Heading/primary text */
  --mid: #4B4A63;       /* Secondary text */
  --muted: #A29BB9;     /* Tertiary text */
}
```

---

## 🔤 TYPOGRAPHY

### Mengubah Ukuran Hero Title

```css
.hero-title {
  font-size: clamp(42px, 10vw, 78px);
  /* Change min: 42px, max: 78px */
  /* Lebih besar: clamp(50px, 10vw, 100px) */
  /* Lebih kecil: clamp(36px, 8vw, 60px) */
}
```

### Mengubah Font Family

Buka `<head>` → cari `<link href="fonts.googleapis.com"`

```html
<!-- Ganti URL dengan font pilihan Anda -->
<link href="https://fonts.googleapis.com/css2?family=NAMA-FONT:wght@400;700&display=swap" rel="stylesheet">
```

Kemudian update CSS:
```css
body {
  font-family: 'NAMA-FONT', sans-serif;
}
```

Cari font gratis di: https://fonts.google.com

### Mengubah Ukuran Text

```css
.hero-sub { font-size: 18px; }    /* Main subtitle */
.card-title { font-size: 20px; }  /* Card titles */
.card-desc { font-size: 13.5px; } /* Card description */
.fun-tag { font-size: 12.5px; }   /* Tags */
.footer-text { font-size: 12px; } /* Footer */
```

---

## 🎬 ANIMATIONS

### Mempercepat Animasi

```css
:root {
  --duration-base: 220ms;  /* Default */
  
  /* Ganti dengan: */
  --duration-base: 100ms;  /* Lebih cepat */
  --duration-base: 400ms;  /* Lebih lambat */
}
```

### Menonaktifkan Animasi Tertentu

```css
/* Nonaktifkan blob float */
.blob {
  animation: none !important;
  opacity: 0.18;
}

/* Nonaktifkan semua transisi */
* {
  transition: none !important;
}

/* Nonaktifkan wiggle pada tags */
.fun-tag.wiggle {
  animation: none !important;
}
```

### Mengubah Easing (Timing Function)

```css
:root {
  /* Linear (flat acceleration) */
  --timing-smooth: linear;
  
  /* Bounce (lebih fun) */
  --timing-bouncy: cubic-bezier(0.68, -0.55, 0.265, 1.55);
  
  /* Ease-in-out (smooth) */
  --timing-smooth: ease-in-out;
}
```

---

## 📐 SPACING

### Mengubah Jarak Antar Elemen

```css
.badge { margin-bottom: 32px; }    /* Jarak dari badge ke title */
.hero-sub { margin-bottom: 48px; } /* Jarak dari subtitle ke cards */
.cards-grid { margin-bottom: 44px; } /* Jarak dari cards ke divider */
.divider { margin-bottom: 36px; }  /* Jarak dari divider ke tags */
.fun-facts { margin-bottom: 44px; } /* Jarak dari tags ke button */
```

### Mengubah Padding di Card

```css
.card {
  padding: 28px 24px 24px;
  /* Format: top right bottom left */
  
  /* Lebih besar: */
  padding: 32px 28px 28px;
  
  /* Lebih kecil: */
  padding: 20px 16px 16px;
}
```

### Mengubah Gap di Grid

```css
.cards-grid {
  gap: 18px;  /* Jarak antar cards */
  
  /* Lebih besar: gap: 24px; */
  /* Lebih kecil: gap: 12px; */
}
```

---

## 🎯 BUTTONS & TAGS

### Mengubah Warna Button

```css
.fun-tag {
  border-color: #E7DFF5;           /* Border */
  background: rgba(255, 255, 255, 0.6); /* Background */
  color: #4B4A63;                  /* Text color */
}

.fun-tag:hover {
  border-color: #D7C6FF;
  background: rgba(255, 255, 255, 0.85);
  color: #181827;
}
```

### Mengubah Ukuran Button

```css
.fun-tag {
  padding: 9px 16px;   /* Lebih besar: 12px 20px */
  font-size: 12.5px;   /* Lebih besar: 14px */
  border-radius: 999px; /* Pill shape */
}
```

### Mengubah Efek Hover

```css
.fun-tag:hover {
  transform: translateY(-3px);      /* Naik 3px saat hover */
  box-shadow: var(--shadow-md);
  
  /* Ubah efek: */
  transform: scale(1.05);           /* Membesar 5% */
  /* atau */
  transform: translateX(4px);       /* Geser ke kanan */
  /* atau */
  transform: none;                  /* Nonaktifkan efek */
}
```

---

## 🎵 AUDIO

### Mengubah URL Musik

```javascript
const CONFIG = {
  musicUrl: 'https://cdn.aceimg.com/PlKofZohP.mp3',
  /* Ganti dengan URL musik Anda */
  /* musicUrl: '', */ /* Kosongkan untuk nonaktifkan */
};
```

### Mengubah Volume Musik

```javascript
backgroundMusic.volume = 0.45;

/* Lebih keras: 0.8 (80%) */
/* Lebih lembut: 0.2 (20%) */
```

### Mengubah Nada Suara Klik

```javascript
const CONFIG = {
  sounds: {
    tap1: { freq: 540, duration: 0.045 }, /* Music button */
    tap2: { freq: 620, duration: 0.055 }, /* Card click */
    tap3: { freq: 440, duration: 0.04 },  /* Tag click */
  },
};

/* Nada yang lebih tinggi = freq lebih besar (700+) */
/* Nada yang lebih rendah = freq lebih kecil (300-) */
```

Catatan nada (Hz):
- C: 262
- D: 294
- E: 330
- F: 349
- G: 392
- A: 440 ← Standard
- B: 494

---

## 🎆 CONFETTI

### Mengubah Jumlah Confetti

```javascript
const CONFIG = {
  confetti: {
    count: 12,  /* Ganti ke nilai lain */
    /* count: 20, */ /* Lebih banyak */
    /* count: 6, */  /* Lebih sedikit */
  },
};
```

### Mengubah Jarak Confetti

```javascript
const CONFIG = {
  confetti: {
    distance: { min: 50, max: 100 },
    /* Lebih jauh: { min: 100, max: 200 } */
    /* Lebih dekat: { min: 30, max: 60 } */
  },
};
```

### Mengubah Durasi Confetti

```javascript
const CONFIG = {
  confetti: {
    duration: 900, /* ms */
    /* Lebih lama: 1500 */
    /* Lebih cepat: 600 */
  },
};
```

---

## 📱 RESPONSIVE

### Mengubah Mobile Breakpoint

```css
/* Default: 600px */
@media (max-width: 600px) {
  /* Mobile styles */
  
  /* Ubah ke: */
  @media (max-width: 768px) { /* Lebih lebar */
  @media (max-width: 480px) { /* Lebih sempit */
}
```

### Mengubah Grid di Mobile

```css
@media (max-width: 600px) {
  .cards-grid {
    grid-template-columns: 1fr;  /* 1 kolom di mobile */
    /* Ubah ke: */
    grid-template-columns: repeat(2, 1fr); /* 2 kolom tetap */
  }
}
```

### Mengubah Padding Mobile

```css
@media (max-width: 600px) {
  .container {
    padding: 40px 16px;  /* Top/bottom left/right */
    /* Ubah ke: */
    padding: 32px 12px;  /* Lebih sempit */
  }
}
```

---

## 🌙 DARK MODE

### Mengubah Warna Dark Mode

```css
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0F0F1A;        /* Background */
    --dark: #FFFBF2;      /* Text terang */
    --mid: #C4BDD6;
    --muted: #7A738A;
    --line: #2A2740;
  }
}
```

### Nonaktifkan Dark Mode

Hapus atau comment out:
```css
@media (prefers-color-scheme: dark) {
  /* Hapus seluruh block ini */
}
```

---

## ♿ ACCESSIBILITY

### Mengubah Focus Outline

```css
:focus-visible {
  outline: 2px solid var(--blue);  /* Warna & ukuran */
  outline-offset: 3px;
  
  /* Ubah: */
  outline: 3px solid red;    /* Lebih tebal & merah */
  outline: 2px dashed blue;  /* Putus-putus */
}
```

### Mengubah Touch Target Minimum

```css
/* WCAG AA = 44px minimum */
.fun-tag {
  padding: 9px 16px;  /* ~44px height */
  /* Ubah ke: */
  padding: 12px 20px; /* Lebih besar ~50px */
}
```

---

## 🔗 LINKS

### Mengubah URL Card

```html
<!-- Card 1 -->
<a class="card card-1" href="https://your-link.com">
  <!-- Ganti href -->
</a>

<!-- Card 2 -->
<a class="card card-2" href="https://another-link.com">
  <!-- Ganti href -->
</a>
```

### Menambah Card Baru

```html
<!-- Copy dan paste ini -->
<a class="card card-1" href="https://your-link.com" target="_blank" rel="noopener">
  <span class="card-stripe" aria-hidden="true"></span>
  <span class="card-icon" aria-hidden="true">🎉</span>
  <span class="card-label">
    <span class="card-label-dot" aria-hidden="true"></span>
    Episode 03
  </span>
  <span class="card-title">Judul Anda</span>
  <span class="card-desc">Deskripsi Anda</span>
  <span class="card-cta">
    Buka
    <span class="card-cta-arrow" aria-hidden="true">→</span>
  </span>
</a>
```

Ganti class `card-1` dengan `card-2` untuk warna berbeda.

---

## 📝 TEXT

### Mengubah Hero Title

```html
<h1 class="hero-title">
  <span class="line1">Baris 1 di sini</span>
  <span class="accent">Baris 2 (berwarni)</span>
</h1>
```

### Mengubah Hero Subtitle

```html
<p class="hero-sub">
  Teks Anda di sini
</p>
```

### Mengubah Footer

```html
<footer class="footer-text">
  <p>© 2026 Your Name. All Rights Reserved. | Contact</p>
</footer>
```

### Mengubah Divider Text

```html
<div class="divider">Teks divider Anda di sini</div>
```

---

## 🖼️ BADGES & ICONS

### Mengubah Badge Status

```html
<div class="badge">
  <span class="badge-dot" aria-hidden="true"></span>
  <span>online</span>  <!-- Ubah teks -->
</div>
```

### Mengubah Emoji Icon

```html
<span class="card-icon" aria-hidden="true">😂</span>
<!-- Ganti 😂 dengan emoji pilihan Anda -->

<!-- Emoji populer untuk tags -->
🥰 🤗 😱 🥹 🤭 🫣 🎉 🎊 ⭐ 💫 🔥
```

### Mengubah Fun Tags

```html
<button class="fun-tag" type="button">
  <span aria-hidden="true">🥰</span>
  <span>Teks tag</span>
</button>
```

---

## 💾 SAVE & BACKUP

### Cara Backup

1. Copy seluruh isi `index.html`
2. Paste ke text editor
3. Save dengan nama: `index_backup.html`
4. Simpan di tempat aman

### Cara Undo Perubahan

1. Buka versi original
2. Copy kembali ke file Anda
3. Refresh browser (Ctrl+Shift+R)

---

## 🆘 TROUBLESHOOTING QUICK FIX

| Masalah | Solusi |
|---------|--------|
| Musik tidak main | Cek URL di `CONFIG.musicUrl` |
| Animasi patah-patah | Kurangi `CONFIG.confetti.count` |
| Tombol terlalu kecil | Tambah padding: `padding: 12px 20px` |
| Text terlalu kecil | Ubah `font-size` lebih besar |
| Warna jelek | Ganti di `:root` CSS variables |
| Mobile jelek | Cek media query di `@media (max-width: 600px)` |
| Gelap banget | Cek dark mode CSS di `@media (prefers-color-scheme: dark)` |

---

## 🎯 NEXT STEPS

1. **Buat Backup** - Copy file original
2. **Kustomisasi** - Gunakan cheat sheet ini
3. **Test** - Buka di browser, check mobile
4. **Deploy** - Upload ke hosting
5. **Share** - Kirim link ke teman!

---

## 📞 NEED HELP?

- Check **DEVELOPER_GUIDE.md** untuk detail lengkap
- Check **ANALYSIS_AND_IMPROVEMENTS.md** untuk penjelasan design
- Check browser DevTools (F12) untuk debug
- Test di berbagai device & browser

---

**Print ini! 🖨️**

Simpan sebagai bookmark atau screenshot untuk akses cepat.

---

**Last Updated:** 2026-06-17  
**Version:** 2.0 Quick Reference
