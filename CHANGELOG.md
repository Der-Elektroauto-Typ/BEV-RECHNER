# Änderungen

## v1.3.8 · 21.12.2026

- „Äpfel mit Birnen!“ und der JPG-Stempel gelten ab einem exakten Abstand von mindestens 16 % bezogen auf den günstigeren Kaufpreis und mindestens 3.000 € absolut. Auf dem Bildschirm weiterhin erst 2,5 Sekunden nach der letzten Eingabe.

## v1.3.7 · 21.12.2026

- „Äpfel mit Birnen!“ blendet sich erst 2,5 Sekunden nach der letzten Kaufpreiseingabe ein. Während der Eingabe bleibt der Hinweis verborgen. Berechnung, Warnschwellen und der Stempel beim aktiven JPG-Export bleiben unverändert.

## v1.3.6 · 21.12.2026

- Kaufpreisfelder bleiben leer und zeigen nur Neuwagen-Beispielpreise als Platzhalter: 32.000 € (Verbrenner), 36.000 € (Elektroauto). Die Platzhalter fließen nicht in die Rechnung ein.

## v1.3.5 · 21.12.2026

- Neuwagen-Hinweis direkt unter dem Restwertregler farblich hervorgehoben. Die Übertragung der DAT-Listenpreisquoten auf den eingetragenen Neuwagen-Kaufpreis wird direkt erläutert. Rechenlogik und Startwerte unverändert.

## v1.3.4 · 21.12.2026

- Editierbare Startwerte für den optionalen Kaufpreisvergleich: 12.000 € (Verbrenner) und 14.999 € (Elektroauto).

## v1.3.3 · 21.12.2026

- Kaufpreise erhalten beim Tippen Tausenderpunkte. Ergebnisbeträge im Restwertvergleich werden auf volle Euro aufgerundet. Restwert, Quote, Betrieb und Kosten in €/km stehen getrennt; die Rechengenauigkeit bleibt unverändert.

## v1.3.2 · 21.12.2026

- Restwertfelder und Rechenbeispiel durch einen fünfstufigen Regler ersetzt. Die alten Restwert-Infos wurden entfernt; Quellen und Modellannahmen stehen im Modul bzw. in der README.

## v1.3.1 · 21.12.2026

- Rechenbeispiel auf 32.000 € (Verbrenner) und 36.000 € (Elektroauto) umgestellt, mit gleichen fiktiven Restwertanteilen pro Zeitraum.
- Rechenlogik, Warnschwelle und dunkler Start unverändert.

## v1.3.0 · 21.12.2026

- Startet bei jedem Laden im Dark Mode; Light Mode bleibt für die aktuelle Ansicht wählbar.
- Versionsnummer auf der Seite und im JPG aktualisiert; Berechnungen unverändert.

## v1.2.10 · 21.12.2026

- Vergleichshinweis und JPG-Stempel erscheinen bei mindestens 15 % Abstand relativ zum günstigeren Preis und mindestens 3.000 € absolutem Abstand.
- Beide Ausgaben nennen die Differenz in Euro und Prozent. Kostenberechnung unverändert.

## v1.2.9 · 21.12.2026

- Auffälliger optionaler Hinweis bei deutlich unterschiedlichen Kaufpreisen (Faktor ≥ 2 und Abstand ≥ 15.000 €); Kostenrechnungen unverändert.
- Aktiver Hinweis wird als Warnstempel im JPG ausgegeben und bleibt beim Browserdruck sichtbar.
- Berechnungsbasis, Geltungsbereich und Grenzen des Hinweises unter „Weitere Infos“ dokumentiert.

## v1.2.8 · 21.12.2026

- Optionaler Vergleich mit Kaufpreis und Restwertspanne für 3, 5 und 10 Jahre.
- Betriebskosten, Wertverlust, Gesamtsumme, Cent je Kilometer und Kippschwelle separat ablesbar.
- Eingabebeispiel und Methodik mit Quellenhinweisen; bestehende Berechnung und JPG bleiben Betriebskostenvergleiche.

## v1.2.7 · 17.12.2026

- Feedback-Adresse auf `derelektroautotyp@gmx.de` geändert.
- [Global Drive Clock](https://der-elektroauto-typ.github.io/global-drive-clock/) im Fußbereich verlinkt. Berechnungen unverändert.

## v1.2.6 · 05.12.2026

- Streckenrechner: Verbrauchte Startladung und an der Ladesäule bezahlten Strom getrennt ausweisen. Der Startstrompreis ist einstellbar (voreingestellt: 0,26 €/kWh).
- Streckensumme und Kosten pro 100 km nutzen dieselbe Berechnungsbasis; anteilige Abo-Gebühren bleiben separat sichtbar und zählen nicht als Zahlung an der Ladesäule.
- Ladestopps werden aus der tatsächlich nachzuladenden Energiemenge inklusive gewünschter Zielreserve geschätzt. Hinweise und Versionsanzeigen inklusive JPG-Export aktualisiert.

## v1.2.5 · 25.11.2026

- Hauptrechner: 39-Cent-Tarif zzgl. 12 €/Monat (144 €/Jahr), 49-Cent-Tarif zzgl. 6 €/Monat (72 €/Jahr).
- Fixe Tarifgebühren fließen in Jahreskosten, Kosten pro 100 km, Diagramme und Ersparnis nach 1, 3, 5 und 10 Jahren ein. Alle anderen Tarife und Indiv.-Eingaben bleiben ohne automatische Abo-Gebühr.
- Zusatzrechner: eigene Tarifwahl mit beiden Abo-Modellen; DC-Wochenkosten inklusive Jahresgebühr ÷ 52, AC-Kosten je 100 km und Streckenkosten mit kilometeranteiliger Gebühr, Stau-Stromkosten mit energieanteiliger Gebühr auf Basis der geschätzten Jahresfahrenergie.
- Gebührenanteile separat sichtbar; bei 0 Jahreskilometern wird eine nicht mögliche anteilige Umlage erklärt. Alle vier Weitere-Infos-Bereiche erläutern die Stromkosten. Zusatzrechner sind separate Szenarien, keine Aufschläge auf den Hauptrechner.
- Weitere Infos und JPG-Export um die Tarifgebühr ergänzt; Versionsangabe im JPG aktualisiert.

## v1.2.4 · 25.11.2026

- Fünf ausgewählte Ergebnis-Kacheln in den Zusatzrechnern optisch hervorgehoben, damit besonders wichtige Werte schneller erkennbar sind.
- Hervorgehoben werden: Ladezeit pro Stopp, Ladezeit pro Woche, Restreichweite Elektro, Restreichweite Verbrenner und Kilometer pro Stunde laden.
- Light- und Dark-Mode jeweils mit eigener, leicht abgesetzter Kartenoptik umgesetzt; übrige Kacheln und Rechenlogik unverändert.

## v1.2.3 · 25.11.2026

- Reihenfolge der Zusatzrechner angepasst: DC-Schnellladen, Stau-Rechner, AC-Laden, Streckenrechner.
- Rechenlogik, Dark-Mode, Diagramme und JPG-Export unverändert.

## v1.2.2 · 25.11.2026

- JPG „Bild fürs Sparschwein“ übernimmt den aktiven Hell-/Dunkelmodus mit kontrastreichen Texten und Karten.
- Eingabewerte im unteren Bildbereich von 20 auf 35 px vergrößert; Beschriftungen von 18 auf 25 px, jeweils in separaten Zeilen. Lange Menübeschreibungen werden durch Zahlen mit Einheiten ersetzt.
- Jahreskosten, 100-km-Kosten und Zeiträume ebenfalls größer und separat dargestellt; Bildformat weiterhin 1400 × 1980 px.
- JPG-Erstellung mit direkter Kodierung für native Teilen-Funktion, Download-Fallback, dauerhaft verfügbarem erneutem Downloadlink bis zur nächsten Erstellung und sichtbaren Fehlermeldungen.
- Rechenlogik, Fahrzeugprofile, Diagramme und Standardwerte unverändert.

## v1.2.1 · 25.11.2026

- Jährlicher Kostenvergleich und Kosten pro 100 km als vertikale Säulendiagramme mit gemeinsamer Euro-Skala und Nulllinie (Verbrenner rot, Elektroauto grün).
- Live-Aktualisierung der Diagramme; negative Nettokosten unterhalb der Nulllinie, bei 0 km kein 100-km-Diagramm.
- Dark-/Light-Mode-Schalter oben links; Auswahl wird lokal im Browser gespeichert. Alle Rechner, Eingaben, Infobereiche und der Footer werden umgefärbt.
- Fahrzeug-Farbkennzeichnung und bestehender heller JPG-Export farblich angepasst; Exportlayout, Rechenlogik, Standardwerte und Fahrzeugprofile unverändert.

## v1.2.0 · 25.11.2026

- Stau-Rechner: 0,5 Stunden und 1 Stunde ergänzt; vorhandene Standardwerte erhalten.
- Alle sieben Weitere-Infos-Bereiche ausführlich neu geschrieben: Eingaben, Ausgaben, Formeln, Beispiele, Modellgrenzen und Nutzen.
- Indiv.-Bedienung statt globalem PRO-Modus dokumentiert; veraltete Button-Titel bereinigt.
- Plus/Minus-Symbole einheitlich hinter dem Text.
- Gesetzes-, UBA- und ADAC-Quellen ergänzt bzw. aktualisiert.
- Bestehende Rechenlogik und Fahrzeugprofile unverändert.

## v1.1.9 · 22.11.2026

- Stau-SOC-Menü um 33 %, 10 % und 5 % erweitert und in absteigender Reihenfolge sortiert.
- SOC-Prozentwerte stehen in den Menüoptionen vor dem entsprechenden Bruchteil.
- Beschriftung des SOC-/Tankinhaltsfelds aktualisiert.
- Restkapazität im Akku und Restliter im Tank zeigen jeweils den Startwert vor dem Stau als graue Zusatzangabe.
- Versionsanzeige oben links auf 1.1.9 aktualisiert.
