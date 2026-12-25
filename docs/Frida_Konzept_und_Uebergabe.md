# Frida – Konzept & Codeübergabe

**Name:** Frida („dein Jahr in Farbe")
Persona-Ansatz: Die App ist eine Begleiterin, keine Software – sie spricht in der Ich-Form („Ich bin Frida. Ich male dein Jahr auf eine Seite."). Die Malerin-Assoziation ist gewollt und trägt die Filzstift-Ästhetik. Perspektivisch kann Frida eine Stimme bekommen (siehe Backlog V2).

**Stand:** 25.12.2026 · **V2.3** (V1 aus dem Chat, V1.1–V1.3.2, V2.0 und die Redesign-Runden V2.1–V2.1.2 sowie die Bild-Exporte V2.2 in Claude Code umgesetzt)
**Dateien:** `index.html` (die App, ehemals `frida.html`) + `sw.js` + `manifest.webmanifest` + App-Icons + `favicon.ico`. Die App selbst bleibt eine einzige Datei ohne Build und ohne Abhängigkeiten, komplett offline-fähig; Service Worker und Manifest sind bewusste, minimale Ausnahmen für die PWA-Installation.

---

## 1. Die Idee in einem Satz

Ein digitales Bullet Journal in Filzstift-Optik: jeden Tag in unter 30 Sekunden festhalten, wie es dir ging und was los war – und am Monatsende auf einen Blick sehen, was dich wirklich bewegt. Lokal, privat, ohne Konto, ohne Abo, ohne Druck.

---

## 2. Markt-Snapshot (Recherche Juli 2026)

Der Markt teilt sich in fünf Cluster:

| Cluster | Vertreter | Stärke | Schwäche |
|---|---|---|---|
| Schnell-Logger | Daylio, Moodflow | Check-in in Sekunden, Monats-Heatmap | 5 Standard-Moods, generisch, Abo für Tiefe |
| Gamification | Finch (virtueller Vogel) | Warm, niedrigschwellig, hohe Bindung | Kaum Analyse, kaum Datenexport |
| Daten & Symptome | Bearable | Korrelation Mood/Schlaf/Medikation | Klinisch-nüchtern, Overkill für Alltag |
| Emotionsvokabular | How We Feel (Yale) | 100+ Emotionen, kostenlos | Kein Export, keine Habits |
| Habit-Builder | HabitBox, Streaks | Konsistenz, Heatmap, on-device | Binäres Modell, Streak-Druck, keine Befindlichkeit |

**Vier Befunde, auf denen Frida aufbaut:**

1. **Zyklus fehlt fast überall.** Die dedizierten Mood-Apps (Daylio, How We Feel, Moodfit, Stoic, Finch) haben praktisch kein Zyklus-Tracking – nur Nischen-Apps wie Go Go Gaia besetzen das. Im Referenz-Screenshot ist „Periode" eine selbstverständliche Zeile. Genau da liegt die Lücke für die weibliche Zielgruppe.
2. **Streaks sind der Abbruchgrund Nr. 1.** Das dokumentierte Muster: zwei Wochen euphorisch tracken, ein Tag verpasst, Streak weg, App nie wieder geöffnet. Frida hat deshalb **bewusst keine Streaks** – ein leerer Tag ist einfach ein leeres Feld, kein Versagen. Das steht seit V1.1 auch wörtlich im Onboarding.
3. **Der Check-in entscheidet.** Die beste App ist die, deren Log man in 10–30 Sekunden zur immer gleichen Tageszeit schafft. V1 ist exakt darauf gebaut: Ampeln tippen, Chips tippen, fertig.
4. **Privacy allein differenziert nicht mehr.** On-device ohne Account bieten auch HabitBox & Co. Die Differenzierung liegt in der Kategorie: Habit-Builder messen Disziplin (binär, Streak), Frida zeichnet Zustand auf (Gefühle, Schlaf, Zyklus, Notiz nebeneinander) – Selbstverstehen statt Selbstoptimierung.

**Kultureller Rückenwind:** „Year in Pixels" (2015 von der Bullet-Journal-Szene erfunden) ist auf TikTok/Instagram ein lebendiger Trend (#bujo, Habit-Tracker-Reels wie die Design-Vorlage mit 38k Likes). Die Ästhetik ist etabliert – digital aber fast immer als sterile Pixel-Grids umgesetzt, nicht als Filzstift-Journal.

---

## 3. Positionierung

**Nicht noch ein Daten-Dashboard – sondern dein Journal, das mitdenkt.**

1. **100 % lokal.** Kein Konto, keine Cloud, kein Server. Die Daten liegen im Gerätespeicher, das Backup ist eine JSON-Datei in deiner Hand.
2. **Zyklus als gleichberechtigtes Signal** – neben Schlaf, Sport, Gefühlen. Keine separate Perioden-App nötig.
3. **Kein Streak-Terror.** Lücken sind erlaubt. Frida belohnt Hinschauen, nicht Lückenlosigkeit.
4. **Bullet-Journal-Ästhetik statt Pixel-Sterilität.** Filzstift-Swatches, Punktraster-Papier, Handschrift – digital, aber mit Journal-Seele.
5. **Eine Begleiterin, kein Tool.** Frida spricht in der Ich-Form und gibt regelbasierte, warme Impulse aus den eigenen Daten („3× Sport in Folge – morgen darf Pause sein") statt Statistik-Friedhof.

---

## 4. Zielgruppe

Primär Frauen ca. 18–40, Bullet-Journal-/Self-Care-affin, Instagram-/TikTok-sozialisiert, genervt von Abo-Apps und Datenkraken. Sekundär: alle, die ein ruhiges, privates Tages-Log wollen.

---

## 5. Ist-Stand V1.1 (implementiert)

**Aus V1 übernommen:**

- **Splash-Screen** (Wortmarke „Frida" + drei aufpoppende Marker). Seit V1.3.2 individualisiert: Nach der Einrichtung begrüßt der Start persönlich nach Tageszeit („Hey, {Name}." in Handschrift, von 18 bis 5 Uhr „Guten Abend, {Name}."), die Wortmarke rückt in die Unterzeile („Frida · dein Jahr in Farbe"). Vor der Einrichtung bleibt der generische Splash.
- **Einmaliges Onboarding** (3 Schritte): Frida stellt sich in der Ich-Form vor + fragt den Namen ab → Themenauswahl (12 Default-Habits, vorausgewählt, abwählbar) → Backup-Erklärung. Neu: Enter im Namensfeld springt weiter, das No-Streak-Versprechen steht im Willkommenstext.
- **Heute-Screen**: Begrüßung nach Tageszeit („Hey, Lena.", von 18 bis 5 Uhr „Guten Abend, Lena."), 14-Tage-Streifen zum Nachtragen, Check-in-Formular (Ampel-Fragen + Chips + optionale Notiz), nach dem Speichern Zusammenfassung + Impulse; Eintrag jederzeit editierbar
- **Monatsraster** (Kern-Screen, 1:1 an der Vorlage): Zeilen = Habits als Pillen-Labels (sticky), Spalten = Tage 1–31, Filzstift-Swatches, Heute-Spalte markiert, horizontal scrollbar, Zell-Tap → Nachtrag; Monatsnavigation über alle Monate
- **Jahr in Farben**: 12×31-Grid, Tagesfarbe = Gefühle-Ampel; darunter Monats-Statistik
- **Mehr-Screen**: Backup exportieren/importieren (JSON), Habits verwalten, Name ändern, alles zurücksetzen, Disclaimer
- **Backup-Banner**: erscheint automatisch, wenn das letzte Backup ≥ 14 Tage her ist

**Neu in V1.1 (Backlog abgearbeitet):**

- **PWA-Basis**: `manifest.webmanifest`, App-Icons (180/192/512), Service Worker mit Offline-Start; Installations-Hinweis-Karte im Mehr-Screen, die nur außerhalb des Standalone-Modus erscheint
- **Habits verwalten**: umbenennen, löschen (Einträge bleiben im Backup erhalten) und per Drag am ≡-Handle sortieren (Pointer Events, iOS-tauglich) – zusätzlich zu ein-/ausblenden und neu anlegen
- **Notiz-Verlauf**: alle Notizen des angezeigten Monats als Liste unter dem Raster, Tap springt zum Tag
- **Haptisches Feedback** beim Setzen eines Markers und beim Speichern (`navigator.vibrate`, wo verfügbar – iOS Safari unterstützt es derzeit nicht, dort ohne Effekt)
- **Sanfte In-App-Erinnerung**: ab 18 Uhr ohne Eintrag ein Hinweissatz im Heute-Screen plus dezenter Punkt am Heute-Tab – kein Push, kein Druck
- **Impulse-Engine überarbeitet**: Regeln + Texte in eigene Datenstruktur ausgelagert (V2-Punkt vorgezogen), neue Regel für Erkältung, Texte geschärft (siehe Abschnitt 9)

**Neu in V1.3 (Inhalte-Review + Bedienung):**

- **Inhalte-Review der Check-in-Karten:** Unter „Wie war dein Tag?" stehen nur noch echte Ampel-Fragen (Gefühle, Schlaf). „Gut geschlafen" wurde zu **„Schlaf"** umbenannt (die Antwort gut–mittel–schwer passt sonst nicht zur Aussage). **„Obst & Gemüse"** wurde von der Ampel zum Häkchen und antwortet damit auf „Was war heute los?" – „Obst & Gemüse: schwer" ergab keinen Sinn. `touchUpDefaults()` hebt bestehende Geräte und alte Backups sanft an – aber nur, solange das Thema noch unverändert dem alten Default entspricht (eigene Umbenennungen bleiben unangetastet); alte Ampel-Werte für Obst & Gemüse werden zu `true` konvertiert.
- **Zurück-Button im Onboarding:** Schritt 2 und 3 haben einen „Zurück"-Ghost-Button – Name und Themenauswahl bleiben beim Zurückblättern erhalten.
- **Persönliche Willkommens-Animation:** Nach „Los geht's" erscheint einmalig ein Overlay im Splash-Stil mit den drei aufpoppenden Markern und der Tageszeit-Begrüßung (**„Hey, {Name}."** bzw. abends **„Guten Abend, {Name}."**) in Handschrift, das nach ~2,4 s von selbst in den Heute-Screen übergeht.
- **Jedes Tippen speichert:** Ampel-Tipp, Chip-Tipp und Notiz (entprellt) schreiben sofort in den State – es kann kein Eintrag mehr „verloren gehen", weil der Speichern-Button vergessen wurde. Der Button heißt jetzt **„Fertig"** und schließt den Tag nur noch ab (Zusammenfassung + Impulse). Werden alle Markierungen wieder abgewählt, wird der leere Tag sauber entfernt statt als leerer Eintrag zu bleiben.

**Neu in V2.0 (V2-Backlog bis auf die Stimme + Feinschliff + neue Ideen):**

- **Blätterbare Jahresansicht:** Pfeile wie in der Monatsnavigation, vom Jahr des ältesten Eintrags (bzw. der Einrichtung) bis heute. Damit bleibt das 2026er-Jahresbild auch ab dem 1.1.2027 erreichbar. Beim Blättern in ein vergangenes Jahr zeigt die Statistik-Karte „{Jahr} in Zahlen" statt des aktuellen Monats.
- **Zyklus-Intelligenz:** Aus den getrackten Perioden-Tagen (Lücken ≤ 2 Tage = dieselbe Periode) werden Zyklusstarts gruppiert; ab 2 Starts mit plausiblen Längen (18–45 Tage) wird der Schnitt der letzten 6 Zyklen gebildet. Der Heute-Screen zeigt Zyklustag, Rhythmus und die geschätzte nächste Periode – mit festem Disclaimer („keine Grundlage für Verhütung, keine Diagnose"). Ein neuer Impuls meldet sich 2 Tage vor dem erwarteten Start. Erscheint nur, wenn das Thema „Periode" aktiv ist und genug Daten da sind.
- **Korrelations-Karten** („Frida ist was aufgefallen", Jahr-Screen): Gleiche-Tag-Zusammenhänge zwischen Häkchen- und Ampel-Themen. Konservativ: mindestens 8 Tage je Gruppe, mindestens 18 Prozentpunkte Unterschied im Grün-Anteil, max. 3 Karten, Formulierung immer als Muster („häufiger/seltener grün – X % statt Y %"), nie als Ursache.
- **Themes:** Klassik, Rosé, Nachtpapier – reine CSS-Token-Overrides über `html[data-theme]`, Auswahl im Mehr-Screen, `theme-color`-Meta zieht mit. Auch die Canvas-Bilder folgen dem Theme.
- **PIN-Sperre (Sichtschutz):** optionale 4-stellige PIN, als Hash in `settings.pin` (keine Verschlüsselung – ehrlich als Sichtschutz kommuniziert). Sperrt beim Start und nach > 5 Minuten im Hintergrund. „PIN vergessen?" bietet nur den ehrlichen Ausweg: Zurücksetzen (Backup danach wieder einspielbar).
- **CSV-Export** zusätzlich zu JSON (Mehr → Backup): Semikolon-getrennt für deutsches Excel/Numbers, BOM für Umlaute, Formel-Injection entschärft (`'`-Präfix bei `=+-@`). Zählt bewusst **nicht** als Backup (Reviews/Einstellungen stecken nur im JSON).
- **Teilbares Wochenbild:** Canvas-Render der letzten 7 Tage (1080×1080, Papier-Look, Klecks-Swatches, ohne Notizen und ohne Namen), Versand über das Teilen-Blatt wie beim Backup. Monat-Screen → „Zum Teilen".
- **Jahresreview + teilbares Jahresbild:** Am 31.12. fragt Frida analog zum Monatsreview nach dem Jahr (Nachholen 1.–7. Januar); gespeichert unter `reviews["YYYY"]`. Das 12×31-Jahresgrid gibt es als Canvas-JPG („Mein Jahr als Bild") – der Year-in-Pixels-Social-Moment.
- **Jahresrückblick (V2.2):** Ab 31.12., 23:59 Uhr Ortszeit zeigt Frida einmal von selbst das ganze Jahr auf einer Seite (Zahlen, Monatssäulen, alle Themen) – im Januar noch nachgeholt, danach dauerhaft im Jahr-Screen, als JPG teilbar. Merker: `profile.lastRecapShown`.
- **Gedrehte Ansicht (V2.3):** Woche und Monat zeigen Tage als Zeilen und Themen als senkrechte Spaltenköpfe, in der App wie im Bild. Die Kopfzeile haftet beim Scrollen, seitliches Wischen entfällt. Ersetzt das Monatsraster aus V1 (Zeilen = Habits, Spalten = Tage).
- **Monatsreview nachholen & bearbeiten:** Verpasste Reviews werden in den ersten 7 Tagen des Folgemonats nachgefragt (nur wenn der Monat Einträge hat); jede Review-Karte hat „Bearbeiten", vergangene Monate ohne Review „Review nachtragen". Manuelles Öffnen fasst `lastReviewPrompt` nicht an.
- **„Vor einem Jahr":** Karte im Heute-Screen, wenn es zum angezeigten Tag einen Eintrag vom selben Kalendertag des Vorjahres gibt (Farben + Notiz). Die emotionale Belohnung fürs Dranbleiben.
- **Notiz-Suche** (Monat-Screen): Volltextsuche über alle Notizen aller Monate, Tap springt zum Tag.
- **Mehr Impulse + saisonale Varianten:** neue Regeln (Streit, Zyklus-Vorbote, Winterlicht, „Menschen tun dir gut"), der grüne Fallback-Anker hat jetzt vier Jahreszeiten-Texte (`FALLBACK_SEASONS`).
- **Feinschliff:** Monats-Statistik speist sich aus den tatsächlich aktiven Themen statt hart verdrahtetem Sport/Soziales; Monatsraster mit Wochentags-Kürzeln und Wochenend-Schattierung, scrollt im aktuellen Monat automatisch zur Heute-Spalte; eigene Dialoge im Frida-Look statt `prompt()`/`confirm()`; Desktop/iPad zentriert auf ~520 px.

**Bewusst zurückgestellt:** „Frida spricht" (TTS). Die deutschen System­stimmen klingen nicht nach warmer Begleiterin, und eine API-Stimme würde das Kernversprechen „nichts verlässt dein Gerät" brechen. Die Persona ist dafür weiterhin angelegt.

**Qualitäts-Basis**: Safe-Areas (Notch), 44-px-Touch-Targets, `prefers-reduced-motion`, Fokus-Styles, konsequentes Escaping aller nutzer- und importkontrollierten Ausgaben (auch in Attributen).

**Default-Habits (adaptiert aus der Vorlage, Stand V1.3):**
Ampel-Typ: Gefühle · Schlaf
Häkchen-Typ: Sport (grün) · Soziale Kontakte (grün) · Obst & Gemüse (grün) · Geweint (blau) · Overthinking (blau) · Streit (rot) · Alkohol (gelb) · Erkältung (gelb) · Intimität (pink, in der Vorlage „GV") · Periode (rot)

---

## 6. Datenmodell

Ein einziger localStorage-Key: `frida_v1`

```json
{
  "version": 1,
  "profile": {
    "name": "Lena",
    "onboarded": true,
    "createdAt": "2026-01-01T08:00:00.000Z",
    "lastExport": "2026-07-20T08:00:00.000Z"
  },
  "habits": [
    { "id": "gefuehle", "label": "Gefühle", "type": "scale", "color": "green", "order": 1, "active": true },
    { "id": "sport",    "label": "Sport",   "type": "check", "color": "green", "order": 4, "active": true }
  ],
  "entries": {
    "2026-07-29": { "gefuehle": "g", "schlaf": "y", "sport": true, "periode": true, "note": "Guter Tag." }
  },
  "reviews": {
    "2026-07": { "gefuehl": "g", "note": "Voller Monat, aber ein guter.", "createdAt": "2026-07-31T18:00:00.000Z" },
    "2026":    { "gefuehl": "g", "note": "Ein volles, gutes Jahr.", "createdAt": "2026-12-31T18:00:00.000Z" }
  },
  "settings": { "theme": "klassik", "pin": null }
}
```

Konventionen:
- Datums-Keys immer `YYYY-MM-DD`, **lokal** erzeugt (nie `toISOString()` fürs Datum – Zeitzonenfalle)
- Ampelwerte: `"g" | "y" | "r"`; Häkchen: `true` oder Key fehlt
- Nur gesetzte Werte werden gespeichert (schlanke Entries)
- `version` ist der Migrationsanker: `migrate()` zieht alte Stände hoch, neuere Stände werden beim Import mit klarer Meldung abgelehnt
- Das Backup ist der komplette State – Import ersetzt alles nach Rückfrage und läuft durch `sanitizeImport()` (Struktur prüfen, Felder normalisieren, Unbekanntes verwerfen); Export-Dateiname `frida-backup-YYYY-MM-DD.json`
- Ein beim Laden nicht parsebarer State wird nie stillschweigend überschrieben, sondern vorher unter `frida_v1_corrupt` weggesichert
- **Monatsreviews** (seit V1.2): Key `YYYY-MM` unter `reviews`, Felder `gefuehl` (`"g" | "y" | "r"`, optional), `note` (optional), `createdAt`. `profile.lastReviewPrompt` merkt sich den zuletzt erfragten Monat, damit pro Monat nur einmal gefragt wird – auch nach „Heute nicht". Beide Felder sind additiv (kein Schema-Bruch, alte Stände werden beim Laden nachgezogen).
- **Jahresreviews** (seit V2.0): gleicher Aufbau unter dem Key `YYYY` im selben `reviews`-Objekt; `profile.lastYearReviewPrompt` analog. Ältere App-Versionen verwerfen Jahres-Keys beim Import einfach (ihr Regex matcht nur `YYYY-MM`) – kein Bruch.
- **Settings** (seit V2.0, additiv): `settings.theme` (`"klassik" | "rose" | "nacht"`) und `settings.pin` (Hash-String oder `null`). Die PIN ist ein Sichtschutz, keine Verschlüsselung – die Daten liegen weiterhin lesbar im localStorage, und der Hash wandert mit ins Backup.
- Schema-Version bleibt **1**: alles Neue ist additiv, ältere Stände werden beim Laden nachgezogen, `sanitizeImport()` normalisiert alle neuen Felder mit Whitelists.

---

## 7. Architektur & Konventionen

- **Single File** (`index.html`), drei Blöcke: `<style>` (Tokens → Screens → Komponenten), Markup (Splash → Onboarding → 4 Screens → Tab-Bar), `<script>` (State → Utils → je Screen ein `render*()` → Backup → Onboarding → Start)
- Kein Framework, kein Build – bewusst, damit die Datei einzeln verschickt, gehostet und in Claude Code weiterentwickelt werden kann. `sw.js` und `manifest.webmanifest` sind die einzigen Begleitdateien (PWA); die App läuft auch ohne sie (z. B. per `file://`).
- Screens werden per `.active`-Klasse getauscht (`switchTab()`), jede Ansicht rendert vollständig neu aus dem State (einfach, robust, bei dieser Datenmenge schnell genug)
- Rotation der Swatches ist **deterministisch** aus `hash(datum + habitId)` – gleiche Zelle sieht immer gleich „gemalt" aus

**Technische Leitplanken (Lehren aus früheren Projekten, verbindlich):**

1. **Zeit & Datum:** Datums-Keys nur lokal bauen; Tageswechsel wird aktiv abgefangen (`visibilitychange`/`focus`/`pageshow`), weil Home-Screen-Apps tagelang im Speicher bleiben – sonst zeigt „Heute" gestern.
2. **Escaping:** Alles, was aus Nutzereingaben oder Importen stammt, läuft durch `esc()` – auch in HTML-Attributen (`aria-label`!), nicht nur im Textinhalt.
3. **Import ist feindliches Terrain:** JSON-Backups werden validiert und normalisiert, nie blind übernommen. Neuere Schema-Versionen werden abgelehnt statt geraten.
4. **Service Worker konservativ:** HTML immer network-first (Cache nur als Offline-Fallback), Assets cache-first mit Hintergrund-Refresh, Cache-Name trägt die Version, `activate` räumt alte Caches. So bleibt niemand für immer auf einer alten Version hängen.
5. **iOS-Export:** `<a download>` ist in Home-Screen-Web-Apps unzuverlässig – Export geht zuerst über das Teilen-Blatt (`navigator.share` mit Datei), Download nur als Fallback. Abbruch im Teilen-Blatt zählt nicht als Backup.
6. **Speicher:** `navigator.storage.persist()` wird angefordert; `localStorage`-Fehler (voller Speicher, Private Mode) erzeugen eine sichtbare Meldung statt stillem Datenverlust.

---

## 8. Design-System

Seit V2.0 gibt es drei Papier-Sets (Klassik, Rosé, Nachtpapier) als reine Token-Overrides über `html[data-theme]` – die Werte unten sind das Klassik-Set. Neue Farben immer als Token anlegen, nie hart in Komponenten schreiben, sonst bricht das Nachtpapier.

| Token | Wert | Rolle |
|---|---|---|
| `--paper` | `#F5EEDF` | Journalpapier (Vorgabe aus der Vorlage) |
| `--ink` | `#453C31` | Fineliner-Braun statt Schwarz |
| `--berry` | `#9B3B78` | UI-Akzent (Buttons, aktiver Tab) – feminin, bewusst kein Terracotta. Seit V2.1.1 kräftiger und Richtung Lila statt gedämpftem Altrosa (Rosé `#9E3A7C`, Nachtpapier `#CE7BB4`) |
| `--m-green/-red/-yellow/-blue/-pink` | s. Code | Die fünf Markerfarben |

- **Typo:** Display = `Noteworthy` (auf iOS vorinstalliert → echte Handschrift ohne Webfont, funktioniert offline; Fallback Bradley Hand/cursive). UI-Text = SF/System. Der Kontrast Handschrift ↔ System-UI ist gewollt.
- **Signatur-Element:** der Filzstift-Swatch – asymmetrischer Border-Radius, deterministische Mini-Rotation, SVG-`feTurbulence`-Filter für die raue Kante, „Aufmal"-Animation beim Setzen. Jede Markierung wirkt gemalt, nicht geklickt. Das App-Icon greift genau dieses Motiv auf (drei Marker auf Punktraster).
- **Papier:** dezentes Punktraster per `radial-gradient` – wie echtes Bullet-Journal-Papier.
- Habit-Labels als umrandete Pillen in Handschrift (direkt aus der Vorlage übernommen).
- **Abstände (seit V2.1.1):** Karten haben 16 px Innenabstand und 16 px zueinander – innen wie außen derselbe Wert. Eine Überschrift in der Karte (`.card > .eyebrow`) bringt ihre 10 px nach unten selbst mit; Inline-Abstände darunter entfallen deshalb. Rhythmus in 2er-Schritten ab 6 px, keine krummen Einzelwerte mehr.
- **Heute-Screen (seit V2.1.2):** Zwischen den Blöcken liegen 18 px (Token `--gap-today`), dafür sind Ampelzeilen, Chips (36 px hoch) und Notizfeld kompakter. Die Höhe des „Fertig“-Balkens (`--savebar-h`) gehört zum Scrollraum, damit nichts dauerhaft dahinter liegt. Monat und Jahr bleiben bei den Werten aus V2.1.1.
- **Statusleiste (seit V2.1.1):** Die Leiste hinter Uhr und Kamera färbt sich mit dem Papier. iOS liest `theme-color` und `apple-mobile-web-app-status-bar-style` **einmal beim Start**, deshalb setzt ein Inline-Skript ganz oben im `<head>` beide Metas aus dem gespeicherten Theme, bevor der erste Strich Farbe fällt. Nachtpapier läuft auf `black-translucent` (Seite reicht bis unter die Uhr, weiße Systemschrift, `#statusScrim` trägt die Fläche), helles Papier bleibt auf `default`. Der Streifen bezieht seine Höhe aus `env(safe-area-inset-top)` – liegt die Seite doch unter der Systemleiste, ist das Inset 0 und er verschwindet von selbst.
- **Stimme im Interface:** Frida spricht per Du und in der Ich-Form – Onboarding, Erinnerungen und Impulse sind von ihr formuliert, UI-Labels bleiben neutral („Backup sichern", „Tag festhalten").

---

## 9. Impulse-Engine

Regelbasiert, kein LLM, alles offline. Regeln und Texte liegen seit V1.1 in einer eigenen Datenstruktur (`IMPULSE_RULES`) – neue Impulse sind ein Eintrag, kein Code-Umbau. Max. 2 Karten pro Tag, Priorität = Reihenfolge:

| # | Bedingung | Impuls (Kurzfassung) |
|---|---|---|
| 1 | Gefühle heute rot **und** ≥ 3 rote in den letzten 5 Tagen | „Schwere Tage" – Ermutigung, mit einem vertrauten Menschen zu sprechen; Unterstützung holen ist Stärke |
| 2 | Gefühle heute rot (ohne Serie) | Sanfter Zuspruch, es leicht angehen |
| 3 | Geweint heute | „Tränen sind ein Ventil, kein Fehler" |
| 4 | Periode heute | Wärme, bequeme Kleidung, kürzere To-do-Liste |
| 5 | Erkältung heute | Tee, Schlaf, wenig Programm – Gesundwerden ist Tagesaufgabe genug *(neu in V1.1)* |
| 6 | Zyklus: erwarteter Periodenstart in ≤ 2 Tagen (bzw. überfällig) | „Dein Zyklus meldet sich" – Vorbote, extra nachsichtig sein *(neu in V2.0)* |
| 7 | Streit heute | „Nach dem Gewitter" – nicht heute lösen müssen, kleiner Schritt morgen *(neu in V2.0)* |
| 8 | Sport an 3 Tagen in Folge | Regenerations-Empfehlung |
| 9 | Schlaf ≥ 3× rot in 5 Tagen | 30 Minuten früher ins Bett |
| 10 | Overthinking ≥ 4×/Woche **und** soziale Kontakte ≤ 1× | „Schreib jemandem, den du magst" |
| 11 | Alkohol ≥ 3×/Woche | Neutraler Impuls für einen freien Abend |
| 12 | Winter (Dez–Feb) und Gefühle gelb | „Licht tanken" – mittags 10 Minuten raus *(neu in V2.0)* |
| 13 | Soziale Kontakte **und** Gefühle grün | „Menschen tun dir gut" – Muster festhalten *(neu in V2.0)* |
| 14 | Sonst: Gefühle grün | Positiver Anker – seit V2.0 mit vier Jahreszeiten-Varianten (`FALLBACK_SEASONS`) |

**Tonalität:** warm, per Du, in Fridas Ich-Stimme, nie belehrend, nie diagnostisch – auch keine Substanz-/Präparate-Empfehlungen (in V1.1 wurde z. B. „Magnesium" bewusst gestrichen). **Harte Grenze:** Frida ist kein Medizinprodukt und stellt keine Diagnosen – der Disclaimer steht im Mehr-Screen und nennt als niedrigschwellige Anlaufstelle die Telefonseelsorge (116 123). Bei anhaltend roten Tagen wird ausschließlich zum Gespräch mit vertrauten Menschen bzw. professioneller Unterstützung ermutigt, nie „therapiert".

---

## 10. Betrieb auf dem iPhone

**Empfohlener Weg (A):** Das Repo kostenlos hosten (GitHub Pages / Netlify, unauffällige URL genügt) → in Safari öffnen → Teilen → **„Zum Home-Bildschirm"**. Ergebnis: eigenes Icon, Vollbild ohne Browser-Chrome, und der Speicher bleibt dauerhaft erhalten – Home-Screen-Web-Apps sind von Safaris 7-Tage-Löschregel ausgenommen. Seit V1.1 startet die App dank Service Worker auch offline sauber.

**Weg B (rein lokal):** `index.html` in der Dateien-App ablegen und von dort öffnen. Läuft, aber iOS behandelt lokal geöffnete HTML-Dateien als Vorschau-Kontext – die Speicher-Persistenz ist dort **nicht garantiert**. Für den Dauerbetrieb Weg A nehmen.

**Warum der Backup-Rhythmus Pflicht ist:** Safari löscht Website-Speicher nach 7 Tagen ohne Besuch (Intelligent Tracking Prevention). Bei täglicher Nutzung + Home-Screen-Installation greift das nicht – aber der JSON-Export bleibt die Versicherung gegen Gerätewechsel, iOS-Updates und Datenverlust. Der 14-Tage-Banner ist deshalb fest eingebaut; die Empfehlung an Nutzerinnen lautet alle 14–21 Tage. Der Export läuft auf dem iPhone über das Teilen-Blatt („In Dateien sichern"), am Rechner als klassischer Download.

**Am Mac testen:** Doppelklick auf `index.html` – läuft in jedem Browser. (In der Claude-Artifact-Vorschau speichert localStorage nicht – das ist eine Einschränkung der Vorschau, nicht der App.)

---

## 11. Backlog

**V1.1 – Feinschliff: ✅ komplett umgesetzt** (PWA-Basis, Habits umbenennen/löschen/sortieren, Notiz-Verlauf, Haptik, In-App-Erinnerung; zusätzlich vorgezogen: Impulse-Texte in eigener Datenstruktur)

**V1.2 – Monatsreview: ✅ umgesetzt** – am letzten Kalendertag des Monats fragt Frida beim App-Start (bzw. beim Tageswechsel, wenn die App im Speicher bleibt) automatisch nach einem kurzen Monatsrückblick: Monats-Statistik, eine Ampel-Frage („Wie war dieser Monat insgesamt?") und eine optionale Notiz. Pro Monat nur eine Nachfrage, „Heute nicht" wird respektiert; das gespeicherte Review erscheint als Karte in der Monatsansicht und wandert mit ins Backup.

**V2.0 – Ausbau: ✅ umgesetzt (bis auf die Stimme)**
- ✅ Zyklus-Intelligenz (Schätzung + abgestimmter Impuls, mit Disclaimer)
- ✅ Korrelations-Karten („An Tagen mit Sport ist ‚Schlaf' häufiger grün – X % statt Y %")
- ✅ Themes (Klassik/Rosé/Nachtpapier) + optionale PIN-Sperre
- ✅ CSV-Export zusätzlich zu JSON
- ✅ Wochen-Rückblick als teilbares Bild (Canvas) – seit V2.2 auch für den Monat, alle drei als JPG
- ✅ Mehr Impulse + saisonale Varianten
- ✅ Jahresansicht für vergangene Jahre blätterbar
- Zusätzlich (war nicht im Backlog): Jahresreview + teilbares Jahresbild, „Vor einem Jahr"-Karte, Notiz-Suche, Monatsreview nachholen/bearbeiten, eigene Dialoge, Statistik aus aktiven Themen, Wochentage im Raster, Desktop-Zentrierung
- ⏸ **Frida spricht** (TTS/API-Voice): bewusst zurückgestellt – Systemstimmen tragen die Persona nicht, eine API-Stimme bräche das Lokal-Versprechen

**V3 – Ideen (offen)**
- „Frida spricht", falls lokale Stimmen gut genug werden
- Zyklus-Phasen feiner (Impulse je Phase statt nur Vorbote)
- Korrelation mit Zeitversatz (Sport heute → Schlaf morgen)

**Bewusst NICHT geplant:** Streaks, Punkte, Level, Cloud-Sync, Accounts, Werbung.

---

## 12. Startprompt für Claude Code

> Im Repo liegt `index.html` – eine lokale Habit-/Mood-Tracker-App („Frida") als Single-File-HTML, plus dieses Konzeptdokument. Lies zuerst das Dokument, insbesondere Datenmodell (Abschnitt 6), Architektur inkl. technischer Leitplanken (7) und Design-System (8). Halte dich strikt an: Single File, kein Framework, localStorage-Key `frida_v1` mit `version`-Feld (Migrationen schreiben statt Schema brechen), deterministische Swatch-Rotation, konsequentes Escaping, Fridas Ich-Stimme in Onboarding und Impulsen, Tonalität warm und nie diagnostisch. V2.0 ist umgesetzt – offen sind die V3-Ideen aus Abschnitt 11 (u. a. die zurückgestellte Stimme). Teste jede Änderung im iPhone-Viewport (390×844).
