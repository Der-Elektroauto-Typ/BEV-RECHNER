# BEV-Rechner v1.3.8

Ein browserbasierter Rechner zum Kostenvergleich zwischen Elektroauto und Verbrenner mit Zusatzrechnern für Strecke, Laden und Stau.

## Änderungen in v1.3.8

- „Äpfel mit Birnen!“ und der JPG-Stempel gelten ab einem exakten Abstand von mindestens 16 % bezogen auf den günstigeren Kaufpreis und mindestens 3.000 € absolut. Auf dem Bildschirm weiterhin erst 2,5 Sekunden nach der letzten Eingabe.

## Änderungen in v1.3.7

- „Äpfel mit Birnen!“ blendet sich erst 2,5 Sekunden nach der letzten Kaufpreiseingabe ein. Während der Eingabe bleibt der Hinweis verborgen. Berechnung, Warnschwellen und der Stempel beim aktiven JPG-Export bleiben unverändert.

## Änderungen in v1.3.6

- Kaufpreisfelder bleiben leer und zeigen nur Neuwagen-Beispielpreise als Platzhalter: 32.000 € (Verbrenner), 36.000 € (Elektroauto). Die Platzhalter fließen nicht in die Rechnung ein.

## Änderungen in v1.3.5

- Neuwagen-Hinweis direkt unter dem Restwertregler farblich hervorgehoben. Die Übertragung der DAT-Listenpreisquoten auf den eingetragenen Neuwagen-Kaufpreis wird direkt erläutert. Rechenlogik und Startwerte unverändert.

## Änderungen in v1.3.4

- Editierbare Startwerte für den optionalen Kaufpreisvergleich: 12.000 € (Verbrenner) und 14.999 € (Elektroauto).

## Änderungen in v1.3.3

- Kaufpreise erhalten beim Tippen Tausenderpunkte. Ergebnisbeträge im Restwertvergleich werden auf volle Euro aufgerundet. Restwert, Quote, Betrieb und Kosten in €/km stehen getrennt; die Rechengenauigkeit bleibt unverändert.

## Änderungen in v1.3.2

- Nur zwei Kaufpreise und ein fünfstufiger Restwertregler. Kein Rechenbeispiel, keine Eingabefelder für Einzelrestwerte. Dunkler Start, laufende Kosten, Vergleichshinweis und JPG-Stempel bleiben unverändert.
- Gerechnet für vergleichbare Neuwagen. Die Mittelstellung orientiert sich am [DAT-Gebrauchtwagenmarkt im Oktober 2026](https://www.dat.de/news/der-gebrauchtwagenmarkt-im-oktober-2026/): Dreijährige mit 60.000 km erzielten zuletzt 57,9 % (Benzin), 56,7 % (Diesel) beziehungsweise 49,5 % (BEV) ihres früheren Listenpreises; Verbrenner-Basis ist das ungewichtete Mittel 57,3 %. Für das Szenario übertragen wir diese Quoten näherungsweise auf die eingetragenen Kaufpreise. Kein individueller Händlerankaufs- oder Privatverkaufswert.
- Der Regler verschiebt die Dreijahresquote je Stufe um gegenläufig 2,5 Prozentpunkte (maximal 5 je Antrieb). Ab Jahr 3 werden jährlich 12 % vom jeweils verbleibenden Wert abgezogen. Diese Regel für 5 und 10 Jahre und die Reglerstufen sind Modellannahmen, keine von der DAT veröffentlichten Langzeitwerte. Keine Prognose oder belastbaren Klassensätze; nicht für ältere Gebrauchtwagen kalibriert. Kosten = Kaufpreis minus Restwert plus laufende Kosten. Finanzierung und Inflation sind nicht enthalten.

## Änderungen in v1.3.1

- Fiktives Rechenbeispiel: 32.000 € für den Verbrenner, 36.000 € für das Elektroauto. Für beide gelten dieselben beispielhaften Restwertanteile (50–65 % nach 3, 35–50 % nach 5 und 15–30 % nach 10 Jahren), keine Marktprognose. Alle Werte sind änderbar.

## Änderungen in v1.3.0

- Der Rechner startet bei jedem Laden im Dark Mode. Über den vorhandenen Schalter kann für die aktuelle Ansicht auf Light Mode gewechselt werden.
- Versionsangabe auf der Seite und im JPG aktualisiert. Kostenberechnungen und Vergleichshinweis unverändert.

## Änderungen in v1.2.10

- Der Hinweis „Äpfel mit Birnen!“ erscheint ab mindestens 15 % Abstand, gerechnet vom günstigeren der beiden Kaufpreise, **und** mindestens 3.000 € absolutem Abstand. Die Faustregel gilt für beide Antriebsrichtungen und verändert keine Kostenberechnung.
- Anzeige und JPG-Stempel nennen den Abstand in Euro und Prozent. Bei 40.000 € zu 44.000 € erscheint kein Hinweis (10 %).

## Änderungen in v1.2.9

- Auffälliger Hinweis „Äpfel mit Birnen!“ im optionalen Kaufpreisvergleich: bei zwei positiven Preisen ab doppeltem Kaufpreis und mindestens 15.000 € Abstand.
- Das eigene Szenario bleibt gültig. Für einen Antriebsvergleich empfiehlt der Hinweis ähnliche Fahrzeuge. Redaktionelle Faustregel, keine Änderung der Berechnung. Der Warnstempel erscheint bei aktivem Hinweis auch auf dem JPG und im Browserdruck; das JPG bleibt ein Betriebskostenvergleich.

## Änderungen in v1.2.8

- Optionaler, standardmäßig ausgeschalteter Vergleich „Kaufpreis & Restwert einrechnen“. Beide Kaufpreise sowie Verkaufserlös oder Spanne für 3, 5 und 10 Jahre sind frei eingebbar, auch für Gebrauchtwagen. Leere Felder sind unbekannt; 0 € ist zulässig.
- Eigentumskosten = Kaufpreis − erwarteter Verkaufserlös + laufende Kosten. Angezeigt werden Wertverlust, Gesamtkosten, Kosten je Kilometer, Kostenunterschied und die Kippschwelle beim Wiederverkauf.
- Ein ausdrücklich fiktives Rechenbeispiel ist direkt einsetzbar; keine automatische Marktwertprognose. Eingabe- und Berechnungsdetails mit DAT-/ADAC-Links unter „Weitere Infos“.
- Die bisherige Betriebskostenrechnung, Zusatzrechner und der Inhalt des JPGs bleiben unverändert. Das JPG enthält nur die Betriebskosten, auch bei aktiviertem Zusatzvergleich.

## Änderungen in v1.2.7

- Feedback-Adresse auf `derelektroautotyp@gmx.de` geändert.
- [Global Drive Clock](https://der-elektroauto-typ.github.io/global-drive-clock/) im Fußbereich verlinkt. Berechnungen unverändert.

## Änderungen in v1.2.6

- Streckenrechner: Verbrauchte Startladung und an der Ladesäule bezahlten Strom getrennt ausweisen. Der Startstrompreis ist einstellbar (voreingestellt: 0,26 €/kWh).
- Streckensumme und Kosten pro 100 km nutzen dieselbe Berechnungsbasis; anteilige Abo-Gebühren bleiben separat sichtbar und zählen nicht als Zahlung an der Ladesäule.
- Ladestopps werden aus der tatsächlich nachzuladenden Energiemenge inklusive gewünschter Zielreserve geschätzt. Hinweise und Versionsanzeigen inklusive JPG-Export aktualisiert.

## Änderungen in v1.2.5

- Hauptrechner: 39-Cent-Tarif zzgl. 12 €/Monat (144 €/Jahr), 49-Cent-Tarif zzgl. 6 €/Monat (72 €/Jahr).
- Fixe Tarifgebühren fließen in Jahreskosten, Kosten pro 100 km, Diagramme und Ersparnis nach 1, 3, 5 und 10 Jahren ein. Alle anderen Tarife und Indiv.-Eingaben bleiben ohne automatische Abo-Gebühr.
- Zusatzrechner: eigene Tarifwahl mit beiden Abo-Modellen; DC-Wochenkosten inklusive Jahresgebühr ÷ 52, AC-Kosten je 100 km und Streckenkosten mit kilometeranteiliger Gebühr, Stau-Stromkosten mit energieanteiliger Gebühr auf Basis der geschätzten Jahresfahrenergie.
- Gebührenanteile separat sichtbar; bei 0 Jahreskilometern wird eine nicht mögliche anteilige Umlage erklärt. Alle vier Weitere-Infos-Bereiche erläutern die Stromkosten. Zusatzrechner sind separate Szenarien, keine Aufschläge auf den Hauptrechner.
- Weitere Infos und JPG-Export um die Tarifgebühr ergänzt; Versionsangabe im JPG aktualisiert.

## Änderungen in v1.2.4

- Fünf ausgewählte Ergebnis-Kacheln in den Zusatzrechnern optisch hervorgehoben, damit besonders wichtige Werte schneller erkennbar sind.
- Hervorgehoben werden: Ladezeit pro Stopp, Ladezeit pro Woche, Restreichweite Elektro, Restreichweite Verbrenner und Kilometer pro Stunde laden.
- Light- und Dark-Mode jeweils mit eigener, leicht abgesetzter Kartenoptik umgesetzt; übrige Kacheln und Rechenlogik unverändert.

## Änderungen in v1.2.3

- Reihenfolge der Zusatzrechner angepasst: DC-Schnellladen, Stau-Rechner, AC-Laden, Streckenrechner.
- Rechenlogik, Dark-Mode, Diagramme und JPG-Export unverändert.

## Änderungen in v1.2.2

- JPG „Bild fürs Sparschwein“ übernimmt den aktiven Hell-/Dunkelmodus mit kontrastreichen Texten und Karten.
- Eingabewerte im unteren Bildbereich von 20 auf 35 px vergrößert; Beschriftungen von 18 auf 25 px, jeweils in separaten Zeilen. Lange Menübeschreibungen werden durch Zahlen mit Einheiten ersetzt.
- Jahreskosten, 100-km-Kosten und Zeiträume ebenfalls größer und separat dargestellt; Bildformat weiterhin 1400 × 1980 px.
- JPG-Erstellung mit direkter Kodierung für native Teilen-Funktion, Download-Fallback, dauerhaft verfügbarem erneutem Downloadlink bis zur nächsten Erstellung und sichtbaren Fehlermeldungen.
- Rechenlogik, Fahrzeugprofile, Diagramme und Standardwerte unverändert.

## Änderungen in v1.2.1

- Jährlicher Kostenvergleich und Kosten pro 100 km als vertikale Säulendiagramme mit gemeinsamer Euro-Skala und Nulllinie (Verbrenner rot, Elektroauto grün).
- Live-Aktualisierung der Diagramme; negative Nettokosten unterhalb der Nulllinie, bei 0 km kein 100-km-Diagramm.
- Dark-/Light-Mode-Schalter oben links; Auswahl wird lokal im Browser gespeichert. Alle Rechner, Eingaben, Infobereiche und der Footer werden umgefärbt.
- Fahrzeug-Farbkennzeichnung und bestehender heller JPG-Export farblich angepasst; Exportlayout, Rechenlogik, Standardwerte und Fahrzeugprofile unverändert.

## Änderungen in v1.2.0

- Stau-Rechner: 0,5 Stunden und 1 Stunde ergänzt; vorhandene Standardwerte erhalten.
- Alle sieben Weitere-Infos-Bereiche ausführlich neu geschrieben: Eingaben, Ausgaben, Formeln, Beispiele, Modellgrenzen und Nutzen.
- Indiv.-Bedienung statt globalem PRO-Modus dokumentiert; veraltete Button-Titel bereinigt.
- Plus/Minus-Symbole einheitlich hinter dem Text.
- Gesetzes-, UBA- und ADAC-Quellen ergänzt bzw. aktualisiert.
- Bestehende Rechenlogik und Fahrzeugprofile unverändert.

© 2026 Der Elektroauto Typ.
