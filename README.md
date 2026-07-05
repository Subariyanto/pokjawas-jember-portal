# Pokjawas Jember — Portal Utama

Portal resmi Kelompok Kerja Pengawas Madrasah Kabupaten Jember.

## Struktur Domain

| Domain | Aplikasi | Repo |
|--------|----------|------|
| `pokjawasjember.com` | Portal Utama | `Subariyanto/pokjawas-jember-portal` |
| `kbc.pokjawasjember.com` | Pendampingan KBC | `Subariyanto/kbc-pendampingan-piloting2` |
| `sipanduzi.pokjawasjember.com` | SiPANDU ZI | `Subariyanto/si-pandu-zi-madrasah` |
| `presensi.pokjawasjember.com` | Presensi QR | `Subariyanto/madrasah-hadir-digital` |
| `erhk.pokjawasjember.com` | e-RHK Pengawas | `Subariyanto/e-rhk-pengawas-2026` |
| `edmrkm.pokjawasjember.com` | EDM-RKM | `Subariyanto/si-edm-rkm-madrasah` |

## Status Deploy

✅ Semua repo sudah disiapkan:
- GitHub Pages aktif untuk semua 6 repo
- CNAME file sudah di-push ke masing-masing repo
- Custom domain sudah diset di GitHub Pages settings

## ⚠️ Yang Harus Yanto Lakukan: Setting DNS

Login ke pengelola domain `pokjawasjember.com`, lalu tambahkan record berikut:

### Root Domain (pokjawasjember.com)

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | @ | 185.199.108.153 | 600 |
| A | @ | 185.199.109.153 | 600 |
| A | @ | 185.199.110.153 | 600 |
| A | @ | 185.199.111.153 | 600 |

> IP GitHub Pages (cek saat ini: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)

### Subdomain (CNAME)

| Type | Name | Value | TTL |
|------|------|-------|-----|
| CNAME | kbc | subariyanto.github.io | 600 |
| CNAME | sipanduzi | subariyanto.github.io | 600 |
| CNAME | presensi | subariyanto.github.io | 600 |
| CNAME | erhk | subariyanto.github.io | 600 |
| CNAME | edmrkm | subariyanto.github.io | 600 |

### Panduan Input DNS (contoh Niagahoster):
1. Hapus A/CNAME record default yang tidak diperlukan
2. Tambah 4 A record untuk `@` ke IP GitHub Pages
3. Tambah 5 CNAME record untuk subdomain ke `subariyanto.github.io`
4. Simpan, tunggu propagasi (5-30 menit, bisa sampai 24 jam)

## Timeline HTTPS

1. Setelah DNS propagasi → GitHub auto-detect domain
2. Beberapa jam kemudian → sertifikat Let's Encrypt auto-issue
3. Centang **"Enforce HTTPS"** di Settings → Pages setiap repo

## Verifikasi

```bash
nslookup pokjawasjember.com
nslookup kbc.pokjawasjember.com
curl -I https://pokjawasjember.com
```

## Catatan Penting

- **Tidak perlu mengubah struktur aplikasi** — semua tetap jalan seperti biasa
- Aplikasi yang pakai HashRouter (Vite/React) tidak terpengaruh
- Kalau ada hardcode URL `subariyanto.github.io/...` di kode, update ke domain baru
- HTTPS butuh waktu 1-24 jam setelah DNS aktif (auto dari GitHub)