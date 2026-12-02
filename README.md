# Ultah Vina — Birthday Quest

Halaman ulang tahun interaktif satu file untuk Vina: mini-game tangkap bekal, tiup lilin, lalu claw machine hadiah.

## Fitur

- 3 stage: catch items → tiup lilin → claw machine.
- Claw machine dengan 8 tipe hadiah, kapsul acak, dan hadiah yang konsisten antara kapsul, capit, dan voucher card.
- SFX + musik latar disintesis pakai Web Audio (tanpa file audio eksternal).
- Tombol mute di top bar; pilihan disimpan di `localStorage`.
- Responsif, dengan dukungan `prefers-reduced-motion`.

## Jalanin lokal

Buka `index.html` langsung di browser.

Kalau mau mic stage 2 dan audio berjalan normal, serve lewat localhost/HTTPS:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Deploy: Coolify + Cloudflare Tunnel

Arsitektur:

```text
Internet -> Cloudflare (HTTPS) -> cloudflared -> 127.0.0.1:4477 -> Nginx (Coolify static)
```

1. Push repo ini ke Git (private lebih aman karena isinya personal).
2. Di Coolify: **+ New** → pilih repo → Build pack **Static**.
   - **Base Directory:** `/`
   - **Ports Exposed:** `80`
   - **Port Mappings:** `127.0.0.1:4477:80`
   - **Domains:** kosongkan
   - Klik **Deploy**.
3. Di Cloudflare Zero Trust: **Networks → Tunnels** → pilih tunnel.
   - **Public hostname:** `vina.domainmu.com`
   - **Service:** `HTTP` → `http://127.0.0.1:4477`
   - DNS CNAME dibuat otomatis; pastikan **Proxied**.
4. Buka `https://vina.domainmu.com`.

Catatan:

- `cloudflared` harus bisa mengakses `127.0.0.1:4477`. Kalau tunnel jalan di Docker, pakai host networking atau ganti ke IP LAN host.
- Port mapping loopback dipakai supaya Cloudflare yang memegang HTTPS dan menghindari redirect loop Traefik/Coolify.
- Kalau build pack **Static** belum ada di versi Coolify, pakai Dockerfile:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
```

- Halaman ini personal. Pertimbangkan repo private, subdomain yang sulit ditebak, dan `<meta name="robots" content="noindex, nofollow">` atau Cloudflare Access.
