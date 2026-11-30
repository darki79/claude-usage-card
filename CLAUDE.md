# Claude Usage Card – Hinweise für Claude Code

Lovelace-Karte (Vanilla JS, keine Build-Schritte) für die Integration
[hass-claude-usage](https://github.com/trickv/hass-claude-usage). Repo:
`darki79/claude-usage-card`. Antworte auf Deutsch.

## Arbeitsteilung

- Neue Designs entstehen im claude.ai-Chat und werden dort als Vorschau in Marcels Home
  Assistant getestet. Der Chat schreibt nie selbst ins Repo, er liefert einen Export.
- Claude Code übernimmt den Export ins Repo: Diff prüfen, Tests laufen lassen, committen,
  pushen, Release anlegen.

## Aufbau

- `dist/claude-usage-card.js`: Karte (`claude-usage-card`) und Editor
  (`claude-usage-card-editor`) in einer Datei, Shadow DOM, kein Framework, keine Abhängigkeiten.
- Stile: `default` (Layouts `bars`, `columns`, `rings`), `minimal` und die Skins `terminal`,
  `retro`, `synthwave`, `paper`, `cupertino`, `shell`, `material`, `matrix`, `eink`.
  Jeder Skin hat eine eigene `_render<Name>`-Methode und einen CSS-Block mit eigenem Präfix.
- Liest nur Sensoren der Integration `hass_claude_usage` (Attribute `kind`, `resets_at`,
  `severity`, `model`). Prognose und Verlauf über WS `history/history_during_period`.
- Eingebettet: VT323-Subset (Lizenz in `fonts-OFL-VT323.txt`) und eine eigene 5×7-Punktschrift
  (`DOT_FONT`) für den Skin `matrix`.

## Tests

```bash
node --check dist/claude-usage-card.js
node test/forecast.test.js
node test/render.test.js   # rendert jeden Stil, prüft Ausgabe und Editor-Schema
```

Alle drei laufen auch im Workflow „Validate“. Entwickelt wird auf Marcels Home-Server (Linux,
Node LTS): Tests vor dem Commit lokal laufen lassen, der Umweg über einen Branch ist nicht nötig.
Vor einem Release „Validate“ auf `main` abwarten.

## Screenshots

`tools/screenshots/gallery.html` zeigt jeden Stil mit festen Beispieldaten.
`node tools/screenshots/shoot.mjs` schreibt daraus alle Bilder nach `docs/images/`, inklusive
`overview.png`. Voraussetzung: Playwright mit Chromium
(Linux: `npm i --no-save playwright && npx playwright install --with-deps chromium`;
`node_modules` nicht committen). Bei einem neuen Stil:
eine `shot(...)`-Zeile in `gallery.html` ergänzen, Skript laufen lassen, Bilder ansehen.

## Release

1. `CARD_VERSION` in `dist/claude-usage-card.js` erhöhen und einen Abschnitt in
   `CHANGELOG.md` schreiben, auf Englisch: der Marketplace zeigt ihn beim Update an.
2. Committen, pushen, „Validate“ abwarten (HACS-Prüfung und Tests müssen grün sein).
3. Release anlegen. Der Tag muss zu `CARD_VERSION` passen, sonst bricht der Release-Workflow
   absichtlich ab. Die Release-Notizen kommen aus dem passenden Abschnitt in `CHANGELOG.md`:
   ```bash
   V=1.2.2
   awk "/^## $V\$/{f=1;next} /^## /{f=0} f" CHANGELOG.md > /tmp/notes.md
   gh release create "v$V" --title "v$V" --notes-file /tmp/notes.md
   ```

## Katalog

Die Karte steht im Katalog des Home-Assistant-Marketplace (über `hacs/default`, Antrag
hacs/default#12888, gemergt am 3. November 2026). Regeln: https://hacs.xyz/docs/publish/include

## Beim Ändern der Karte

- Neue Texte immer in `STRINGS.en` und `STRINGS.de` eintragen.
- README-Optionstabelle und `CHANGELOG.md` pflegen.
- Tests laufen lassen.

## Arbeitsweise mit Marcel

- Antworten auf Deutsch, `CHANGELOG.md` auf Englisch.
- Neue Funktionen erst als DEV-Karte in Home Assistant zeigen, Release erst nach seinem OK.
- Neue Editor-Texte in allen 15 Sprachen pflegen (der Render-Test prüft, dass alle dieselben Schlüssel haben).
- Neue Optionen sind standardmäßig aus, außer Marcel will es anders.
- Neue Funktionen im CHANGELOG in 2–3 einfachen Sätzen erklären, gern mit Beispiel.

## DEV-Karte in Home Assistant testen

Die Karte ist mit 15 Sprachen rund 175 KB groß und passt nicht als Inline-Ressource (Grenze etwa 128 KB).

1. DEV-Fassung bauen: in einer Kopie von `dist/claude-usage-card.js` die Tags umbenennen
   (`claude-usage-card` → `claude-usage-card-dev`, `claude-usage-card-editor` → `claude-usage-card-dev-editor`,
   `claude-usage-feature` → `claude-usage-feature-dev`), die Namen in `customCards` und
   `customCardFeatures` um „(DEV)“ ergänzen, `CARD_VERSION` auf `x.y.z-dev` setzen.
2. Die Datei als `claude-usage-card-dev.js` in einen verwaisten Branch `dev` legen (eigenes Worktree,
   `main` bleibt unberührt) und pushen.
3. In HA als Ressource (Typ `module`) registrieren:
   `https://cdn.jsdelivr.net/gh/darki79/claude-usage-card@<commit-sha>/claude-usage-card-dev.js`
   Immer die Commit-SHA nehmen, nicht `@dev` (jsDelivr cached Branch-Adressen bis zu 12 Stunden).
   Vorher mit `shasum` prüfen, dass jsDelivr dieselbe Datei ausliefert.
4. Testkarten als eigenen Abschnitt „DEV x.y.z“ ganz vorne in Dashboard `lovelace-config`,
   Ansicht `claude-usage-card` anlegen.
5. Marcel lädt die Seite hart neu (Browser: Cmd + Shift + R, App: Frontend-Cache zurücksetzen).
6. Nach dem Release aufräumen: DEV-Abschnitt, DEV-Ressource und Branch `dev` (lokal und auf GitHub) löschen.

## Offen

- Schönheitsfehler: Hat der Recorder nur einen Tag Daten, steht in den Details „1 Tage“
  (Text `dt_short`, alle Sprachen ohne Einzahl).
- Mögliche Idee: Blueprint für Benachrichtigungen („Session bei 85 %“, „Limit erreicht“, „Session zurückgesetzt“).
