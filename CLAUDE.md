# Boxtimer

Rundentimer fürs Boxen als Web-App für den iPhone-Home-Bildschirm. Der Besitzer nutzt sie selbst im Sparring und zeigt sie Freunden. Er schreibt Deutsch und ist kein Entwickler: kurze, einfache Antworten, Schritt-für-Schritt-Anleitungen, keine Fachbegriffe.

## Wo was liegt

- Live: https://mikailsrka.github.io/boxtimer/ (GitHub Pages, Branch `gh-pages`)
- Die ganze App steckt in `index.html` (HTML, CSS, JS in einer Datei, deutsche Oberfläche).
- `sw.js`: Service Worker, Netz zuerst, sonst Cache. Bei jeder Änderung den Cache-Namen `boxtimer-vN` hochzählen.
- `manifest.webmanifest`, `icon-*.png`: Home-Bildschirm. `icon-180-<farbe>.png` gibt es je Farbthema.
- `SOUNDS.md`: Herkunft und Lizenz von Glocke und Klöppel.

## Veröffentlichen

Nach jeder Änderung beide Branches pushen, sonst ändert sich live nichts:

    git push origin main && git push origin main:gh-pages

Pages braucht danach ein bis zwei Minuten. Auf dem iPhone kommt die neue Version, wenn man die App schließt und mit Internet neu öffnet (manchmal zweimal).

## Was die App kann

- Runden, Rundenzeit, Pause, Vorbereitung, Vorwarnung; Vorlagen Sparring und Sandsack plus „Mein Training“
- Echte Glocke (1× Start, 3× Ende) und Holzklöppel als eingebettete MP3 (Base64 in `SND`), Ticks in den letzten 3 Sekunden jeder Phase
- Keine Sprachansage für Runde, Pause und Ende (`S.voice` fest aus, Schalter ausgeblendet). Rundenaufgaben als Text; Kombi-Ansagen (standardmäßig aus) sprechen noch über `speechSynthesis`
- Beim Laufen steht unter dem Ring „Noch 22:58 gesamt“ (nur wenn Rundenaufgaben aus sind); der große Knopf heißt dann „Anhalten“
- Begrüßung beim ersten Öffnen: Name, Alter, Gewicht, Größe, Geschlecht, Farbe
- Kalorien: Grundumsatz nach Mifflin-St Jeor × MET (Sparring 6,0/7,8/10,5; Sandsack 4,5/5,5/7,5; Pause 2,0) × Zeit
- Auswertung pro Tag (kcal heute, Runden heute, Trainings der Woche, Tage in Folge) und Wochendiagramm
- 9 Farbthemen; bei Rot/Orange/Gelb weichen Pausen- und Vorwarnfarbe aus (`THEMES`)
- Farbe und Profil stehen im URL-Hash (`#farbe.alter.kg.cm.geschlecht.name`), damit ein neu angelegtes Home-Bildschirm-Symbol sie übernimmt
- Speicherung nur lokal: `boxtimer.settings.v1`, `boxtimer.log.v1`

## Entscheidungen des Besitzers

- Keine Werbung, kein Abo, keine Anmeldung.
- Nur Sparring und Sandsack. Profi, Amateur, Tabata und „Kampf“ wurden bewusst entfernt.
- Härte heißt einheitlich Locker, Mittel, Hart, ohne Zusatztexte.
- Keine Ansage vor dem Start („Mach dich bereit“ wurde entfernt).
- Texte kurz halten; nie ein einzelnes Wort in der letzten Zeile (überall `text-wrap: balance`).
- Farbpunkte immer in einer Reihe.
- Fußzeile „Powered by Mikail“.
- Lieber Geräusche als viel Gerede.
- **15.12.2026, Feinschliff:** Tastensperre (`S.lock`, aus als Vorgabe): im laufenden Training reagieren Anhalten, Stopp und Überspringen erst nach 0,6 s Halten. Ein einzelner Holzschlag kündigt das Pausenende an (bei Vorwarnzeit vor Schluss, nur wenn die Pause mindestens doppelt so lang ist). Vorlagen Amateur, Profi, Tabata.
- **15.12.2026, Sprache:** Die App ist auf Deutsch und Englisch umschaltbar (Einstellungen → Sprache, `S.lang`, Vorgabe nach Gerätesprache). Deutsch ist die Quelle: Jeder sichtbare Text bekommt einen Eintrag in `EN`; Texte aus dem Code laufen durch `t("deutscher Text")`, feste Texte der Seite übersetzt `applyLang()`. Neuer Text ohne `EN`-Eintrag bleibt im Englischen deutsch, also immer beide pflegen.
- **15.12.2026, Rundenansage:** Nach der Startglocke sagt eine echte Stimme kurz und leise „Round one“ … „Round thirty“, in der letzten Runde „Final round“ (`callRound()`, Clips in `voice.json`, ElevenLabs-Stimme Brian, vom Besitzer aus vier Hörproben gewählt). Schalter „Rundenansage“ (`S.call`). Immer Englisch, auch bei deutscher Oberfläche. Nie `speechSynthesis` als Ersatz. Keine Ansage für Pause oder Ende.
- **15.12.2026, gilt vor dem Eintrag darunter:** Letzte 3 Sekunden jeder Phase wieder der ursprüngliche kurze Tick (Rechteck 1900→1100 Hz, 60 ms, `beep()`), den fand der Besitzer am besten. Das ist der einzige erzeugte Ton und ausdrücklich gewollt. Holzschlag nur noch als Vorwarnung, Glocke unverändert (gekürzt). Unter dem Ring steht beim Laufen, was als Nächstes kommt („Danach 1:00 Pause“, „Gleich Runde 3 von 6“, „Endspurt“, „Letzte Runde“), nicht mehr die Gesamtzeit.
- **Endstand Töne, 14.12.2026 abends, am iPhone gehört und so bestellt (gilt vor allem anderen):** Glocke-Aufnahme 1× Start und 3× Ende, aber gekürzt (`BELL_HOLD` 0,7 s, still nach `BELL_END` 1,7 s), weil sie ihm zu lang nachklang. Letzte 3 Sekunden jeder Phase: ein Holzschlag pro Sekunde (`hit()`, Hörprobe Nr. 4). Vorwarnung vor Rundenende: dreimal derselbe Holzschlag. Alle Schläge exakt gleich (gleicher Ausschnitt, gleiche Hüllkurve, Audio-Uhr). Kein künstlich erzeugter Ton.
- (überholt) **Gilt, ersetzt alle Ton-Einträge vom 14.12.2026 darunter:** Der Besitzer hat die Fassung aus der Claude-Vorschau gehört und gewählt. Töne exakt so lassen: Glocke-Aufnahme 1× Start und 3× Ende, Klöppel-Aufnahme (drei Schläge) als Vorwarnung nur vor Rundenende, kurzer trockener Tick (Rechteck 1900→1100 Hz, 60 ms) in den letzten 3 Sekunden jeder Phase. Für Glocke und Klöppel gibt es keinen künstlichen Ersatzton (die klangen am Handy schlecht, falls die Aufnahmen nicht luden). Holzschlag- und Glocken-Ding-Varianten sind verworfen.
- 14.12.2026: Kein künstlich erzeugter Ton mehr in der App (keine Oszillatoren, kein Ersatz-Piep). Nur die zwei Aufnahmen Glocke und Klöppel. Nie wieder einen synthetischen Ersatzton einbauen, der Besitzer hört jedes Piepsen.
- 14.12.2026, gilt statt des Glocken-Dings: Das Signal der letzten 3 Sekunden ist ein einzelner Holzschlag (erster Schlag der Klöppel-Aufnahme, `beep()`). Vom Besitzer aus sechs Hörproben gewählt. Neue Töne immer erst als Hörprobe schicken, er wählt aus.
- 14.12.2026: Ton-System, jeder Ton hat genau eine Bedeutung: Glocke 1× = Runde läuft, Glocke 3× = Runde vorbei, Klöppel = Vorwarnung vor Runden- und Pausenende (in der Pause nur ab Vorwarnung + 10 s Länge), Ding×3 = die letzten 3 Sekunden jeder Phase. Keine weiteren Töne dazuerfinden.
- 14.12.2026: Das Signal der letzten 3 Sekunden ist ein kurzer, abgedämpfter Anschlag der echten Glocke (`beep()`), kein synthetischer Piep (klang ihm „wie Star Wars“). Glocke zum Start und Ende findet er gut, nicht anfassen.
- Ton trotz Stummschalter: `unmute()` lässt ab dem ersten Tipper eine unhörbare Stille als normales Audio-Element in Schleife laufen (bekannter iOS-Kniff), zusätzlich `audioSession.type="playback"`. Unter „Glocke und Signale“ zeigt `#snd-state`, ob die Töne bereit sind.
- Ton am iPhone: `audio()` weckt den Ton bei jedem Zustand außer `running` (iOS setzt `interrupted` nach Hintergrund/Sperre), dazu bei jedem Tipper und bei Rückkehr in die App.
- 14.12.2026: Gar keine Sprachansage mehr, wie ein echter Gym-Timer: Ticks in den letzten 3 Sekunden, Glocke zum Start (1×) und Ende (3×), Klöppel als Vorwarnung. Mehrere ElevenLabs-Stimmen (deutsch, Ringsprecher, Arcade-Stil „Round one, Fight“) wurden probiert und verworfen. Kein geschützter Spiel-Sound.

## Offen

- ElevenLabs ist eingerichtet, falls doch wieder eine Stimme gewünscht wird: Schlüssel im macOS-Schlüsselbund unter `brain-elevenlabs` (nie in Chat oder Repository). Aktuell bewusst nicht genutzt.
- Am echten iPhone ist noch nichts von Claude geprüft: Töne, Sprachansage, farbiges Symbol.
- Glocke und Klöppel stammen aus dem MIT-lizenzierten Projekt BoxingClock ohne Herkunftsangabe der Aufnahmen. Vor einer Veröffentlichung im App Store gegen eindeutig lizenzierte Töne tauschen.
- Idee für später: echte iPhone-App (Xcode, Apple-Entwicklerkonto), einmaliger Preis statt Abo.

## Testen

Mit Playwright im Handyformat prüfen, vor dem Pushen. Beim Testen zuerst die Begrüßung ausfüllen (`#w-name`, `#w-go`), sonst verdeckt sie alles. Die Seite scrollt über `window`, nicht über `body`.
