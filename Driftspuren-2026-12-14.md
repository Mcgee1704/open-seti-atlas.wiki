# Green Bank · S-Band und kurze Driftspuren in blc26

Am 14. Dezember 2026 wurden Beobachtungen von 3I/ATLAS vom 18. Dezember 2025 erneut ausgewertet. Für die 45 ursprünglichen Kandidaten liegen jetzt sämtliche 270 S-Band-Messungen vor. Bei den vier ergänzten Kanälen blieb die Suche nach der jeweiligen L-Spur unter der Schwelle.

| Kanal | Neue Zielmessungen | Neue Referenzen |
|---|---|---|
| ch27679 | 0031 | 0034 |
| ch28162 | 0031 | 0034 |
| ch30783 | 0029, 0031, 0033 | 0030, 0034 |
| ch31234 | 0029, 0031, 0033 | 0030, 0034 |

[Messwerte aller vier Kanäle](https://github.com/Mcgee1704/open-seti-atlas/blob/3bebfbededa66d4b2f2a04d78079c28306abcaf2/science/discovery/followups/2026-12-14/s-check.csv) · [Vorherige Abdeckung](https://github.com/Mcgee1704/open-seti-atlas/wiki/Short-drift-search-2026-12-13)

## Erste 512 C-Band-Fenster

139 Zielwerte und 121 Referenzwerte überschritten die Suchschwelle, jeweils bei 1.536 Messungen. Für die stärkste Zielspur bei 7.261,174830 MHz (+1,00 Hz/s über 73 Sekunden) fehlt eine Wiederholung in den weiteren Zielmessungen. Am Allen Telescope Array lag die Empfangsfrequenz in 41 Messpaaren vom Juli 2025 insgesamt auf Rang 52 von 81. Der Befund hat geringe Nachbeobachtungspriorität. Die Messdaten erlauben keine Aussage über einen außerirdischen Absender.

[Bericht und Grafiken](https://github.com/Mcgee1704/open-seti-atlas/blob/3bebfbededa66d4b2f2a04d78079c28306abcaf2/science/discovery/followups/2026-12-14/README.md) · [139 Auffälligkeiten](https://github.com/Mcgee1704/open-seti-atlas/blob/3bebfbededa66d4b2f2a04d78079c28306abcaf2/science/discovery/followups/2026-12-14/leads.csv) · [ATA-Messpaare](https://github.com/Mcgee1704/open-seti-atlas/blob/3bebfbededa66d4b2f2a04d78079c28306abcaf2/science/discovery/followups/2026-12-14/ata-scans.csv)

## Zwei Zielmessungen bei 7.255,237403 MHz

Im erweiterten Vergleich von **4.384 Fenstern** fällt ein Paar auf. Die Zielmessungen 0047 und 0049 überschreiten bei getrennter Anpassung die Schwelle 5,359. Setzt man jeweils die Dauer und Drift der anderen Messung ein, bleiben beide darunter. Die Frequenzauflösung beträgt 2,794 Hz. Die Ursache ist offen.

| Scan | Dauer | Drift | Suchwert |
|---|---:|---:|---:|
| 0047 | 36,51 s | −0,75 Hz/s | 5,437 |
| 0049 | 48,68 s | −0,70 Hz/s | 5,442 |

Die Paarregel entstand nach Sichtung der Daten. Unter 458 Paaren von Überschreitungen im selben Fenster erfüllte eines diese Regel. In 593 von 20.000 Kontrollläufen mit verschobenen Fensterpositionen gab es ebenfalls mindestens ein solches Zielpaar. Daraus lässt sich keine Wahrscheinlichkeit für einen außerirdischen Ursprung ableiten. [Alle Paare](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/pairs.csv) · [Vergleichsrechnung](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/rotations.json) · [Spektren und Zeitverlauf](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair.png)

Für eine mit 3I/ATLAS mitbewegte Quelle mit konstanter Sendefrequenz erwarten wir in den 742 Sekunden zwischen beiden Ereignissen rund −671 Hz. Die beobachteten Mitten liegen im selben Kanal. Am Allen Telescope Array erreicht die Frequenz bei festgelegter Drift zunächst Rang 3 von 81, nach Herausnahme des stärksten Messpaares Rang 48. Bei freier Driftwahl für alle Vergleichsfrequenzen ergibt sich Rang 38. Eine unabhängige Bestätigung fehlt. [Vorhersage mit JPL-Daten](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair-doppler.json) · [ATA-Einzelwerte](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair/ata-scans.csv) · [Robustheitsprüfung](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair/robustness.json) · [Driftvergleich](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/pair/all-slopes.json)

## Nächste Prüfungen und Methode

Das Paar hat Vorrang für einen anderen Beobachtungstermin mit gleichzeitiger Referenzmessung und Prüfung lokaler Funkstörungen. Die isolierte Spur bei 7.184,875657 MHz und die mögliche Hintergrundlinie bei 7.313,695703 MHz folgen mit geringerer Priorität. [Auswertung für KI und Menschen](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/interpretation.json) · [Suche und Abdeckung](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/inventory.json)

Bei der höheren getesteten Stärke fand der zusätzliche Kurzfilter in einem weiteren Frequenzabschnitt 302 von 320 künstlichen Sechs-Sekunden-Signalen, der bisherige Filter 152. Auf 640 unveränderten Referenzfenstern stieg die Zahl der Überschreitungen von 36 auf 38. [Kontrollmessungen](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/next/short-summary.json) · [Grafik](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/validation.png) · [Gesamtbericht und Quellen](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/README.md) · [Methoden und Reproduktion](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/METHODS.md)

## Abschluss der Forschungsstunde

Drei weitere Blöcke mit 96 Fenstern ergänzen den vorherigen Paarvergleich. In insgesamt **4.480 Fenstern** lagen 1.121 Ziel- und 1.091 Referenzwerte über der Schwelle, jeweils bei 13.440 Messungen. Keine Spur überschritt mit unveränderter Dauer und Drift in den abgedeckten Ziel-Gegenproben erneut die Schwelle. Bei 54 Ereignissen reichte der gespeicherte Frequenzbereich für mindestens eine Vorhersage mit fortgesetzter Drift nicht aus. Die nächste Suche beginnt im dritten Abschnitt bei Block 12. [Werte des Nachtrags](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/third/remainder/events.csv) · [Gegenproben](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/third/remainder/recurrence.csv) · [Vollständiges Inventar](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/inventory.json) · [Ergebnisse aller Teleskopvergleiche](https://github.com/Mcgee1704/open-seti-atlas/blob/b2c0298ed346e39141c2baea6021fd82ae87c3fa/science/discovery/followups/2026-12-14/README.md)
