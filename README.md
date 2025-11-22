# Home Media Server – Raspberry Pi + OMV + Docker + Jellyfin + Tailscale

Kompletny projekt domowego serwera multimediów zbudowanego na Raspberry Pi, wykorzystujący OpenMediaVault, Docker oraz Jellyfin. Całość uzupełnia bezpieczny zdalny dostęp realizowany przez Tailscale, dzięki czemu możliwe jest korzystanie z biblioteki multimediów spoza sieci domowej bez konfiguracji portów na routerze.

## 🎯 Cel projektu

Celem było uruchomienie w pełni samodzielnego serwera multimedialnego, dostępnego lokalnie i zdalnie, z wykorzystaniem:
- Raspberry Pi jako hosta,
- OMV jako systemu NAS,
- Dockera jako platformy na Jellyfin,
- Tailscale jako rozwiązania VPN.

Projekt powstał, aby nauczyć się administracji systemami Linux, konteneryzacji oraz konfiguracji usług sieciowych.

## 🧱 Technologie

- Raspberry Pi OS / Debian
- OpenMediaVault (OMV)
- Docker
- Jellyfin
- Tailscale
- SMB / NFS

## 📁 Architektura

[Raspberry Pi / OMV]
        │
        ├── Docker
        │      └── Jellyfin (kontener)
        │
[Lokalna sieć LAN]                      [Zdalny dostęp]
        │                                          │
        └────────── SMB / HTTP  ─────────────── Tailscale (VPN)

## ⚙️ Instalacja i konfiguracja

### 1. Konfiguracja OMV
- Dodanie użytkowników
- Utworzenie udziałów
- Nadanie uprawnień (ACL)
- Włączenie usług SMB/NFS

### 2. Instalacja Dockera
Zrealizowana przez oficjalną wtyczkę OMV.

### 3. Uruchomienie Jellyfin

docker run -d \
  --name jellyfin \
  -p 8096:8096 \
  -v /srv/dev-disk-by-label-media/config:/config \
  -v /srv/dev-disk-by-label-media/movies:/movies \
  -v /srv/dev-disk-by-label-media/tv:/tv \
  --restart=unless-stopped \
  jellyfin/jellyfin

### 4. Zdalny dostęp Tailscale
- instalacja z repo
- logowanie
- automatyczne IP

Dostęp: http://<tailscale-ip>:8096

## 🛠️ Rozwiązane problemy

### 1. Statyczne IP na Raspberry Pi
Ustawienie IP w OMV nie działało. Dopiero:

omv-firstaid

i konfiguracja sieci ustawiła poprawne statyczne IP.

### 2. Dostęp z zewnątrz
WireGuard → problemy, wymaga portów.

Tailscale → działa od razu, bez konfiguracji routera.

## 🔎 Czego się nauczyłem
- Administracja NAS
- Konfiguracja OMV
- Docker
- Jellyfin
- VPN Tailscale
- Rozwiązywanie problemów sieciowych Linux

## 📌 Status projektu
Projekt działa stabilnie 24/7.
