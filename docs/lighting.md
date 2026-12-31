# Leuchtmittelvergleich

[← Projektübersicht](../README.md) · [Prüfprotokoll](testing.md)

Stand: 31.12.2026. Die Angaben stammen aus den Verpackungsfotos des Projektinitiators. Die dritte Variante wurde ausgewählt und ist nach Anpassung der Innenringaufnahme in Saltglim montiert und leuchtend fotografiert. Ein Dauer- oder Temperaturtest ist für diese Konfiguration noch nicht dokumentiert.

| Merkmal | Bisher: OSRAM | Erwogen: OSRAM Globe | Ausgewählt: EGLO connect.2 |
| --- | --- | --- | --- |
| Nennleistung | 1,8 W | 5,9 W | 4,9 W |
| Lichtstrom | 250 lm | 806 lm | 360 lm |
| Lichtfarbe | Warmweiß | Warmweiß | 2200–6500 K |
| Abstrahlung | 360° | 360° | 360° |
| Sockel | E27 | E27 | Noch am Typenschild zu bestätigen |
| Energieeffizienzklasse | D | D | Nicht auf dem vorliegenden Foto sichtbar |
| Maße | Nicht dokumentiert | Nicht dokumentiert | Ø 125 × 170 mm |
| Smart-Steuerung | Nicht angegeben | Nicht angegeben | Zigbee, Bluetooth |
| Standby-Leistung | Nicht angegeben | Nicht angegeben | 0,5 W |
| CRI | Nicht angegeben | Nicht angegeben | 80 |
| Nennstrom | Nicht angegeben | Nicht angegeben | 44 mA |
| Lebensdauer | Verpackung: 15 Jahre* | Verpackung: 15 Jahre* | 15.000 h |
| Kaufentscheidung | Bereits im Einsatz | Nicht gewählt | Laut Erfinder 5 € günstiger als OSRAM Globe |

*Die Bedingungen zur Jahresangabe sind auf den vorliegenden Fotos nicht sichtbar.

| OSRAM aktuell | OSRAM Globe | EGLO connect.2 |
| :---: | :---: | :---: |
| <img src="../images/osram-1-8w.jpeg" width="230" alt="OSRAM 1,8 W 250 lm E27"> | <img src="../images/osram-globe-5-9w.jpeg" width="230" alt="OSRAM Globe 5,9 W 806 lm"> | <img src="../images/eglo-connect-4-9w.jpeg" width="230" alt="EGLO connect.2 Verpackungsdaten"> |

## Einbau in Saltglim

<img src="../images/saltglim-connect-globe.jpeg" width="370" alt="Saltglim mit der EGLO Globe-Spiralfilament-LED">

Die Baufassung wurde durch Anpassung der Innenringaufnahme tiefer positioniert, damit die größere Kugel passt. Siehe [Globe-Anpassung](construction.md#61-anpassung-für-globe-leuchtmittel).

## Auswertung

EGLO connect.2 bietet 44 % mehr nominellen Lichtstrom als das bisherige Leuchtmittel, etwa die 2,7-fache Nennleistung und eine größere dekorative Kugelform. Gegenüber der erwogenen OSRAM Globe liegt die Nennleistung um 1 W niedriger, bei deutlich geringerem Lichtstrom. Die Wahl fiel auf EGLO wegen des günstigeren Preises und der Smart-Funktionen.

Die Verpackung nennt Zigbee, Bluetooth, AwoX HomeCONTROL sowie 0,5 W Standby. Home-Assistant-Kompatibilität und tatsächlich verfügbare Entitäten sind noch nicht bestätigt. Die Leuchtmittelsteuerung ist keine Sicherheitseinrichtung; ein abgeschalteter vorgeschalteter Netzschalter unterbricht auch die Versorgung der smarten Elektronik. Herkömmliche externe Dimmer sind laut Verpackung nicht vorgesehen.

Die bisherige thermische Beobachtung beim 1,8-W-Leuchtmittel lässt keine sichere Aussage über das 4,9-W-Modell zu. Für die größere Kugel bleiben die mechanische Eignung der Aufnahme, des Klickverschlusses und der Fangverbindung sowie das thermische Verhalten im Einbauzustand offen.
