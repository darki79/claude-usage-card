# Übergabe: Claude Usage Card auf den Home-Server

Stand: 30. November 2026. Bisher lief das Projekt in Claude Code auf Marcels Mac. Ab jetzt läuft es
auf dem Home-Server. Diese Datei beschreibt, was dort einzurichten ist und was nicht im Repo steht.

## 1. Einrichten (macht Marcel)

1. **Claude Code** installieren und anmelden.
2. **Node.js** (aktuelle LTS-Version) und **git** installieren. In git Name und E-Mail für die Commits setzen
   (wie auf dem Mac: Benutzer `darki`).
3. **GitHub-CLI** installieren und anmelden: `gh auth login`. Ohne sie gehen Push und Release nicht.
4. **Home-Assistant-Verbindung (MCP)** in Claude Code einrichten, mit der Adresse der HA-Instanz und
   einem langlebigen Zugriffstoken (HA: Profil → Sicherheit → Langlebige Zugriffstoken).
   Auf dem Mac lief sie über die Connectors der Desktop-App, die kommen nicht mit.
5. Repo holen:
   ```bash
   git clone https://github.com/darki79/claude-usage-card.git
   cd claude-usage-card
   ```
6. Claude Code im Repo starten: direkt per SSH-Shell mit `claude`, oder in der Desktop-App auf dem Mac
   eine Sitzung über die SSH-Verbindung zum Server.

## 2. Prüfen (macht Claude auf dem Server)

```bash
node --check dist/claude-usage-card.js
node test/forecast.test.js
node test/render.test.js
gh auth status
```

Alle Tests müssen grün sein. Danach mit dem HA-MCP einmal die Dashboard-Ressourcen auflisten, um zu
sehen, ob die Verbindung steht.

Screenshots (`tools/screenshots/shoot.mjs`) brauchen Playwright mit Chromium. Unter Linux:

```bash
npm i --no-save playwright && npx playwright install --with-deps chromium
node tools/screenshots/shoot.mjs
```

`node_modules` danach nicht committen.

## 3. Was nicht in der CLAUDE.md steht

**DEV-Karte in Home Assistant testen.** Die Karte ist mit 15 Sprachen rund 175 KB groß und passt nicht
mehr als Inline-Ressource (Grenze etwa 128 KB). Bewährter Ablauf:

1. DEV-Fassung bauen: in einer Kopie von `dist/claude-usage-card.js` die Tags umbenennen
   (`claude-usage-card` → `claude-usage-card-dev`, `claude-usage-card-editor` → `claude-usage-card-dev-editor`,
   `claude-usage-feature` → `claude-usage-feature-dev`), die Namen in `customCards` und `customCardFeatures`
   um „(DEV)“ ergänzen, `CARD_VERSION` auf `x.y.z-dev` setzen.
2. Die Datei als `claude-usage-card-dev.js` in einen verwaisten Branch `dev` legen (eigenes Worktree,
   `main` bleibt unberührt) und pushen.
3. In HA als Ressource (Typ `module`) registrieren:
   `https://cdn.jsdelivr.net/gh/darki79/claude-usage-card@<commit-sha>/claude-usage-card-dev.js`
   Immer die Commit-SHA nehmen, nicht `@dev`: jsDelivr hält Branch-Adressen bis zu 12 Stunden im Cache.
   Vorher mit `shasum` prüfen, dass jsDelivr dieselbe Datei ausliefert.
4. Testkarten als eigenen Abschnitt „DEV x.y.z“ ganz vorne in Dashboard `lovelace-config`,
   Ansicht `claude-usage-card` anlegen.
5. Marcel lädt die Seite hart neu (Browser: Cmd + Shift + R, App: Frontend-Cache zurücksetzen).
6. **Nach dem Release aufräumen:** DEV-Abschnitt löschen, DEV-Ressource löschen, Branch `dev` lokal und
   auf GitHub löschen.

**Arbeitsweise mit Marcel**
- Antworten auf Deutsch, CHANGELOG auf Englisch (der Marketplace zeigt ihn beim Update an).
- Neue Funktionen erst als DEV-Karte in HA zeigen, Release erst nach seinem OK.
- Neue Editor-Texte in allen 15 Sprachen pflegen (der Render-Test prüft, dass alle dieselben Schlüssel haben).
- Neue Optionen sind standardmäßig aus, außer Marcel will es anders.
- Neue Funktionen im CHANGELOG in 2–3 einfachen Sätzen erklären, gern mit Beispiel.

## 4. Aktueller Stand

- **v1.3.0** ist veröffentlicht (Release-Workflow und „Validate“ grün). Neu: „Verfügbar“-Zeile
  (`show_budget`), Hervorhebung des Limits, das zuerst greift (`highlight_binding`), Details zum Aufklappen
  (`show_details`, `details_days`), Tile-Feature `custom:claude-usage-feature`, Buy-me-a-coffee-Link im Editor
  und in der README, `.github/FUNDING.yml`.
- Keine DEV-Reste: Branch `dev`, DEV-Ressource und DEV-Abschnitt sind entfernt.
- Marcels eigene Installation steht noch auf 1.2.2 und wird über den Marketplace aktualisiert.

## 5. Offene Punkte

- Schönheitsfehler: Hat der Recorder nur einen Tag Daten, steht in den Details „1 Tage“ (Text `dt_short`,
  alle Sprachen ohne Einzahl).
- `CLAUDE.md` sagt noch „Auf Marcels Mac ist Node über Homebrew installiert“. Auf dem Server anpassen und
  den DEV-Ablauf aus Abschnitt 3 dorthin übernehmen, dann kann diese Datei weg.
- Mögliche nächste Idee aus der letzten Runde (bewusst zurückgestellt): ein Blueprint für Benachrichtigungen
  („Session bei 85 %“, „Limit erreicht“, „Session zurückgesetzt“).
