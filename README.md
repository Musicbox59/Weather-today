# Wetter Heute

Einfache Wetter-App als **eine einzige HTML-Datei** (`index.html`) – ohne Anmeldung, ohne Werbung, ohne API-Schlüssel.

## Funktionen
- **Einstellungen (⚙)**: Einheiten wählbar – Temperatur °C/°F, Wind km/h, m/s, mph, Knoten oder Beaufort, Niederschlag mm/cm oder Zoll, Luftdruck hPa, inHg oder mmHg, Uhrzeit 24 h oder 12 h; Schnellauswahl Metrisch / Imperial
- **Deutsch / Englisch** – umschaltbar über die Fahnen oben (🇦🇹 DE / 🇬🇧 EN); ohne Auswahl richtet sich die Sprache nach dem Browser
- **Standort** per GPS des Smartphones, per **Ortssuche** (Name oder PLZ) oder per **Punkt auf der Karte**
- **Ortssuche** nach Name oder Postleitzahl – auch österreichische PLZ (4-stellig), Ortsteile und Weiler; Treffer aus Österreich, Deutschland und der Schweiz zuerst
- **Favoriten auf der Karte**: In der Karte und im Radar sind alle Favoriten mit ★ und Namen markiert – Antippen öffnet das heutige Wetter dieses Ortes
- **Windpfeile im Radar**: kleine Pfeile zeigen auf der Karte, wohin der Wind gerade weht, mit Geschwindigkeit (in der eingestellten Einheit) und Farbe nach Stärke. Raster passt sich dem Kartenausschnitt an (ca. ein Pfeil je 70 px), Punkte werden zwischengespeichert; Ein/Aus über den Wind-Knopf auf der Karte (wird gespeichert). Daten: Open-Meteo, aktuelle Werte.
- **Favoriten** mit dem ☆-Stern speichern; eigene Seite „☰ Favoriten“: jeder Ort als Balken mit aktuellem Wetter-Symbol, Temperatur, Höchst-/Tiefstwert, Wind, Regen/Schnee und Sonnenstunden; sortieren, umbenennen, löschen
- **Favoriten sichern**: als Datei (JSON) herunterladen und wiederherstellen oder als Sicherungs-Link (Lesezeichen) aufbewahren
- Ansichten: **Heute** (aktuell, stündlich mit Wind samt Einheit und Böen), **3 Tage**, **7 Tage**, **21 Tage**, **Radar**
- **Biowetter – Hinweis für Wetterfühlige** (Ansicht „Heute“, unter der stündlichen Vorschau): Ampel für die nächsten 4 Tage und Warnhinweise mit Zeitpunkt, Stärke (gering/mäßig/stark), betroffenen Beschwerden und Tipp. Erkannt werden: Luftdruckabfall und rascher Luftdruckanstieg (Änderung in 12 Std.), Temperatursturz/-anstieg zum Vortag, Schwüle (Taupunkt), Hitzebelastung und Kältereiz (gefühlte Temperatur), nasskaltes Wetter, große Tag-Nacht-Schwankung sowie Föhn-Verdacht im Alpenraum (Südwind, trockene Luft, Böen, fallender Luftdruck). In der 3-Tage-Ansicht steht pro Tag eine Kurzzeile. Abgeleitet aus der Open-Meteo-Vorhersage, kein medizinischer Rat.
- **Böen** überall mit Einheit und kleinem Windsack (hängt bei schwachen Böen, steht bei Sturm waagrecht; ab 40 km/h orange, ab 60 km/h rot) – auch je Tagesabschnitt in der 3-Tage-Ansicht.
- **Lebendiger Himmel** hinter dem aktuellen Wetter: Farbverlauf passend zu Tag, Morgen- und Abenddämmerung oder Nacht; klare Nacht mit funkelnden Sternen und dem Mond in der echten Mondphase; ziehende Wolken (bei Sturm schneller), Nebelschwaden, Regen (bei Wind schräg), Schnee, Gewitter mit Blitz. Die Schrift wechselt automatisch auf hell, wenn der Himmel dunkel ist; bei „Bewegung reduzieren“ stehen die Animationen still.
- **Luftqualität als Ampel** in der aktuellen Wetterkarte und in jedem Favoriten-Balken (weltweit): Europäischer Luftqualitätsindex – grün (gut/recht gut, bis 40), gelb (mäßig, 40–60), rot (schlecht und schlechter, ab 60) – mit Hauptschadstoff. Antippen zeigt Feinstaub PM2,5/PM10, Stickstoffdioxid und Ozon mit eigener Einstufung, US-AQI und einen Verhaltenstipp. Daten: Open-Meteo Air Quality (Copernicus CAMS, Modellwerte; Europa ~11 km, sonst ~40 km).
- **Boden jetzt** (Ansicht „Heute“, unter dem Biowetter): Bodentemperatur an der Oberfläche, in 6, 18 und 54 cm Tiefe und die Bodenfeuchte der jeweiligen Schicht (Volumen-%, trocken … nass); Hinweise zu gefrorenem Boden (bis welche Tiefe), Bodenfrost in den nächsten 24 Stunden, Aussaat/Pflanzen nach Bodentemperatur in Saattiefe und Gießen nach Feuchte der Wurzelzone. Daten: Open-Meteo (Modellwerte, weltweit).
- **Wetter erklärt** (ⓘ-Knopf rechts unten in der aktuellen Wetterkarte): erklärt das augenblickliche Wetter – was es ist und wie es entsteht (z. B. Strahlungs- und Advektionsnebel, Quellwolken, Landregen, Schauer, Gewitter, Hagel, gefrierender Regen), dazu die Messwerte mit Deutung (Taupunkt-Abstand, Luftdruck und Tendenz, Windkühle/Schwüle), besondere Lagen (Inversion/Hochnebel, Glättegefahr, Föhn, rasch fallender Luftdruck), Verhaltenstipps und einen Ausblick auf die nächsten 12 Stunden.
- **Wolken per Kamera bestimmen** (im Fenster „Wetter erklärt“): Himmel fotografieren oder Foto wählen – die App schätzt die Wolkenart (Cumulus, Cumulonimbus, Stratocumulus, Stratus, Nimbostratus, Altocumulus, Altostratus, Cirrus, Cirrocumulus, Cirrostratus, Nebel, wolkenlos) und leitet ab, welches Wetter kommt, abgeglichen mit Luftdrucktendenz und Vorhersage. Die Schätzung kombiniert eine Bildanalyse (Blau-/Wolkenanteil, Helligkeit, Struktur, Ränder, dunkle Basis, dünne Schleier) mit den Wolkendaten des Modells (tiefe/mittlere/hohe Bewölkung, CAPE); Alternativen lassen sich antippen. Das Foto wird nur im Browser ausgewertet, nicht hochgeladen.
- **Sprachausgabe** (Sprech-Knopf neben ⓘ in der aktuellen Wetterkarte): liest das heutige Wetter (aktuell, Tageswerte, Regen, Wind/Böen, Luftqualität – ab „mäßig“ mit Hauptschadstoff, ab „schlecht“ mit Verhaltenstipp –, deutliche Biowetter-Belastungen) und eine kurze Prognose für die nächsten drei Tage samt Temperaturtrend vor – auf Deutsch oder Englisch, in den eingestellten Einheiten. Nutzt die Sprachausgabe des Browsers (Web Speech API, ohne externen Dienst); nochmal antippen stoppt.
- **Amsel** (anfangs ausgeblendet, einblenden unter ⚙ Einstellungen → Amsel; wird gespeichert): fliegt über die Seite, setzt sich auf Balken, Knöpfe, Karten und Wolken, pickt, hüpft, schaut sich um und singt ihr Lied (Noten steigen auf). Antippen lässt sie sofort singen. Der Ton ist beim Aufruf eingeschaltet; Browser geben Ton aber oft erst nach der ersten Berührung der Seite frei – dann singt sie ab da. Lautsprecher-Knopf links unten schaltet den Gesang an/aus (wird gespeichert). Der Gesang ist in der HTML-Datei eingebettet, sie funktioniert also auch einzeln.
- **Christkindlmarkt**: entlang der (oberen) Temperaturkurve stehen verschneite Holzhütten mit Lichterketten – Stände mit Handwerkskunst (Kerzen, Holzfiguren mit Nussknackern und Holzpferd, Christbaumschmuck mit Strohstern) und Punschstände (Kessel und Häferl dampfen, Laterne). In jeder dritten Lücke zwischen den Messpunkten, bei kurzen Kurven in jeder zweiten; Lichter funkeln, Kerzen flackern. Ein-/ausblendbar unter ⚙ Einstellungen → Figuren. Standardmäßig ausgeschaltet.
- **Winterwald**: entlang der Temperaturkurven stehen tief verschneite kleine und große Nadelbäume in Gruppen (zwischen den Messpunkten, damit Werte lesbar bleiben); dazwischen streift eine Fuchsfamilie je Diagramm (die Fähe schleicht geduckt voran und schnüffelt am Boden, zwei Junge folgen und tollen beim Halten herum) und Kinder mit Rodel: Sie suchen sich den nächsten Hang der Kurve, warten oben, sausen immer schneller hinunter (Schal flattert, Schlitten neigt sich mit dem Hang) und ziehen den Schlitten an der Schnur wieder hinauf (der Rodel liegt dabei mit der Hangneigung auf der Kurve). Auf einem flachen Stück machen zwei Teams zu je zwei Kindern eine Schneeballschlacht: bücken, Schnee formen, ausholen, werfen – die Bälle fliegen im Bogen, Treffer stauben und lassen das getroffene Kind zurückzucken. Zwei weitere Kinder bauen einen Schneemann: Kugeln rollen (sie wachsen beim Rollen), aufeinandersetzen, Augen, Karottennase, Knöpfe, Astarme, Schal und Hut – dann jubeln sie; später schmilzt er und alles beginnt von vorn. Ein-/ausblendbar unter ⚙ Einstellungen → Figuren.
- **Hintergrundbild** für „Stündlich“ und „7 Tage“ (⚙ Einstellungen → Hintergrundbild): kein Bild, „Verschneite Nacht“ (eingebautes Foto) oder ein eigenes Foto vom Gerät (wird verkleinert und nur lokal gespeichert); Stärke dezent/mittel/kräftig, Beschriftungen bleiben durch eine helle Kontur lesbar.
- **Neujahrsanblasen**: eine kleine Blasmusik (zwei Trompeten, Flügelhorn, Tuba) in Lodenmänteln und Filzhüten mit Gamsbart marschiert im Gänsemarsch entlang der (oberen) Temperaturkurve, die Instrumente gesenkt. Antippen: Sie bleiben stehen, heben die Instrumente, wiegen sich im Takt, Noten steigen auf, und man hört Trompetenmusik (Aufnahme „trumpet blasts“ von Mind_Out_Of_Office/Pixabay, ca. 5,5 s, eingebettet; ein eigener Bläsersatz dient nur als Ersatz, falls die Aufnahme nicht abgespielt werden kann); gleich danach jodelt der vorderste Musikant etwa 6 Sekunden (Aufnahme „yodel“ von freesound_community/Pixabay; Instrumente gesenkt, Kopf in den Nacken, Noten steigen auf); nochmal antippen beendet alles; danach marschieren sie weiter. Folgt dem Schalter „Geräusche“; ein-/ausblendbar unter ⚙ Einstellungen → Figuren.
- **Heilige Drei Könige**: reiten im Gänsemarsch auf Kamelen (Dromedare mit Satteldecken, wiegender Gang) entlang der Temperaturkurve (bei zwei Kurven auf der unteren, damit sie den Neujahrsbläsern auf der oberen nicht in die Quere kommen) – Melchior mit weißem Bart und Gold, Caspar mit dampfendem Weihrauchfass, Balthasar mit Myrrhe; der Stern von Betlehem mit Schweif leuchtet voraus. Antippen eines Königs (Reiter): die Karawane hält, und der Spruch „Gesundheit und Kraft im neuen Jahr, wünschen euch Caspar, Melchior und Balthasar.“ wird von drei Stimmen aufgesagt (eingebettete Aufnahme „Dreikoenigsgruss_drei_Stimmen“; wer gerade spricht, nickt im Takt – erst der angetippte König, dann Caspar, Melchior und Balthasar bei ihren Namen) und erscheint als Sprechblase. Ersatz, falls die Aufnahme nicht abgespielt werden kann: Sprachausgabe des Browsers mit männlicher bzw. tiefer gestellter Stimme. Antippen des Kamels: das Dromedar wirft den Kopf hoch, öffnet das Maul und brüllt zweimal (tiefes, gurgelndes Röhren, im Browser erzeugt; folgt dem Schalter „Geräusche“), dann reiten sie weiter. Ein-/ausblendbar unter ⚙ Einstellungen → Figuren.
- **Rentierschlitten**: Rentier, Schlitten und Weihnachtsmann (aus der Radio-Seite) fahren entlang der Temperaturkurven („Stündlich“, 7 Tage, …), neigen sich mit der Kurve, das Rentier läuft. Solange er zu sehen ist, klingen Schlittenschellen und das Rauschen der Kufen im Schnee (leise, im Stereobild mitwandernd); antippen lässt ihn anhalten – der Weihnachtsmann ruft „Ho, ho, ho!“ (Aufnahme „santaclaus_hohoho“ von freesound_community/Pixabay, drei Rufe, zufällig gewählt, in die Seite eingebettet) und wirft Pakete vom Schlitten, danach fährt er weiter. Schlittenschellen: Aufnahme „christmas-sleigh-bells-jingling“ von Dragon Studio/Pixabay als nahtlose Schleife; das Kufengeräusch wird im Browser erzeugt (Web Audio) und starten nach der ersten Berührung der Seite. Schlitten und Geräusche getrennt ein-/ausschaltbar unter ⚙ Einstellungen → Figuren; bei „Bewegung reduzieren“ steht der Schlitten still. Standardmäßig ausgeschaltet.
- **Nikolaus & Krampus**: der Nikolaus (Mitra, Bischofsstab) und drei Krampusse (Hörner, Fell, Kette, Rute, Kuhglocke) wandern im Gänsemarsch entlang der Temperaturkurve (in der 7-Tage-Ansicht auf der Tiefstwert-Linie); man hört die Kuhglocken der Krampusse (Aufnahme „cow-bell“ von freesound_community/Pixabay als nahtlose Schleife, zwei Spuren versetzt und leicht verstimmt). Antippen eines Krampus: er dreht sich zum Bildschirm, wird immer größer (bis fast bildschirmfüllend, zitternd, glühende Augen, Hintergrund wird dunkel) und brummt/lacht (Aufnahme „devil laugh“ von JokerzillaGames/Pixabay, etwas tiefer abgespielt) – danach wird er wieder klein und der Umzug marschiert weiter. Standardmäßig ausgeschaltet – einblenden unter ⚙ Einstellungen → Figuren; Geräusche gemeinsam mit dem Schlitten schaltbar.
- **Hinweis für Allergiker**: Pollenflug von heute auf der Startseite; Wetter-Symbol eines Tages antippen zeigt die Pollenbelastung (Erle, Birke, Gräser, Beifuß, Ambrosia, Olive) für diesen Tag – Europa, ca. 3 Tage voraus
- **Klima-Cockpit (📊 neben dem Ortsnamen)**: historische Auswertung für den angezeigten Ort über 10, 30, 50 oder 85 Jahre (ab 1941) in drei Bereichen: **Klima** – Kennzahlen (Ø Jahrestemperatur und Erwärmung, Hitzetage, Rekorde, stärkste Böe, Niederschlag, Schnee) und Diagramme pro Jahr oder pro Monat: Temperatur (Ø Höchst-, Mittel-, Tiefstwert), Hitzetage (≥ 30 °C), Windspitzen, Niederschlag, Schnee; Tooltip beim Antippen, Tabellenansicht · **Kenntage**: Frost-, Eis-, Sommer- und Starkregentage, Tropennächte, Sturmtage, längste Trocken- und Hitzeperiode, letzter/erster Frost und frostfreie Zeit · **Haus & Garten**: Heizgradtage (G20/15), Niederschlag und Verdunstung, klimatische Wasserbilanz, Vegetationsperiode
- **Was ziehe ich an?** – Outfit-Vorschlag für jeden Tag als Modepuppe (Frau/Mann umschaltbar): berücksichtigt gefühlte Temperatur im Tagesverlauf, Regen, Schnee, Wind, UV sowie die Region (Höhenlage, Alpenraum mit Trachtenjanker, Küste mit Friesennerz, Süden)
- **Bauernregel des Tages**: halbtransparentes Symbol rechts unten öffnet einen augenzwinkernden Wetterspruch (78 Sprüche auf Deutsch und Englisch, passend zu Jahreszeit und Monat, jeder Tag ein anderer; Vortag/Folgetag durchblättern)
- **Niederschlagsradar**: in Deutschland automatisch das DWD-Radar (1 km), weltweit RainViewer – umschaltbar; animierte 2D-Karte (ca. letzte 2 Stunden + Kurzfrist-Prognose, falls verfügbar) mit Markierung der aktuellen Position, Zeitleiste und Play/Pause
- Darstellung angelehnt an klassische Wetterportale: Symbole, rote Höchst-/blaue Tiefstwerte, Temperaturkurven, Regenwahrscheinlichkeit


### 🗓️ Brauchtum im Jahreskreis
Nach der Übersicht „Brauchtümer in Österreich im Jahreskreis“. Im Modus **Nach Jahreszeit** (Standard) erscheinen Figuren und Szenen nur in ihrem Zeitraum auf den Temperaturkurven („Stündlich“ und „7 Tage“); darunter zeigt ein Hinweis „Brauchtum jetzt“, was gerade läuft, und öffnet die Übersicht nach Jahreszeiten mit Erklärung, Region und „Auf der Kurve zeigen“ (Vorschau).

| Brauch | Zeitraum | Darstellung (antippen) |
|---|---|---|
| Raunächte & Perchtenlauf | 21. Dez. – 6. Jän. | Räucherer und Perchten (schwere Glocken) |
| Heilige Drei Könige auf Kamelen (ersetzen den Weihnachtsschlitten) | 1. Dez. – 6. Jän. | Könige auf Kamelen, im Advent auf der oberen Kurve |
| Neujahrsanblasen | 27. Dez. – 6. Jän. | Blasmusik mit Jodler |
| Glöcklerlauf | 2. – 6. Jän. | weiße Glöckler mit leuchtenden Kappen (Schellen) |
| Aperschnalzen | 7. Jän. – Faschingsdienstag | drei Schnalzer mit Peitschen (Knall im Takt) |
| Fasching | 3 Wochen bis Faschingsdienstag | Ausseer Flinserl und Ebenseer Fetzen (Tröten, Konfetti) |
| Palmsonntag | Palmsonntag – Mittwoch | Kinder mit Palmbuschen (Kirchenglocken) |
| Ratschen | Gründonnerstag – Karsamstag | Kinder mit Ratschen |
| Osterfeuer & Eierpecken | Karsamstag – Weißer Sonntag | Feuer, bunte Eier (Knistern) |
| Maibaum | 28. April – 31. Mai | geschmückter Maibaum (Jodler) |
| Narzissenfest | 20. Mai – 2. Juni | Narzissenfigur (Blasmusik) |
| Sonnwendfeuer | 18. – 26. Juni | Bergfeuer an den höchsten Stellen der Kurve |
| Fronleichnam | um Fronleichnam | Prozession mit Kreuz, Fahnen, Blumenmädchen |
| Samsonumzug | Juli – August | Riese Samson mit Musikanten |
| Kräuterweihe | 8. – 16. August | Frauen mit Kräuterbuschen |
| Almabtrieb | 10. Sept. – 12. Okt. | aufgekranzte Kühe mit Senner (Glocken, Muhen) |
| Erntedank | 20. Sept. – 20. Okt. | Erntekrone |
| Martini | 5. – 12. November | Laternenkinder (Glockenspiel) |
| Nikolaus & Krampus, Adventmärkte, Winterfreuden | 25. Nov. – 6. Dez., Advent, Dez. – Feb. | bisherige Figuren |

Ostern, Fasching und Fronleichnam werden jedes Jahr nach der Osterformel berechnet. Einstellungen → „Brauchtum im Jahreskreis“: *Nach Jahreszeit* oder *Alle zeigen*, dazu ein Schalter je Brauch; die Schalter unter „Figuren“ gelten weiterhin.

## Datenquellen (kostenlos & seriös)
| Zweck | Dienst |
|---|---|
| Vorhersage Tag 1–16 | [Open-Meteo](https://open-meteo.com) – Modelle u. a. DWD ICON, ECMWF, NOAA GFS |
| Trend Tag 17–21 | Open-Meteo Ensemble-API, NOAA GEFS (Mittel aus 31 Läufen) |
| Klima-Cockpit | Open-Meteo Historical Weather API (ERA5-Reanalyse, Tageswerte ab 1940) |
| Pollenvorhersage | Copernicus CAMS über Open-Meteo Air-Quality-API (Europa) |
| Ortssuche | Open-Meteo Geocoding (GeoNames); Postleitzahlen, Ortsteile & Weiler über Nominatim / OpenStreetMap |
| Ortsname zu GPS/Kartenpunkt | Nominatim / OpenStreetMap |
| Niederschlagsradar Deutschland | [DWD GeoServer](https://maps.dwd.de) – WMS-Layer `dwd:Niederschlagsradar` |
| Niederschlagsradar weltweit | [RainViewer](https://www.rainviewer.com/api.html) (weltweite Radar-Mosaike, u. a. DWD) |
| Karte | Leaflet + OpenStreetMap, Radar-Hintergrund CARTO |

## App-Symbol
Sonne mit freundlichem Gesicht unter einem Regenschirm, dazu Regentropfen (`icons/icon.svg`).
Es ist als Tab-Symbol und als iPhone-Startbildschirm-Symbol direkt in `index.html` eingebettet und erscheint als Logo in der Kopfzeile.
`manifest.webmanifest` und der Ordner `icons/` sorgen dafür, dass die App – über eine Webadresse geöffnet und zum Startbildschirm hinzugefügt – mit diesem Symbol und ohne Adresszeile startet.

## Nutzung
GPS funktioniert im Browser nur über **HTTPS**. Am einfachsten über GitHub Pages:
Repository → *Settings* → *Pages* → Branch auswählen → Ordner `/ (root)`.
Danach die Seite auf dem Smartphone öffnen und über „Zum Startbildschirm hinzufügen“ wie eine App nutzen.
Wichtig: `index.html`, `manifest.webmanifest` und den Ordner `icons/` gemeinsam hochladen.
