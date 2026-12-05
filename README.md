# doc_audit – Lastenhefte und Verträge lokal prüfen, mit Beleg statt Behauptung

doc_audit prüft Lastenhefte, Ausschreibungen und Verträge **komplett auf dem eigenen Rechner**.
Es gibt keinen Upload und keine Cloud, das Dokument verlässt den Rechner nicht.

> Dieses Repository ist ein **Schaufenster**. Es zeigt, was doc_audit kann, mit einem echten Bericht
> und einem echten Selbsttest. Der Quellcode ist nicht öffentlich.

## Das Prinzip: Die KI schlägt vor, Python prüft nach

Sprachmodelle klingen überzeugend, auch wenn sie etwas erfinden. Deshalb glaubt doc_audit dem Modell nichts:

1. **Feste Regeln ohne KI** finden fehlende Pflichtangaben, widersprüchliche Werte, sehr kurze Fristen,
   Vertragsstrafen ohne Obergrenze und unbestimmte Begriffe wie „angemessen“ oder „unverzüglich“.
2. **Ein lokales Sprachmodell** sucht Pflichten, Fristen, Haftung und Anforderungen, jeweils mit
   wörtlichem Zitat, Seite und Absatz.
3. **Die Belegprüfung** sucht jedes Zitat im Originaldokument. Eine Aussage zählt nur, wenn das Zitat
   wörtlich auf der genannten Seite im genannten Absatz steht.

## Ampel

| | Regel-Prüfung (Risiko im Dokument) | KI-Fundstelle (Beleg der Aussage) |
|---|---|---|
| 🔴 | Pflichtangabe fehlt, Widerspruch, Vertragsstrafe ohne Grenze | nicht im Dokument belegbar oder hinzugedichtete Zahl |
| 🟡 | sehr kurze Frist, unbestimmter Begriff, auffällige Klausel | nur sinngemäß vorhanden oder Seite/Absatz falsch |
| 🟢 | – | wörtlich belegt, Seite und Absatz stimmen |

Eine grüne KI-Fundstelle heißt *„die Aussage ist belegt“*, nicht *„die Klausel ist harmlos“*.

## Beispiel: ein frei erfundenes Lastenheft mit eingebauten Fallstricken

Das Testdokument ist ein dreiseitiges Lastenheft für die Wartung einer Kälteanlage. Es ist frei erfunden.
Ergebnis mit `qwen3:14b`: **Gesamtampel ROT**. Gefunden wurden unter anderem:

- Verfügbarkeit **99,9 %** auf Seite 1, aber **99,5 %** auf Seite 3
- Vertragsstrafe von **2 % der Jahressumme pro angefangener Stunde**, **ohne Obergrenze**
- **Kein Gerichtsstand**, **keine Haftungsobergrenze**
- Reaktionszeit 2 Stunden, „angemessene“ Haftung, automatische Vertragsverlängerung

Der vollständige Bericht: [`beispiel/lastenheft_kuehlanlage.pruefung.md`](beispiel/lastenheft_kuehlanlage.pruefung.md)
(dazu die maschinenlesbare Fassung als JSON).

## Selbsttest

36 Prüfungen, davon 4 live mit dem lokalen Modell, alle bestanden:

![Selbsttest](selbsttest.png)

Unter anderem werden falsche Modellantworten simuliert: Eine erfundene Klausel und eine hinzugedichtete
Zahl werden ROT, eine falsche Seitenangabe wird GELB. Dazu kommen Randfälle aus der Praxis: Zeilenumbrüche
mitten im Satz, ausgeschriebene Zahlen („drei Werktage“), Fristen mit Komma („0,5 Stunden“), ein Modell,
das ausfällt oder die Seitenzahl weglässt, und leere Dokumente.

## Weitere Eigenschaften

- Jeder Bericht enthält den SHA-256 des geprüften Dokuments.
- Ein Prüfprotokoll verkettet jeden Eintrag mit dem Hash des vorherigen, nachträgliche Änderungen fallen auf.
- Vorhandene Berichte werden vor dem Überschreiben gesichert.
- Die Regeln stehen in einer Konfigurationsdatei und lassen sich je Branche anpassen, ohne Code zu ändern.

## Grenzen

- Gescannte PDFs ohne Textebene brauchen vorher eine Texterkennung (OCR).
- Das Ergebnis ist eine Vorprüfung und ersetzt keine Rechtsberatung.
- Was das Modell übersieht, erscheint nicht als KI-Fundstelle. Deshalb laufen die festen Regeln immer mit.

## Verwandt

[config-guard-showcase](https://github.com/RubynVedder/config-guard-showcase): dasselbe Prinzip für
Änderungen an Anlagen- und Netzparametern, mit Snapshot und Rollback.

## Kontakt

Interesse an einer Vorführung oder an einer Anpassung für eigene Dokumente? Gern über [LinkedIn](https://www.linkedin.com/in/rubyn-v-442989351/) melden.
