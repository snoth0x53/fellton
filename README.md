# Fellton
 
Ein kleiner, eigenständiger Web-Rechner zum Stimmen von Schlagzeugfellen. Kein
Build-Step, kein Backend – läuft komplett im Browser, auch offline.
 
🔗 **Live:** https://snoth0x53.github.io/fellton/
 
📱 **iOS-App:** [Fellton im App Store](https://apps.apple.com/de/app/id6813836659)
 
> **Status:** Fellton für den Browser war ein Projekt, um mich mit dem Thema Fell-Stimmung auseinanderzusetzen. Die Erfahrungen daraus sind in die iOS-App eingeflossen und dort verbessert worden. Der Browser-Rechner wird vorerst nicht weiterentwickelt.
 
> **Lizenz:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.de) — Nutzung und Weitergabe erlaubt, auch mit Änderungen, Namensnennung erforderlich. Kommerzielle Nutzung nicht gestattet.
 
📖 **[Benutzeranleitung](ANLEITUNG.md)**
 
## Was das Tool macht
 
- Grundton (Note + Oktave) und Resonance-Modus pro Trommel einstellen, daraus werden
  die Ziel-Lug-Frequenzen für Schlag- und Resonanzfell berechnet
- **Snare-Formel:** eigener, intervallbasierter Rechenweg (Quinte/Quarte/Terz/Unisono),
  getrennt von der Resonance-Modus-Logik für Toms und Bassdrum
- **Profi-Durchschnitt:** zusätzlicher Modus je Trommelart, basierend auf einer eigenen
  Auswertung realer Artist-Tunings
- **Kalibrierfunktion:** eigene Messwerte ersetzen die Standardkoeffizienten
- **Kreuz-Stimmreihenfolge:** der Lug-Kreis zeigt die empfohlene Reihenfolge
- **Mikrofon-Messung:** "🎤 Messen" pro Trommel, FFT-Spektralanalyse, mit Filter für
  den Hochtonbereich
- Ton-Vorschau, Set-Name und Druck/PDF-Export
 
## Formel-Grundlage
 
Die Multiplikatoren stammen aus dem
[Overtone Labs Tune-Bot Tuning Guide](https://tune-bot.com/tunebottuningguide.pdf)
(2012):
 
- **Maximum Resonance** (Unisono): Lug-Frequenz beider Felle = Grundton × 1,75
- **High Resonance:** höheres Fell × 1,85, tieferes Fell × 1,5
- **Medium Resonance:** × 2,0 / × 1,4
- **Low Resonance:** × 2,3 / × 1,2
 
Für **Snares** gilt ein eigener Ansatz (nicht die Modi oben): Schlagfell ≈
Grundton × 1,4, Resofell = Schlagfell × musikalisches Intervall (Standard: Quinte ×1,5).
 
Mit der Kalibrierfunktion wird der Koeffizient `a = Lug ÷ Fundamental` aus deinen
eigenen Messwerten berechnet (beide Felle dafür unisono stimmen) und für genau diese
Trommel verwendet.
 
## Profi-Durchschnitt
 
Eigene Auswertung von über 90 auf [tune-bot.com/artists](https://tune-bot.com/artists/)
veröffentlichten Tunings professioneller Drummer. Kernergebnisse:
 
- **Snare (n=22):** Der Standard (Quinte, Verhältnis 1,5) liegt über dem realen
  Durchschnitt (≈1,29) – die meisten Profis stimmen enger.
- **Tom (n=60):** Der "High"-Modus passt gut zur Praxis (berechnet 1,233, beobachtet 1,20).
- **Bassdrum (n=14):** Real liegt das Schlagfell bei ≈1,62 × Grundton, deutlich
  straffer als im Guide-Beispiel (1,0).
 
Rohdaten und Berechnungen:
[`data/tune-bot-artist-tunings-analyse.csv`](data/tune-bot-artist-tunings-analyse.csv)
und
[`data/tune-bot-analyse-zusammenfassung.csv`](data/tune-bot-analyse-zusammenfassung.csv).
 
## Mikrofon-Messung
 
Jeder Anschlag wird per FFT analysiert: Peaks werden nach Lautstärke gefiltert, nach
Frequenznähe gruppiert und per Parabel-Interpolation auf unter 1 Hz verfeinert. Ein
Score-Algorithmus wählt aus den Gruppen den wahrscheinlichsten Lug-Ton, auch wenn
Obermoden lauter sind. Das ist eine praktische Heuristik, keine akustische Messung.
 
Plausible Bereiche je Trommelart: Bassdrum 30–160 Hz, Toms 50–350 Hz, Snare 90–600 Hz.
Oberhalb von etwa 300 Hz werden Messungen ungenauer (auch bei Hardware-Stimmgeräten),
dafür gibt es den zuschaltbaren **Filter** (±2 Halbtöne um den letzten Messwert).
Die Mikrofon-Hardware bleibt der limitierende Faktor: ein externes Mikrofon nah am Fell
ist zuverlässiger als das eingebaute aus größerer Distanz.
 
Bedienung und Tipps stehen in der [Anleitung](ANLEITUNG.md).
 
## Mikrofon-Test-Tool
 
[`mic-test.html`](https://snoth0x53.github.io/fellton/mic-test.html) ist ein
eigenständiges Diagnose-Werkzeug zum Prüfen eines Mikrofon-Setups: Live-Wellenform,
Spektrum, Pegel-Meter, Anschlag-Log, ein Sound Score (0–100) und CSV-Export. Die
Peak-Suche entspricht der des Rechners, die Wahl der Lug-Frequenz ist einfacher, die
Werte können deshalb leicht abweichen.
 
Mikrofonzugriff funktioniert nur in einem echten Browser-Tab über HTTPS oder `localhost`.
 
## Technik
 
Einzelne `index.html`-Datei: React + ReactDOM und Tailwind CSS liegen als lokale
Kopien im Ordner `lib/`, der App-Code ist vorab zu reinem JavaScript kompiliert (kein
Live-Babel im Browser). Kein npm, kein Build-Schritt beim Deployen, direkt als
statische Seite über GitHub Pages hostbar. Die Bibliotheken liegen bewusst lokal statt
per CDN, damit die App auch ohne Internet läuft – praktisch im Proberaum.
 
## Nutzung lokal
 
`index.html` lässt sich direkt im Browser öffnen. Für die Mikrofon-Messung braucht es
einen sicheren Kontext:
 
    cd ~/Documents/fellton
    python3 -m http.server 8000
 
Dann im Browser `http://localhost:8000` öffnen.
 
## Haftungsausschluss
 
Alle berechneten Frequenzen sind Richtwerte. Kesselmaterial, Felltyp, -dicke und
Bauart beeinflussen das tatsächliche Klangergebnis. Kein Ersatz für eigenes
Stimmen nach Gehör.
 