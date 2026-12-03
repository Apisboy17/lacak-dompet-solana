# Lacak Dompet Solana

Web app gratis untuk melacak dompet Solana: lihat saldo SOL, token yang dimiliki, dan harga token live — langsung dari browser, tanpa daftar, tanpa kunci API.

**Demo live:** https://apisboy17.github.io/lacak-dompet-solana/
**Repo:** https://github.com/Apisboy17/lacak-dompet-solana

Dibuat untuk hackathon **Long Tail: Trading & Financial Markets** (Superteam Earn + CoinGecko).

## Yang bisa dilakukan

- **Sambung Dompet Phantom** — satu ketukan, saldo langsung tampil.
- **Lacak alamat manual** — tempel alamat dompet Solana apa pun (dengan validasi format base58), plus tombol "Coba alamat contoh".
- **Saldo SOL + nilai portofolio** — saldo SOL, nilai dalam USD/IDR, perubahan 24 jam, dan total nilai portofolio (SOL + semua token).
- **Token holdings** — daftar token di dompet (USDC, USDT, JUP, RAY, BONK, wSOL, dan lainnya) lengkap dengan jumlah, harga live, dan nilai total.
- **Watchlist token Solana** — harga live SOL, USDC, USDT, BONK, JUP, RAY, WIF, PYTH dengan perubahan 24 jam.
- **Toggle USD / IDR** — semua nilai bisa ditampilkan dalam dolar atau rupiah.
- **Muat ulang harga** — perbarui harga kapan saja.

## Cara menjalankan

Tidak perlu instalasi apa pun:

1. Buka `index.html` di browser, atau buka demo live di atas.
2. Sambungkan dompet Phantom, atau tempel alamat dompet dan tekan "Lacak Alamat".
3. Harga watchlist dimuat otomatis saat halaman dibuka.

## Cara kerja

### CoinGecko API
Harga token diambil dari **CoinGecko API publik (gratis, tanpa kunci)** lewat endpoint:
`GET https://api.coingecko.com/api/v3/simple/price?ids=solana,usd-coin,tether,bonk,jupiter-exchange-solana,raydium,dogwifcoin,pyth-network&vs_currencies=usd,idr&include_24hr_change=true`

Tidak ada `.env` dan tidak ada kunci API yang dibutuhkan — endpoint publik CoinGecko bisa dipanggil langsung dari browser. (File `.env.example` tidak diperlukan karena aplikasi tidak memakai secret apa pun.)

### Solana
- Saldo SOL: JSON-RPC `getBalance` ke endpoint publik `https://api.mainnet-beta.solana.com`.
- Token holdings: JSON-RPC `getTokenAccountsByOwner` (program TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA, encoding `jsonParsed`), lalu mint token dipetakan ke CoinGecko untuk harga.
- Dompet Phantom: `window.solana` (standar Solana wallet adapter di browser).

## Teknologi

- HTML + CSS + JavaScript dalam satu file (`index.html`)
- 100% jalan di browser — tanpa server, tanpa build step, tanpa dependensi, tanpa login
- Data harga: CoinGecko API (publik)
- Data on-chain: Solana JSON-RPC publik

## Atribusi

Data harga oleh [CoinGecko](https://www.coingecko.com).

## Disclaimer

Bukan saran finansial. Harga kripto dapat berubah sewaktu-waktu. Selalu periksa ulang sebelum mengambil keputusan.

## Lisensi

MIT
