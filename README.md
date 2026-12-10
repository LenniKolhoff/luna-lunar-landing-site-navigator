# L.U.N.A. – Lunar Landing Site Navigator

Webwerkzeug, das für jeden Punkt des Mondes und jedes Datum von 2027 bis 2066 zeigt, ob Sonne und Erde über dem
echten Geländehorizont stehen. Entstanden in zwei Tagen bei der NASA Space Apps Challenge 2026.

| | |
|---|---|
| **Anlass** | NASA Space Apps Challenge 2026, Local Event Berlin, 14.–15.11.2026, Challenge „Lunar Landing Site Navigator" |
| **Team** | TerraBits, vier Personen |
| **Live** | https://luna.terrabits.space |
| **Technik** | JavaScript (ES-Module), three.js r169, Python für Server und Datenaufbereitung |
| **Status** | abgeschlossen, Stand der Abgabe vom 15.11.2026. Ergebnis der Jurybewertung: nicht bekannt |
| **Lizenz** | MIT |

## Das Problem

Ein Lander am Mondsüdpol braucht Sonnenlicht für Strom und Sichtverbindung zur Erde für direkten Funk. Beides hängt
vom Gelände rund um den Landeplatz ab und ändert sich mit dem Datum. Verschiebt sich ein Start um Wochen, kann
derselbe Platz monatelang im Schatten liegen.

## Geprüft und nicht geprüft

| Prüfung | Ergebnis |
|---|---|
| Himmel gegen JPL-Horizons-Beobachtertabellen, 18 Vergleichspunkte | größte Abweichung 0,0054° (Ziel 0,1°) |
| Umrechnung MOON_ME nach MOON_PA, 20.000 Punkte | RMS 5,7 m mit Umrechnung, 91 m ohne |
| Horizont aus LDEM64 gegen 5-m-Profil, Connecting Ridge | mittlere Abweichung 0,32°, größte 1,6° |

**Nicht geprüft:** der Vergleich der berechneten Schatten mit datierten LROC-Aufnahmen oder QuickMap. Geprüft ist
der Himmel gegen Horizons und die Rechnung gegen sich selbst. Ergebnisse sind Punktwerte: Auf einem Polgrat ändern
wenige hundert Meter die Antwort. Die Seite nennt deshalb bei jeder Zahl, auf welchem Gelände sie beruht.

## Was das Werkzeug kann

- **Systemansicht:** der Mond als Reliefmodell aus NASA-LOLA-Höhendaten, Sonne und Erde an ihren Positionen laut
  NASA JPL Horizons. Ein Klick markiert einen Punkt.
- **Infokarte je Punkt:** Höhe von Sonne und Erde über dem Geländehorizont, sichtbarer Anteil der Scheibe, Zeit bis
  zum nächsten Auf- oder Untergang, längste Dunkelheit und längster Funkausfall im gewählten Zeitraum.
- **Grenzwerte als Fläche:** „höchstens x Stunden Dunkelheit" und „höchstens y Stunden ohne Erdsicht" markieren den
  Teil des Mondes, der beide Bedingungen erfüllt.
- **Geländeansicht:** 200 × 200 km um den Punkt in echten Proportionen, mit Schattenwurf und Karten für mittleres
  Sonnenlicht und Erdsicht.
- **Vergleich und Verzug:** mehrere Punkte nebeneinander, dazu die Frage, wie viele Tage Startverzug ein Platz
  aushält.
- **Geführte Demo und Tutorial:** 24 Schritte am Beispiel einer Landung am 07.11.2027. Nach 90 Tagen Verzug liegt
  derselbe Platz 4.273 Stunden ohne Sonne.

## Wie es rechnet

1. **Ein Bezugssystem.** Alles liegt in MOON_ME. Das globale LOLA-Raster liegt in MOON_PA und wird über die
   Rotation des NAIF-Kernels umgerechnet (bis zu 875 m am Boden).
2. **Himmel.** Stündliche Positionen von Sonne und Erde aus JPL Horizons (DE441), 350.641 Stundenwerte von 2027 bis
   2066, dazwischen linear interpoliert.
3. **Horizont.** 360 Werte je Punkt, einer pro Grad Azimut, aus Strahlen entlang von Großkreisen mit exakter
   Kugelgeometrie. Datengrundlage in dieser Reihenfolge: 5-m-Profil, LDEM64-Block (474 m), globales Raster, Kugel.
4. **Sichtbarkeit.** Anteil der Sonnen- oder Erdscheibe über der Horizontlinie. Ab 50 % gilt der Körper als
   sichtbar.

Die Rechnung in `core/` kommt ohne Seite und ohne three.js aus und läuft im Browser wie in Node.

## Mein Beitrag

45 der 63 Commits auf `main` stammen von mir (Stand 16.11.2026). Inhaltlich:

- die integrierte Seite: Systemansicht, Infokarten, Zeitleiste, Vergleichstabelle, Flächenfilter mit Web-Workern
- die Rechenmodule in `core/` und die Datendateien
- Geländeansicht, geführte Demo und Tutorial
- Dokumentation und das Zusammenführen der Teamzweige

Der erste 3D-Viewer und das erste Backend stammen von einem Teamkollegen und sind in `tools/` und `view/`
aufgegangen. Die Projektseite führt meine Rolle als „Product Vision & UX/UI". Das war die Aufteilung zu Beginn;
die Umsetzung der integrierten Seite kam am Wochenende dazu und ist in der Git-Historie nachzulesen.

**Einsatz von KI:** Die Seite ist mit Claude Code (Anthropic) entwickelt. Fast alle meine Commits nennen Claude als
Mitautor. So sind in rund 24 Stunden etwa 8.800 Zeilen in 51 Dateien entstanden; diesen Umfang habe ich nicht Zeile
für Zeile gelesen. Mein Teil waren Produktidee, Aufbau, die Entscheidungen zur Methode und die Prüfungen in der
Tabelle oben: Sie sind das, was an diesem Projekt nachweislich verifiziert ist.

**Einordnung:** ein Webprojekt ohne Bezug zu Embedded-Systemen. Es beantwortet eine Planungsfrage, nämlich wie
viel Startverzug ein Landeplatz aushält. Ich zeige es als Beispiel dafür, wie ich ein Rechenergebnis gegen
Referenzdaten prüfe und seine Grenzen benenne.

## Starten

Die Seite lädt Datendateien und lässt sich deshalb nicht per Doppelklick öffnen.

```bash
python tools/serve.py --open      # öffnet http://127.0.0.1:8080/
```

Unter Windows genügt ein Doppelklick auf `start.bat` (Python 3.10 oder neuer). Gelände in voller Auflösung für
beliebige Punkte braucht zusätzlich `numpy`, `rasterio` und das globale LOLA-Raster (715 MB, nicht im Repository).

## Aufbau

| Pfad | Inhalt |
|---|---|
| `core/` | Rechnung: Bezugssysteme, Himmel, Gelände, Sichtbarkeit |
| `view/` | three.js-Szenen: Mond und Geländeansicht |
| `index.html`, `landing*.js` | die Seite mit Karten, Suche, Zeitleiste, Demo und Tutorial |
| `tools/` | Python: lokaler Server und Aufbereitung der Daten |
| `docs/` | Projektdokumentation mit Methode, Quellen und Grenzen |

## Daten und Quellen

NASA JPL Horizons (Himmel), NASA PGDA LOLA (Gelände; Barker et al. 2023), NASA SVS CGI Moon Kit (Bildmaterial),
NASA/SDO (Sonne), Yale Bright Star Catalogue (Sterne). Die Daten behalten die Bedingungen ihrer Quellen. Die
vollständige Liste steht in der Projektdokumentation.

## Team und Herkunft

Dieses Repository ist meine Kopie des Team-Repositorys
[Timbelom/TerrabitsHackathon](https://github.com/Timbelom/TerrabitsHackathon) mit der vollständigen Historie aller
Beteiligten. Gebaut vom Team TerraBits: vier Studierende mit den Rollen Konzept und Präsentation, 3D-Modellierung
und Datenaufbereitung, Produktvision und Oberfläche, Auslieferung und Betrieb.
