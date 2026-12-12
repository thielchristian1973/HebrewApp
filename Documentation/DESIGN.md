# DESIGN – Leitlinie für die Gestaltung

> **Design-Umsetzung: offen** (seit 12.12.2026) – im nächsten Projekt-Chat zuerst, auf eigenem Zweig, in dieser Reihenfolge: (1) **Design-Katalog** als versteckte Debug-Ansicht (alle Farben, Schriftstufen, Abstände, Radien, Knöpfe, Listenzeilen, Leer-/Lade-/Fehlerzustände auf einer Seite); (2) **Bildschirmfoto-Tests** der Kernansichten (Hell/Dunkel, zwei Größen; Referenzbilder im Repo, Abweichung = Test rot); (3) **Konsistenz-Aufräumen** nach diesem Dokument – Ziel: `.swiftlint-design-baseline.json` leer (Design-Lint-Regeln aus `~/.claude/swiftlint-design.yml`); (4) die freigegebenen **Signature-Momente**. Danach diese Zeile auf „Design-Umsetzung: erledigt (Datum)“ setzen.

Ergänzt `DESIGN_SYSTEM.md` (hat Vorrang bei Widerspruch). Hier steht nur, was dort fehlt oder präzisiert werden muss. Stand: 12.12.2026. Mobbin-Recherche war nicht möglich (Bezahlplan erforderlich), die Referenzen unten sind eigene Kenntnis, nicht geprüft.

## 1. Zweck und Charakter
Lern-App für erwachsene Anfänger (modernes Hebräisch, deutsche Oberfläche). Charakter: ruhig, erwachsen, typografisch hochwertig, wenig Dekoration. Die Schrift ist die Hauptsache, die Oberfläche tritt zurück. Das eine Maskottchen (Wiedehopf) ist erlaubt, aber ein sparsamer Akzent, kein Dauerbegleiter.

## 2. Verhältnis zu DESIGN_SYSTEM.md
Übernommen unverändert: Paletten Hell/Dunkel, Spacing 4/8/12/16/24/32, Karten-Radius 16, 44-pt-Ziele, semantische Textstile, `HebrewText`, Screen-Beschreibungen, Accessibility. Nicht wiederholt.

**Abweichungen Code gegenüber Dokument (Stichprobe, nicht vollständig):**
- `ColorTokens.swift` stimmt mit den Hex-Werten des Dokuments überein. Die Tokens `background/surface/primary/…` kommen aus dem Asset-Katalog (`AppBackground` usw.); ob dessen Werte gleich sind, ist nicht geprüft.
- `SharedUI/CardView.swift`: zwei Schatten (Radius 1 und 12, y 8) – das Dokument kennt keine Schatten. Siehe Abschnitt 5.
- `SharedUI/TactileButtonStyle.swift`: `.thinMaterial` und Radius 8 (`card / 2`); Dokument nennt nur Radius 16 für Karten, nichts zu Buttons.
- Radien außerhalb des Tokens `CornerRadius.card`: `Spacing.xs` (8), `Spacing.sm` (12), `Spacing.xxs` (4) in `TodayView` und `LearnListView`. Spacing-Werte werden als Radien missbraucht; Radius-Skala fehlt als Token.
- Typografie: `AppFont` nutzt nur System-Textstile; hebräisch `title2/title3` ohne eigene Hebräisch-Stufen (siehe 4). Kontrast-Prüfung WCAG AA ist laut Code-Kommentar noch offen.
- Kein Gradient, keine Emojis im Swift-Code gefunden.

## 3. Grundsätze
**Natives Grundgerüst (Apple-Standard, nicht neu erfinden):** `NavigationStack`/`TabView`, `List`/`Form` für Listen und Einstellungen, `Menu`, `confirmationDialog`, `Sheet` mit Detents, Systemtastatur und Textfelder, SF Symbols, Systemhaptik, Dynamic Type, VoiceOver, Reduce Motion. Eigene Controls nur, wenn das Native nachweislich nicht reicht.

**Eigene Handschrift (nur an wenigen Stellen):**
1. Die hebräische Antwort- und Vokabelfläche (große, großzügig gesetzte Schrift mit Niqqud-Raum).
2. Eine Akzentfarbe (Primärblau) für die eine Hauptaktion je Screen.
3. Das Wiedehopf-Maskottchen an klar begrenzten Stellen (Leer-/Erfolgszustand, Onboarding).

Alles andere sieht aus wie eine gut gemachte Apple-App.

## 4. Ergänzende Tokens und Regeln (nur Lücken)
- **Akzentfarbe:** genau eine, `primary`. `#C97A3B` bleibt dekorativ am Maskottchen, nie für Text, Buttons, Status oder Fortschritt.
- **Hell/Dunkel:** beide Modi gleichrangig geprüft; Dunkel nicht durch Invertieren, sondern mit den definierten Tokens. Reine Schwarz-/Weißflächen vermeiden.
- **Typo-Stufen Deutsch:** Titel `largeTitle/title2`, Abschnitt `headline`, Text `body`, Hinweis `footnote`. Keine festen Punktgrößen.
- **Typo-Stufen Hebräisch (neu, fehlt):** `hebrewDisplay` (Wort/Prompt, ca. `largeTitle` skaliert), `hebrewBody` (Satz, `title3`), `hebrewInline` (im deutschen Text, `body`). Hebräisch immer eine Stufe größer als umgebendes Deutsch (Hebräisch wirkt bei gleicher Größe kleiner). Zeilenabstand mindestens +6 pt für Niqqud; Systemfont (SF Hebrew) beibehalten, bis ein Niqqud-Test eine Alternative nötig macht. Hebräisch nie fett-kursiv simulieren.
- **Raster:** 4/8-pt; Seitenrand 16 (iPhone), 24 (iPad, Lesebreite max. ca. 640 pt zentriert). Radius-Skala als Token ergänzen: 8 (Chips, kleine Flächen), 16 (Karten), voll (Kapseln nur für Aufnahme-Knopf).
- **Richtung:** Navigation und deutscher Text LTR; hebräische Blöcke RTL. Layout-Spiegelung nur innerhalb hebräischer Inhaltsflächen, nie für Tab-Leiste oder Zurück-Geste.
- **Leerzustand:** ein Satz, ein Symbol oder das Maskottchen, eine Aktion. Kein Erklärtext.
- **Ladezustand:** nativer `ProgressView`; bei Inhalten Skelett nur, wenn Laden >0,5 s. Kein Spinner für lokale, sofortige Daten.
- **Fehlerzustand:** Text plus SF Symbol, nie nur Farbe; konkret benennen, was der Nutzer tun kann (z. B. Mikrofon-Zugriff in den Einstellungen). Kernflows bleiben bei Mikrofonablehnung, fehlenden Modellen und Flugmodus benutzbar.
- **Sprechen:** Transkript wird als „Erkanntes“ beschriftet, nie als Bewertung. Keine Prozentzahl, keine Sterne, keine Ampel für Aussprache (CLAUDE.md).
- **Bewegung:** kurz (0,2–0,35 s), `easeInOut`/Federn des Systems; alles mit Reduce-Motion-Alternative.

## 5. Verbotsliste (KI-Look)
Nicht verwenden:
- Verläufe (Flächen, Buttons, Hintergründe, Text)
- Emojis als Icons (nur SF Symbols oder eigene Vektor-Symbole)
- Karte in Karte; Karten nur, wo Inhalte wirklich gruppiert sind (sonst `List`/Abschnitte)
- Schatten und große Rundungen überall (Schatten höchstens auf schwebenden Elementen, `CardView`-Doppelschatten reduzieren)
- bunte Icon-Kacheln (farbige Quadrate hinter Symbolen)
- alles zentriert (Lesetext linksbündig, Hebräisch rechtsbündig)
- „Willkommen bei …“-Floskeln und Marketing-Überschriften
- erklärende Textblöcke über Funktionen
- Chip-Flut (mehr als ca. 3 Chips je Ansicht)
- Glitzer-/Konfetti-Animationen, Pulsieren, Dauer-Wackeln
- mehrere Akzentfarben, Regenbogen-Fortschritt
- Streak-Drohungen, Leaderboards (bereits in DESIGN_SYSTEM.md)

## 6. Signature-Momente – FREIGEGEBEN (12.12.2026, Umsetzung erst auf Auftrag im Projekt-Chat)
1. **Heute: ein Wort des Tages in großer Schrift.** Das aktuelle Lernziel als einzelnes hebräisches Wort mit Niqqud, sehr groß, viel Weißraum, darunter eine Zeile Deutsch und die eine Aktion „Weiterlernen“. Wirkt wie ein gedrucktes Titelblatt, nicht wie ein Dashboard. Aufwand: klein (1 Ansicht, `HebrewText` wiederverwenden).
2. **Übung: Antwortfläche wie Schreibpapier.** Die Antwort entsteht zeilenweise auf einer ruhigen Fläche mit feiner Grundlinie; richtige Buchstaben setzen sich mit kurzer, ruhiger Überblendung (nur ohne Reduce Motion), Fehler werden durch Unterstreichen plus Symbol gezeigt. Kein Layoutsprung. Aufwand: mittel (eigene Antwortkomponente, Tests für RTL/Cursor).
3. **Fortschritt: Schriftband statt Balken.** Gelernte Buchstaben und Wörter erscheinen als wachsender Text im Band; ungemessene Bereiche bleiben als hell gerasterte Lücken („nicht bewertet“). Ehrlich, unterscheidet sich klar von Prozentringen. Aufwand: mittel bis hoch (Datenabbildung aus Evidenz, Barrierefreiheit der Lückendarstellung).

## 7. Referenzen
- `Documentation/DESIGN_SYSTEM.md` (maßgeblich), `DECISIONS.md` (Rebranding 21.09.2026), `SPEECH_SPEC.md`.
- Apple Human Interface Guidelines: Typography, Right to left, Accessibility, Motion.
- Eigene Kenntnis (ungeprüft, keine Screens verglichen): Zurückhaltung und Typografie bei Apple-eigenen Apps (Bücher, Notizen), Ruhe bei Meditations-/Lese-Apps; als Gegenbeispiel die laute Belohnungsästhetik großer Sprach-Apps.
- Mobbin: nicht nutzbar (Bezahlplan); Referenzrecherche bei Bedarf nachholen.
