# Pokjawas Jember — Portal Utama

Portal resmi Kelompok Kerja Pengawas Madrasah Kabupaten Jember.

## Struktur Domain

| Domain | Aplikasi | Repo GitHub |
|--------|----------|-------------|
| `pokjawasjember.com` | Portal Utama | repo ini |
| `kbc.pokjawasjember.com` | Pendampingan KBC | `Subariyanto/kbc-pendampingan-piloting2` |
| `sipanduzi.pokjawasjember.com` | SiPANDU ZI | `Subariyanto/si-pandu-zi-madrasah` |
| `presensi.pokjawasjember.com` | Presensi QR | `Subariyanto/madrasah-hadir-digital` |
| `erhk.pokjawasjember.com` | e-RHK Pengawas | `Subariyanto/e-rhk-pengawas-2026` |
| `edmrkm.pokjawasjember.com` | EDM-RKM | `Subariyanto/si-edm-rkm-madrasah` |

## Deploy Portal Utama ke GitHub Pages

### 1. Buat repo baru di GitHub
- Nama repo: `pokjawas-jember-portal` (atau bebas)
- Visibility: Public

### 2. Push ke GitHub
```bash
cd C:\Users\subar\.openclaw\workspace\pokjawas-jember-portal
git init
git add .
git commit -m "Portal utama Pokjawas Jember"
git branch -M main
git remote add origin https://github.com/Subariyanto/pokjawas-jember-portal.git
git push -u origin main
```

### 3. Aktifkan GitHub Pages
- Buka repo → Settings → Pages
- Source: Deploy from a branch
- Branch: `main` → `/ (root)` → Save
- Tunggu 1-2 menit sampai deploy selesai
- Centang "Enforce HTTPS" setelah tersedia

### 4. Setting Custom Domain di GitHub Pages
- Di halaman Settings → Pages yang sama
- Bagian "Custom domain": ketik `pokjawasjember.com` → Save
- GitHub akan verifikasi DNS (butuh DNS record sudah aktif)

## Setting DNS di Pengelola Domain

Login ke pengelola domain `pokjawasjember.com` (Niagahoster / Rumahweb / Domainesia / dll), lalu tambahkan record berikut:

### Root Domain (pokjawasjember.com)

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | @ | 185.199.108.153 | 600 |
| A | @ | 185.199.109.153 | 600 |
| A | @ | 185.199.110.153 | 600 |
| A | @ | 185.199.111.153 | 600 |

> **Catatan**: IP di atas adalah IP GitHub Pages. Kalau suatu saat berubah, cek di: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

### Subdomain (CNAME ke GitHub Pages)

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | kbc | subariyanto.github.io | 600 |
| CNAME | sipanduzi | subariyanto.github.io | 600 |
| CNAME | presensi | subariyanto.github.io | 600 |
| CNAME | erhk | subariyanto.github.io | 600 |
| CNAME | edmrkm | subariyanto.github.io | 600 |

### Cara input di panel DNS (contoh Niagahoster):
1. Hapus semua record A/CNAME default yang tidak perlu
2. Tambah record → Type: A → Name: `@` → Value: `185.199.108.153` → TTL: 600
3. Ulangi untuk 3 IP GitHub Pages lainnya
4. Tambah record → Type: CNAME → Name: `kbc` → Value: `subariyanto.github.io` → TTL: 600
5. Ulangi untuk subdomain lainnya

### Setting CNAME di Setiap Repo Aplikasi

Untuk setiap subdomain, tambahkan file `CNAME` di root repo masing-masing:

**kbc.pokjawasjember.com:**
- File: `CNAME` di repo `Subariyanto/kbc-pendampingan-piloting2`
- Isi: `kbc.pokjawasjember.com`
- Commit & push ke branch `main` (atau branch yang dipakai GitHub Pages)

**sipanduzi.pokjawasjember.com:**
- File: `CNAME` di repo `Subariyanto/si-pandu-zi-madrasah`
- Isi: `sipanduzi.pokjawasjember.com`

**presensi.pokjawasjember.com:**
- File: `CNAME` di repo `Subariyanto/madrasah-hadir-digital`
- Isi: `presensi.pokjawasjember.com`

**erhk.pokjawasjember.com:**
- File: `CNAME` di repo `Subariyanto/e-rhk-pengawas-2026`
- Isi: `erhk.pokjawasjember.com`

**edmrkm.pokjawasjember.com:**
- File: `CNAME` di repo `Subariyanto/si-edm-rkm-madrasah`
- Isi: `edmrkm.pokjawasjember.com`

## Timeline Aktivasi HTTPS

1. **0-30 menit**: DNS propagasi (bisa lebih cepat, bisa sampai 24 jam)
2. **Setelah DNS aktif**: GitHub Pages auto-detect custom domain
3. **Beberapa jam kemudian**: GitHub otomatis issue sertifikat Let's Encrypt
4. **Centang "Enforce HTTPS"** di Settings → Pages (muncul setelah sertifikat siap)

## Verifikasi

```bash
# Cek DNS propagasi
nslookup pokjawasjember.com
nslookup kbc.pokjawasjember.com

# Cek web server
curl -I https://pokjawasjember.com
```

## Catatan

- Repo aplikasi subdomain TIDAK perlu diubah strukturnya. Cukup tambah file `CNAME` di root.
- **PENTING**: Setelah tambah CNAME di repo, jangan lupa setting Custom Domain di Settings → Pages repo tersebut juga (masukkan subdomain yang sama).
- Kalau aplikasi pakai HashRouter (Vite/React), path setelah `#` tidak terpengaruh custom domain.
- Kalau ada aplikasi yang hardcode URL `subariyanto.github.io/...`, update ke domain baru.