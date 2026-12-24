
# Trinkgeld-Rechner

![App Status](https://github.com/niyo96/trinkgeld-rechner/actions/workflows/status.yml/badge.svg)

Web-App zur automatischen Verteilung von Trinkgeld nach gearbeiteten Stunden — für Nachtclubs und ähnliche Veranstaltungsbetriebe.

## Features

- Veranstaltungsdaten eingeben (Start-/Enddatum, Trinkgeldbetrag)
- Beliebig viele Mitarbeiter mit Arbeitszeiten und Pause
- Automatische Datums-Zuordnung (Mitternachtswechsel wird erkannt)
- Dezimale Stundenberechnung (z. B. `16:00–20:15 = 4,25 h`)
- Largest-Remainder-Verfahren: Summe immer exakt gleich Gesamttrinkgeld
- Persistenz via `localStorage` (überlebt Tab-Schließen und Reload)
- Responsives Design mit Angular Material (Light/Dark-Modus)

---

## Lokal starten

Braucht Node 22.22.3+, 24.15+ oder 26+ (Vorgabe von Angular 22).

```bash
cd app
npm install
npm start
# → http://localhost:4200
```

## Tests ausführen

```bash
cd app
npm test
# oder einmalig ohne Watch:
npx ng test --no-watch
```

## Production-Build

```bash
cd app
npm run build
# Output in app/dist/trinkgeld-rechner/browser/
```

---

## Docker

### Lokal bauen und starten

```bash
docker compose up --build
# → http://localhost:80
```

### Nur bauen

```bash
docker build -t trinkgeld-rechner .
docker run -p 80:80 trinkgeld-rechner
```

---

## Deployment (vServer)

### Ablauf

Push auf `main` testet, baut das Image `sha-<commit>` und rollt es per SSH aus. Auf dem Server
nimmt das gemeinsame Skript `app-deploy` nur Aktion und Image-Tag an, wartet auf den Healthcheck
und kehrt bei einem Fehler zum vorherigen Image zurück. Der SSH-Schlüssel ist an genau dieses
Projekt gebunden und erlaubt keine Shell.

- Environment `production` (nur Branch `main`) mit den Secrets `DEPLOY_SSH_KEY`, `DEPLOY_HOST`, `DEPLOY_KNOWN_HOSTS`
- `deploy/docker-compose.yml` liegt auf dem Server unter `/opt/trinkgeld-rechner` und wird bei Änderungen von Hand eingespielt
- Status, Start, Stopp und Rollback: Actions -> "App steuern"

### Workflows

| Workflow | Auslöser | Aufgabe |
|----------|---------|---------|
| `ci.yml` | Push / PR auf `main` | Tests + Production-Build |
| `cd.yml` | Push auf `main` | Image bauen, zu ghcr.io pushen, auf dem Server ausrollen |
| `control.yml` ("App steuern") | manuell | Status, Start, Stopp, Rollback |

### Nützliche Befehle

```bash
gh workflow run control.yml -f aktion=status     # oder start, stop, rollback
gh run list --workflow cd.yml -L 5               # letzte Deploys
```

Auf dem Server (`ssh debian@<server>`):

```bash
echo ACTION=status   | sudo app-deploy trinkgeld production   # laufende und vorherige Version
echo ACTION=rollback | sudo app-deploy trinkgeld production   # zurück zur vorherigen Version
sudo journalctl -t app-deploy -n 50                   # Deploy-Protokoll
sudo docker logs --tail 100 trinkgeld-rechner                    # App-Logs
```

### Updates und Merge-Regeln

- `main` ist geschützt: Änderungen nur per Pull Request mit grüner Prüfung (`test-and-build`), kein direkter Push.
- Dependabot öffnet einmal im Monat gebündelte Update-PRs, Sicherheitsupdates sofort.
- Kleine npm-Updates (minor, patch) mergt und deployt `auto-merge.yml` nach grüner Prüfung selbst. Alles andere mergst du von Hand.

### Backup

Keins nötig: Die App speichert nichts auf dem Server, Eingaben bleiben im Browser (`localStorage`).

---

## Projektstruktur

```
app/
├── src/app/
│   ├── domain/          # Reine Fachlogik (framework-unabhängig)
│   │   ├── tip-calculator.ts
│   │   └── tip-calculator.spec.ts
│   ├── models/          # TypeScript-Interfaces
│   ├── services/        # StorageService (localStorage)
│   └── app.ts           # Hauptkomponente
├── angular.json
└── package.json
Dockerfile
docker-compose.yml
nginx.conf
.github/workflows/
├── ci.yml
└── cd.yml
```
