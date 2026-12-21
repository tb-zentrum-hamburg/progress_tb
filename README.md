# ProgressTB

Deutscher Offline-Nachbau des Risikorechners von [periskope.org/tb](https://periskope.org/tb) (PERISKOPE-TB-Modell) im Layout der Marke Hamburg, zur Anwendung im Tuberkulose-Zentrum Hamburg.

Die Datei `index.html` ist eine einzelne, eigenständige Seite und läuft ohne Internetverbindung im Browser. Sie kann direkt geöffnet oder über GitHub Pages bereitgestellt werden.

## Hinweise

- Das Modell gilt nur für Länder mit einer TB-Inzidenz von höchstens 20 pro 100.000 Einwohner und Jahr.
- Die Originalautoren weisen darauf hin, dass der Rechner auf periskope.org nur für Forschungszwecke gedacht ist, da er nicht UKCA-zertifiziert ist (Stand der Originalseite: Version 2.1 vom 13.04.2026).
- Die klinische Beurteilung bleibt immer erforderlich.

## Herkunft und Copyright

Original: periskope.org/tb. Die Rechte am Modell, an den Modellparametern und am Originalrechner liegen bei den Urhebern des Originals. Die WHO-Inzidenzdaten stammen aus dem Replikationscode der Modellautoren.

Literatur: Gupta RK et al. Discovery and validation of a personalized risk predictor for incident tuberculosis in low transmission settings. Nat Med. 2020;26(12):1941–1949. doi: [10.1038/s41591-020-1076-0](https://doi.org/10.1038/s41591-020-1076-0). PMID 33077958.

## Änderungen

| Version | Änderung |
| --- | --- |
| 1.19 | Urheberhinweis: Der Nachbau wurde von Christian Schwarzbach mithilfe von CraftAnything und Claude per Reverse Engineering erstellt (Seitenfuß der Seite, nicht im PDF-Bericht) |
| 1.18 | Bericht wird als PDF (A4, eine Seite) heruntergeladen statt als HTML: Ergebnis, Diagramm, Personen-Grafik, verwendete Angaben, Hinweise und Literatur |
| 1.17 | Fixierung des Ergebnisbereichs per Skript statt per CSS-Sticky, damit sie auch im HP Sure Click Browser funktioniert |
| 1.16 | Ergebnisbereich bleibt beim Scrollen im Bild (sticky, bei kleinen Fenstern mit eigenem Scrollbereich); Fehler aus 1.12 behoben |
| 1.15 | Versionsnummer steht im Seitenkopf neben dem Titel |
| 1.14 | Bei Kontakt = Ja werden die Fragen zu Geburtsland und Einreise ausgeblendet und nicht mehr verlangt (im Modell hat die Kontaktgruppe Vorrang) |
| 1.13 | „Verläufe für 100 Personen“: Felder nur noch rot (TB) oder grün (gesund) |
| 1.12 | Ergebnisbereich scrollt mit der Seite (nicht mehr fixiert); Geburtsland und Einreisedatum sind nicht mehr vorausgefüllt (Auswahl „– bitte wählen –“, Datum leer) |
| 1.11 | Knopf „Alle Eingaben löschen“; das Alter ist nicht mehr vorbelegt (Auswahl „– bitte wählen –“), das QuantiFERON-Feld startet leer |
| 1.10 | Laufende Risikoberechnung: Das Ergebnis wird bei jeder Änderung im Formular sofort aktualisiert, die Schaltfläche „Risiko berechnen“ entfällt |
| 1.9 | Untertitel und Achsenbeschriftung ohne „latent“ (nur „TB-Infektion“) |
| 1.8 | Kopfbereich blau mit weißer Überschrift, Hamburg-Logo rechts im Kopf |
| 1.7 | Layout nutzt die Fensterbreite aus (breiterer Inhaltsbereich, Ergebnisse bleiben bei hohen Fenstern im Blick, zweispaltiger Fußbereich) |
| 1.6 | Schiffsbug bündig am linken Rand (nicht mehr am Inhaltsrand), nach den Vorgaben der Marke Hamburg |
| 1.5 | Schiffsbug vom Kopf in den Fuß verlegt (wie auf den anderen Seiten im Hamburg-Design) |
| 1.4 | Fragen nach unbestimmtem und nach quantitativem QuantiFERON-Ergebnis gestrichen (im Labor immer quantitativ, nie unbestimmt) |
| 1.3 | Hinweise zu Gültigkeitsbereich (höchstens 20 pro 100.000) und Forschungsvorbehalt der Originalautoren ergänzt |
| 1.2 | Vollständige Literaturangabe, Herkunft als Nachbau von periskope.org |
| 1.1 | Abfrage von Testart und Negativkontrolle gestrichen (immer QuantiFERON, Nullwert immer abgezogen) |
| 1.0 | Deutsche Fassung im Layout der Marke Hamburg, umbenannt in ProgressTB |
