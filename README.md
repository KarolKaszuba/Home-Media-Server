Home Media Server – Raspberry Pi + OMV + Docker + Jellyfin + Tailscale

Kompletny projekt domowego serwera multimediów zbudowanego na Raspberry Pi, wykorzystujący OpenMediaVault, Docker oraz Jellyfin. Całość uzupełnia bezpieczny zdalny dostęp realizowany przez Tailscale, dzięki czemu możliwe jest korzystanie z biblioteki multimediów spoza sieci domowej bez konfiguracji portów na routerze.

⸻

🎯 Cel projektu

Celem było uruchomienie w pełni samodzielnego serwera multimedialnego, dostępnego lokalnie i zdalnie, z wykorzystaniem:
	•	Raspberry Pi jako hosta,
	•	OMV jako systemu NAS,
	•	Dockera jako platformy na Jellyfin,
	•	Tailscale jako rozwiązania VPN.

Projekt miał również służyć nauce administracji systemami Linux, konteneryzacji oraz konfiguracji usług sieciowych.

⸻

🧱 Technologie
	•	Raspberry Pi OS / Debian
	•	OpenMediaVault (OMV) jako baza serwera NAS
	•	Docker (instalacja i zarządzanie natywnie w OMV)
	•	Jellyfin jako serwer multimediów
	•	Tailscale (WireGuard) do zdalnego dostępu
	•	SMB / NFS do udostępniania katalogów
	•	System plików ext4 na dyskach USB
