## Aktueller Stand — 2026-07-12

**Aktives Issue:** Kein Forgejo-Issue.

**Erledigt diese Sitzung:** Repo-Struktur von zwei separaten Unterordnern
(`hetzner-docker/`, `zweitinstanz-docker/`) auf eine generische,
`.env`-gesteuerte Struktur im Repo-Root umgebaut (`docker-compose.yaml`,
`.env.example`, `traefik-patch/`, `README.md`) — ein Repo für beliebig viele
Ziel-Server, Unterscheidung nur über lokale `.env` pro Server. Reale
Traefik-Config auf Hetzner geprüft: Ports/EntryPoints korrekt, alte
File-Provider-Reste aus der WireGuard-Ära korrekt entfernt.

**Nächster Schritt:** Christian legt auf dem Hetzner-Server `.env` an
(`RUSTDESK_DOMAIN=desk.web-seo-consulting.eu`), startet
`docker compose up -d` und liest den neuen Key aus `data/id_ed25519.pub`
aus. Danach `-k _`-Sicherheitstest (Verbindung mit falschem/leerem Key muss
abgelehnt werden).

**Blocker / Offene Fragen:** Keine.

**Stolperfallen:**
- CI: Die Compose-Prüfung läuft mit `--env-file .env.example`, weil es keine `.env` im Repo gibt. Neue Pflichtvariablen müssen deshalb in `.env.example` stehen.
- RustDesk-Key sichert standardmäßig nur die Verschlüsselung, nicht den
  Zugriff — `-k`-Erzwingung vor Produktivbetrieb aktiv testen (bekannte
  GitHub-Issues mit unzuverlässigem Verhalten).
- Reverse-Proxy (Traefik) vor hbbs verschlechtert P2P-NAT-Traversal —
  Sessions laufen praktisch immer über Relay (hbbr) statt direkt,
  funktional unproblematisch, aber Verbindungsaufbau kann etwas dauern.
- `data/` (Private Key + SQLite-DB) und `.env` sind bewusst nicht in Git —
  bei jedem Server-Deployment lokal neu anlegen, nicht kopieren/committen.
