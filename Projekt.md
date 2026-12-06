# RustDesk Self-Hosted – Projektübersicht

## Ziel

Eigener RustDesk-Server (hbbs/hbbr) für Christian und seine Kunden. Christian
ist der einzige Operator/Admin und schaltet sich auf Kunden-PCs/-Server auf;
Kunden sind reine Endpunkte (unattended access). Erreichbar unter
`desk.web-seo-consulting.eu`, Zugriff nur für Clients mit passendem Key.

## Aktuelle Architektur (Stand 2026-07-12)

```
Kunden-PC/-Server  ─┐
                     ├─► desk.web-seo-consulting.eu (Hetzner, öffentliche IP)
Christian (Admin)   ─┘        │
                               │  Traefik (Docker) – TCP/UDP-Router
                               │  je RustDesk-Port ein EntryPoint,
                               │  Anbindung über Docker-Labels
                               ▼
                     hbbs/hbbr als Docker-Container
                     (rustdesk/rustdesk-server), selbes
                     traefik_proxy_network wie Traefik,
                     alles auf dem Hetzner-VPS — kein
                     Tunnel, kein separater Server nötig
```

Frühere Iteration (LXC zuhause + WireGuard-Tunnel zu Hetzner) wurde
verworfen und rückgebaut — siehe „Verworfene Architektur" unten. Grund:
einfacher, wartungsärmer und genauso sicher, wenn hbbs/hbbr direkt auf dem
öffentlichen Server laufen statt über einen Tunnel zu einem Heimnetz.

**Repo-Struktur (seit 2026-07-12 generisch, ein Repo für alle Ziele):** Kein
`hetzner-docker/`/`zweitinstanz-docker/` mehr — `docker-compose.yaml`,
`.env.example`, `traefik-patch/` und `README.md` liegen im Repo-Root und
werden über eine lokale, nicht eingecheckte `.env` pro Zielserver
konfiguriert (`RUSTDESK_DOMAIN`, `COMPOSE_PROJECT_NAME`, `PROXY_NETWORK`).
Dasselbe Repo wird so für web-seo-consulting UND eine weitere Organisation
verwendet, jeweils mit eigener `.env` und eigenem `data/`-Verzeichnis
(beides `.gitignore`t).

### Deployment-Ziel (Beispiel: Hetzner web-seo-consulting)

- **hbbs/hbbr** laufen als eigene Docker-Container (offizielles Image
  `rustdesk/rustdesk-server:1.1.15`) im selben `traefik_proxy_network` wie
  der bestehende Traefik-Stack. Konfiguration über `.env`:
  `RUSTDESK_DOMAIN=desk.web-seo-consulting.eu`.
- **Traefik** bindet sie per Docker-Labels an (wie das bestehende
  Dashboard) — kein File-Provider nötig, da Ziel-Container im selben
  Docker-Netzwerk liegen.
- Für jeden RustDesk-Port ein eigener EntryPoint (TCP: 21115, 21116, 21117,
  21118, 21119; UDP: 21116), TCP-Router mit `HostSNI(\`*\`)` (kein SNI/TLS
  bei RustDesk). Patches dafür: `traefik-patch/`.
- DNS: `desk.web-seo-consulting.eu` → öffentliche Hetzner-IP.
- Firewall: TCP 21115/21116/21117/21118/21119 + UDP 21116 offen. Kein
  WireGuard-Port mehr nötig.
- Key `id_ed25519`/`id_ed25519.pub` wird beim ersten Start des `hbbs`-
  Containers im gemounteten `./data`-Verzeichnis neu generiert.
- Reale Traefik-Config auf Hetzner geprüft (2026-07-12): Ports/EntryPoints
  korrekt ergänzt, alte File-Provider-`tcp:`/`udp:`-Sektion (aus der
  WireGuard-Ära) korrekt entfernt — keine Kollision mit den neuen
  Docker-Label-Routern.

### RustDesk-Server: OSS-Version

- Kostenlose OSS-Version reicht aus, da nur Christian als Operator den Key
  besitzt; Kunden sind reine Endpunkte mit Permanent-Passwort + 2FA. Keine
  Mehrbenutzerverwaltung nötig, daher kein Server Pro erforderlich.

## Sicherheitsschichten (Defense in Depth)

1. Hetzner-Firewall: nur die benötigten RustDesk-Ports offen.
2. RustDesk-Key (`-k _` erzwungen) als Gate — **vor Produktivbetrieb aktiv
   testen**, da GitHub-Issues (`rustdesk-server` #123) von unzuverlässigem
   Verhalten berichten.
3. Auf jedem Kunden-PC: starkes Permanent-Passwort + 2FA, keine
   „immer erlauben"-Freigabe.

## Hintergrund-Erkenntnisse (Rechercheergebnisse, weiterhin gültig)

- **Key ≠ Zugriffskontrolle per Default:** Der Public Key verschlüsselt nur;
  ohne `-k <key>`-Parameter beim Start von hbbs/hbbr werden auch Clients ohne
  Key akzeptiert (unverschlüsselt).
- **Ports RustDesk-Server:** hbbs TCP 21115/21116/21118 + UDP 21116; hbbr TCP
  21117/21119. Pro-Version zusätzlich TCP 21114.
- **OSS vs. Pro:** Pro (ab ca. 9,90 $/Monat) bietet Benutzerkonten, Gruppen,
  2FA/LDAP/OIDC, Audit-Log — hier nicht nötig, da nur ein Operator.
- **Reverse-Proxy vor hbbs verschlechtert P2P-NAT-Traversal:** Sobald Traefik
  (oder ein anderer TCP-Proxy) vor hbbs sitzt, sieht hbbs nicht mehr die
  echte öffentliche IP der RustDesk-Clients, sondern nur die interne
  Absenderadresse des Proxys. Direkte P2P-Verbindungen werden dadurch
  unzuverlässiger, Sessions laufen praktisch immer über den Relay (hbbr)
  statt direkt — funktional unproblematisch (nur Server-Bandbreite statt
  reinem P2P), erklärt aber spürbare Verzögerungen beim Verbindungsaufbau
  (P2P-Versuch + Relay-Fallback). Gilt für jedes Setup mit
  Traefik/Reverse-Proxy vor hbbs.
- **`sysctls:` + `network_mode: host` inkompatibel:** Docker/runc verweigert
  Container-Sysctls (z. B. `net.ipv4.conf.all.src_valid_mark=1`) sobald
  `network_mode: host` gesetzt ist (Fehler: `sysctl "..." not allowed in
  host network namespace`). Muss stattdessen auf dem Docker-Host selbst
  gesetzt werden (`/etc/sysctl.d/*.conf` + `sysctl --system`), nicht im
  Compose-File. War relevant für die verworfene WireGuard-Iteration, gilt
  generell für jeden künftigen `network_mode: host`-Container.
- **Docker-in-LXC (Proxmox):** Auf aktuellen Kerneln ist Docker in
  *unprivilegierten* LXCs faktisch kaputt (runc/AppArmor-Probleme) —
  war der Grund für die native hbbs/hbbr-Installation in der verworfenen
  LXC-700-Iteration. Nicht mehr relevant, seit kein LXC mehr genutzt wird,
  aber als generelle Proxmox-Erkenntnis nützlich für andere Projekte.

## Parallel-Setup: weitere Organisation (Zweitinstanz)

Eigenständige, unabhängige RustDesk-Instanz für `desk.example.org`
auf einem separaten VPS der weiteren Organisation — gleiches Architekturprinzip
(hbbs/hbbr in Docker + Traefik-Labels, kein Tunnel), **dasselbe Repo**, nur
mit eigener lokaler `.env` (`RUSTDESK_DOMAIN=desk.example.org`) und
eigenem `data/`-Verzeichnis auf diesem Server. Eigener Key, eigene
ID-Datenbank, komplett getrennt vom web-seo-consulting-Setup.

## Verworfene Architektur (nicht mehr aktiv, 2026-07-12 zurückgebaut)

Frühere Iteration: hbbs/hbbr liefen nativ (ohne Docker) in einem
dedizierten, unprivilegierten LXC auf Christians Proxmox
(Heimnetz), erreichbar über einen WireGuard-Site-to-Site-Tunnel zum
Hetzner-Server, dort per Traefik-File-Provider (TCP/UDP-Router auf externe
IP) eingebunden. Wurde vollständig funktionsfähig getestet (End-to-End-
Verbindung + Fernsteuerung erfolgreich), dann aber zugunsten der einfacheren
Docker-only-Lösung verworfen: der LXC gestoppt und gelöscht, WireGuard-
Stack entfernt, alte Traefik-File-Provider-Patches obsolet. Grund für den
Wechsel: keine Abhängigkeit mehr vom Heimnetz/Proxmox-Verfügbarkeit, weniger
bewegliche Teile (kein Tunnel), Konsistenz mit der Zweitinstanz.

## Nächste Schritte

- Key aus `data/id_ed25519.pub` auf dem Hetzner-Server auslesen (Christian
  macht das selbst) und an Kunden-Clients verteilen
- `-k _`-Erzwingung mit dem neuen Setup erneut verifizieren (Verbindung ohne
  Key muss abgelehnt werden)
- Kunden-Client vorkonfigurieren (Host `desk.web-seo-consulting.eu` + neuer
  Key), Permanent-Passwort + 2FA je Kunden-PC einrichten
