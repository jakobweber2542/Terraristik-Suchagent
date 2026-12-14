# Terraristik-Suchagent

Prüft alle paar Minuten die neuesten Kleinanzeigen auf terraristik.com und schickt dir eine
Telegram-Nachricht, sobald eine neue Anzeige zu einem deiner Suchbegriffe erscheint.
Läuft kostenlos auf GitHub – dein PC muss dafür nicht eingeschaltet sein.

## Einrichtung (einmalig, ca. 15 Minuten)

### 1. Telegram-Bot anlegen
1. In Telegram nach **@BotFather** suchen (blauer Haken) und öffnen.
2. `/newbot` schicken.
3. Einen Namen eingeben (z. B. `Mein Terraristik Agent`).
4. Einen Benutzernamen eingeben, der auf `bot` endet (z. B. `jakob_terra_bot`).
5. BotFather antwortet mit einem **Token** (sieht aus wie `1234567890:AAH...`). Kopieren und geheim halten.

### 2. GitHub-Konto und Repository
1. Auf <https://github.com> kostenlos registrieren.
2. Rechts oben **+ → New repository**.
3. Name: `terraristik-suchagent`. Sichtbarkeit: **Public** (siehe Hinweis unten). Auf **Create repository** klicken.

### 3. Dateien hochladen
1. Im neuen Repository auf **uploading an existing file** klicken.
2. Den Inhalt des entpackten Ordners hineinziehen: `suchagent.py`, `requirements.txt`, `keywords.txt`, `README.md` und den Ordner `.github`.
3. Unten auf **Commit changes** klicken.
4. Prüfen, ob die Datei `.github/workflows/suchagent.yml` im Repository auftaucht.
   Falls nicht (am Mac sind Ordner mit Punkt oft unsichtbar): **Add file → Create new file**,
   als Namen `.github/workflows/suchagent.yml` eintippen, den Inhalt der Datei hineinkopieren, **Commit changes**.

### 4. Telegram-Token hinterlegen
1. Im Repository: **Settings → Secrets and variables → Actions → New repository secret**.
2. Name: `TELEGRAM_TOKEN`  ·  Secret: das Token von BotFather  ·  **Add secret**.

### 5. Starten
1. In Telegram deinen neuen Bot öffnen und auf **Starten** tippen (schickt `/start`).
   Wichtig: Wer dem Bot als Erstes schreibt, wird sein Besitzer – danach reagiert er nur noch auf dich.
2. Im Repository auf **Actions** gehen. Falls gefragt, Workflows aktivieren.
3. Links **Suchagent** wählen → **Run workflow** → **Run workflow**.
4. Nach ca. einer Minute meldet sich der Bot mit „Suchagent verbunden!“.

Ab jetzt läuft alles automatisch. Beim allerersten Lauf merkt sich der Agent die vorhandenen
Anzeigen, gemeldet werden nur Anzeigen, die danach neu erscheinen.

## Bedienung über Telegram

| Befehl | Wirkung |
|---|---|
| `/add Uroplatus` | Suchbegriff hinzufügen (mehrere mit Komma: `/add Uroplatus, Phelsuma`) und sofort zeigen, was aktuell online ist |
| `/del Uroplatus` oder `/del 2` | Suchbegriff entfernen |
| `/liste` | alle Suchbegriffe |
| `/suche Abronia` | einmalig online suchen, ohne zu speichern |
| `/pause` / `/weiter` | Meldungen anhalten / fortsetzen |
| `/status` | zeigt, dass der Bot läuft (mit Uhrzeit), letzter Treffer, Anzahl Treffer |
| `/hilfe` | Übersicht |

**Wie gesucht wird:** Titel und Text jeder Anzeige werden durchsucht. Groß-/Kleinschreibung
und Umlaute sind egal (`Königspython` findet auch `Koenigspython`). Mehrere Wörter in einem
Begriff müssen alle vorkommen, egal in welcher Reihenfolge. Ein Wort mit Minus schließt aus:
`/add pumilio -suche` meldet keine Suchanzeigen. Mit `|` reicht eine von mehreren
Varianten: `/add Clemmys|Clemys|Tropfenschildkröte adult|geschlechtsreif|weibchen|female`
meldet nur Anzeigen, in denen einer der Namen **und** eines der Zusatzwörter vorkommt.
Gesucht wird auch innerhalb von Wörtern (`adult` findet auch `subadult`). Abkürzungen wie `O. pumilio` am besten
zusätzlich als eigenen Begriff anlegen.

Mehrere Befehle in einer Nachricht gehen auch, jeder in einer eigenen Zeile. Um einen langen Begriff zu löschen, am einfachsten erst `/liste` und dann `/del` mit der Nummer.

Befehle werden bei der nächsten Prüfung verarbeitet, also meist innerhalb von 5 Minuten.
Die Liste kannst du alternativ auch direkt in `keywords.txt` auf GitHub bearbeiten.

## Gut zu wissen
- **Takt:** Jeder Lauf prüft einmal und ist nach ca. 30 Sekunden fertig. Alle 5 Minuten angestoßen wird er von cron-job.org (siehe unten). GitHubs eigener Zeitplan läuft nur als Reserve mit, weil er sehr unzuverlässig ist und teils stundenlang pausiert.
- **Nichts geht verloren:** Fiel eine Prüfung aus, blättert der Agent beim nächsten Mal so viele Seiten zurück, bis er wieder bekannte Anzeigen findet (bis zu 25 Seiten).
- **Public oder Private:** In einem öffentlichen Repository ist GitHub Actions unbegrenzt kostenlos. Dafür sind `keywords.txt` und `state.json` für jeden sichtbar, der das Repository findet (deine Tokens bleiben geheim). Das Repository muss öffentlich bleiben, weil der 5-Minuten-Takt das Freikontingent privater Repositories sprengen würde.
- **Störungen:** Kann der Agent die Seite mehrmals hintereinander nicht lesen, bekommst du eine Warnung per Telegram, und eine Entwarnung, sobald es wieder klappt.
- **Pausieren für längere Zeit:** Actions → Suchagent → „…“ → Disable workflow.

## Zuverlässiger Takt mit cron-job.org

GitHub startet geplante Läufe sehr unzuverlässig. Der kostenlose Dienst cron-job.org stößt
den Agenten stattdessen pünktlich alle 5 Minuten an.

**Stand:** eingerichtet am 14.12.2026. Cronjob „Suchagent“ bei cron-job.org, GitHub-Schlüssel
„cron-job Suchagent“ gültig bis **14.12.2027**.

### Kontrolle
- cron-job.org → Cronjobs → Suchagent → **Verlauf**: jede Ausführung sollte „Erfolgreich / 204 No Content“ zeigen.
- GitHub → **Actions**: alle paar Minuten ein neuer grüner Lauf („Manually run by …“ ist normal, weil er mit deinem Schlüssel gestartet wird).
- Zeigt cron-job.org „401“ oder „403“, ist der Schlüssel abgelaufen oder falsch → siehe unten.

### Schlüssel erneuern (vor dem 14.12.2027, GitHub schickt vorher eine E-Mail)
1. GitHub: Profilbild → **Settings** → ganz unten links **Developer settings** →
   **Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name z. B. `cron-job Suchagent 2027`, Expiration: **Custom** mit einem Datum in einem Jahr.
3. Repository access: **Only select repositories** → `Terraristik-Suchagent`.
4. Permissions → **Add permissions** → **Actions** → **Read and write**.
5. **Generate token** und den Schlüssel (beginnt mit `github_pat_`) kopieren – er wird nur einmal angezeigt.
6. cron-job.org → Cronjobs → Suchagent → Reiter **Erweitert** → beim Header `Authorization`
   den Wert ersetzen durch `Bearer ` + neuer Schlüssel (mit genau einem Leerzeichen) → **Speichern**.
7. Den alten Schlüssel auf GitHub löschen.

### Falls der Cronjob neu angelegt werden muss
- Titel: `Suchagent`
- URL: `https://api.github.com/repos/jakobweber2542/Terraristik-Suchagent/actions/workflows/suchagent.yml/dispatches`
- Terminplan: **Alle 5 Minuten**
- Reiter **Erweitert**:
  - Anfrage-Methode: **POST**
  - Header:
    - `Accept` = `application/vnd.github+json`
    - `X-GitHub-Api-Version` = `2022-11-28`
    - `Authorization` = `Bearer github_pat_...` (dein Schlüssel)
    - `Content-Type` = `application/json`
  - Anfrage-Body: `{"ref":"main"}`
