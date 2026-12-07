# PhotoVault

**Category:** Forensics (Android) · **Difficulty:** Easy–Medium

## Description
Seorang freelancer bernama Raka dicurigai menyimpan data proyek secara tersembunyi di ponselnya.
Kami berhasil mendapatkan dump filesystem Android miliknya. Temukan apa yang disembunyikan.

> *Hint: tidak semua yang terlihat di galeri itu "hanya gambar". Kadang yang tersembunyi ada di bit paling kecil.*

**Flag format:** `FLAG{...}`

## Download
File challenge: **`android_dump.zip`** (~188 MB), tersedia di halaman
[Releases](../../releases) repo ini.

Verifikasi dengan SHA-256 (lihat [`release-assets/SHA256SUM`](release-assets/SHA256SUM)):

```
53b989518cfc614973169ec68b05927c7a947eabf77bb3fdafde9a1c2f950dd4  android_dump.zip
```

## Catatan
- Dump berupa hasil ekstraksi `/data` dari emulator Android 14 (userdebug, root).
- Tool yang berguna: [ALEAPP](https://github.com/abrignoni/ALEAPP), [JADX](https://github.com/skylot/jadx),
  `binwalk`, `stegsolve` atau script Python/PIL, dan `zbarimg`.
- Tidak perlu menjalankan emulator ataupun brute force.
