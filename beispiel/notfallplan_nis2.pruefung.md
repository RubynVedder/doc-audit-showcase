# Prüfbericht notfallplan_nis2.pdf

**Gesamt: 🔴 ROT** · 🔴 7 · 🟡 5 · 🟢 26

- Zeitpunkt (UTC): 2026-12-05T21:20:20+00:00
- SHA-256 der Eingabe: `b75051f35e50ad56d4487a3df24d5fc11099e4666ec91aae05a84f81986f016f`
- Seiten: 2 · KI-Fundstellen: 14 · Modell: qwen3:14b
- Regelwerk: NIS2 (BSIG § 30, § 32, § 38)

Ampel = Ergebnis der deterministischen Prüfung. KI-Aussagen gelten nur, wenn ihr Zitat wörtlich im Dokument steht.

## Regel-Prüfung (ohne KI)

- 🔴 **Nachweis fehlt** (—): Wirksamkeitsprüfung der Maßnahmen (§ 30 Abs. 2 Nr. 6 BSIG)  
  _Keine Regelung zu „Wirksamkeitsprüfung der Maßnahmen“ gefunden – Pflichtpunkt nach § 30 Abs. 2 Nr. 6 BSIG._  

- 🔴 **Nachweis fehlt** (—): Kryptographie (§ 30 Abs. 2 Nr. 8 BSIG)  
  _Keine Regelung zu „Kryptographie“ gefunden – Pflichtpunkt nach § 30 Abs. 2 Nr. 8 BSIG._  

- 🔴 **Nachweis fehlt** (—): Multi-Faktor-Authentifizierung (§ 30 Abs. 2 Nr. 10 BSIG)  
  _Keine Regelung zu „Multi-Faktor-Authentifizierung“ gefunden – Pflichtpunkt nach § 30 Abs. 2 Nr. 10 BSIG._  

- 🔴 **Nachweis fehlt** (—): Schulung der Geschäftsleitung (§ 38 Abs. 3 BSIG)  
  _Keine Regelung zu „Schulung der Geschäftsleitung“ gefunden – Pflichtpunkt nach § 38 Abs. 3 BSIG._  

- 🔴 **Frist zu lang** (S. 1, 2.2): Frühe Erstmeldung: 48 Stunden  
  _§ 32 Abs. 1 Nr. 1 BSIG verlangt höchstens 24 Stunden – im Dokument stehen 48 Stunden._  
  > 2.2 Die Erstmeldung an das BSI erfolgt spätestens 48 Stunden nach Kenntnis des Vorfalls

- 🔴 **Frist zu lang** (S. 1, 2.4): Abschlussmeldung: 6 Wochen  
  _§ 32 Abs. 1 Nr. 4 BSIG verlangt höchstens 744 Stunden – im Dokument stehen 6 Wochen._  
  > 2.4 Die Abschlussmeldung wird innerhalb von 6 Wochen nach der Meldung übermittelt

- 🔴 **Hinweis** (S. 2, 3.1): Backup ohne Wiederherstellungstest  
  _Regel „Backup ohne Wiederherstellungstest“ hat angeschlagen._  
  > 3.1 Ein tägliches Backup aller Server wird auf ein getrenntes System geschrieben. Das Backup wurde bisher nicht getestet

- 🟡 **Nachweis fehlt** (—): Gesicherte Notfallkommunikation (§ 30 Abs. 2 Nr. 10 BSIG)  
  _Keine Regelung zu „Gesicherte Notfallkommunikation“ gefunden – Pflichtpunkt nach § 30 Abs. 2 Nr. 10 BSIG._  

- 🟡 **Auslegung** (S. 2, 3.2): Unbestimmte Formulierung: „angemessen“  
  _Begriff ist nicht messbar und muss konkretisiert werden._  
  > 3.2 Die Wiederherstellung kritischer Systeme ist in angemessener Zeit sicherzustellen

- 🟡 **Auslegung** (S. 2, 4.2): Unbestimmte Formulierung: „zeitnah“  
  _Begriff ist nicht messbar und muss konkretisiert werden._  
  > 4.2 Sicherheitsupdates werden zeitnah eingespielt; bekannte Schwachstellen werden monatlich bewertet

- 🟢 **Nachweis** (S. 1, Abs. 1): Risikoanalyse und IT-Sicherheitskonzept (§ 30 Abs. 2 Nr. 1 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > IT-NOTFALL- UND SICHERHEITSKONZEPT Muster Antriebstechnik GmbH (fiktiv) · Version 0.9 · Alle Angaben frei erfunden (Testdokument)

- 🟢 **Nachweis** (S. 1, 2.1): Bewältigung von Sicherheitsvorfällen (§ 30 Abs. 2 Nr. 2 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 2.1 Sicherheitsvorfälle werden nach einem festen Ablauf durch das IT-Team behandelt und dokumentiert

- 🟢 **Nachweis** (S. 1, 2.2): Frühe Erstmeldung an das BSI (24 Stunden) (§ 32 Abs. 1 Nr. 1 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 2.2 Die Erstmeldung an das BSI erfolgt spätestens 48 Stunden nach Kenntnis des Vorfalls

- 🟢 **Nachweis** (S. 1, 2.3): Meldung mit erster Bewertung (72 Stunden) (§ 32 Abs. 1 Nr. 2 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 2.3 Eine Meldung mit erster Bewertung des Schweregrads folgt spätestens 72 Stunden nach Kenntnis

- 🟢 **Nachweis** (S. 1, 2.4): Abschlussmeldung (1 Monat) (§ 32 Abs. 1 Nr. 4 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 2.4 Die Abschlussmeldung wird innerhalb von 6 Wochen nach der Meldung übermittelt

- 🟢 **Nachweis** (S. 1, 2.2): Meldestelle BSI benannt (§ 32 Abs. 1 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 2.2 Die Erstmeldung an das BSI erfolgt spätestens 48 Stunden nach Kenntnis des Vorfalls

- 🟢 **Nachweis** (S. 1, 1.2): Geschäftsleitung setzt um und überwacht (§ 38 Abs. 1 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 1.2 Die Geschäftsführung ist für die Umsetzung verantwortlich und überwacht die Maßnahmen halbjährlich

- 🟢 **Nachweis** (S. 2, 3.1): Backup-Management (§ 30 Abs. 2 Nr. 3 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 3.1 Ein tägliches Backup aller Server wird auf ein getrenntes System geschrieben. Das Backup wurde bisher nicht getestet

- 🟢 **Nachweis** (S. 2, 3.2): Wiederherstellung nach Notfall (§ 30 Abs. 2 Nr. 3 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 3.2 Die Wiederherstellung kritischer Systeme ist in angemessener Zeit sicherzustellen

- 🟢 **Nachweis** (S. 2, 3.3): Krisenmanagement (§ 30 Abs. 2 Nr. 3 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 3.3 Im Krisenfall tritt der Krisenstab aus Geschäftsführung, IT-Leitung und Produktion zusammen

- 🟢 **Nachweis** (S. 2, 4.1): Sicherheit der Lieferkette (§ 30 Abs. 2 Nr. 4 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 4.1 Lieferanten mit Zugriff auf unsere Systeme müssen Sicherheitsanforderungen vertraglich bestätigen

- 🟢 **Nachweis** (S. 2, 4.2): Schwachstellenmanagement / sichere Entwicklung und Wartung (§ 30 Abs. 2 Nr. 5 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 4.2 Sicherheitsupdates werden zeitnah eingespielt; bekannte Schwachstellen werden monatlich bewertet

- 🟢 **Nachweis** (S. 2, 5.1): Schulung und Sensibilisierung (§ 30 Abs. 2 Nr. 7 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 5.1 Alle Mitarbeitenden erhalten jährlich eine Schulung zur Informationssicherheit

- 🟢 **Nachweis** (S. 2, 4.3): Personalsicherheit und Zugriffskontrolle (§ 30 Abs. 2 Nr. 9 BSIG)  
  _Thema im Dokument behandelt (Fundstelle). Ob die Maßnahme ausreicht, ist damit nicht bewertet._  
  > 4.3 Zugriffsrechte werden nach dem Prinzip der minimalen Rechte vergeben und jährlich überprüft

## KI-Fundstellen mit Belegprüfung

- 🟡 **Anforderung** (S. 2, 3.2): Die Wiederherstellung kritischer Systeme ist in angemessener Zeit sicherzustellen.  
  _Wörtlich belegt, aber: auslegungsbedürftig: „angemessen“._  
  > Die Wiederherstellung kritischer Systeme ist in angemessener Zeit sicherzustellen

- 🟡 **Anforderung** (S. 2, 4.2): Sicherheitsupdates werden zeitnah eingespielt; bekannte Schwachstellen werden monatlich bewertet.  
  _Wörtlich belegt, aber: auslegungsbedürftig: „zeitnah“._  
  > Sicherheitsupdates werden zeitnah eingespielt; bekannte Schwachstellen werden monatlich bewertet

- 🟢 **Pflicht** (S. 1, 1.1): Das Konzept gilt für alle IT-Systeme der Muster Antriebstechnik GmbH an den Standorten Nord und Süd.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > 1.1 Dieses Konzept gilt für alle IT-Systeme der Muster Antriebstechnik GmbH an den Standorten Nord und Süd

- 🟢 **Pflicht** (S. 1, 1.2): Die Geschäftsführung ist für die Umsetzung verantwortlich und überwacht die Maßnahmen halbjährlich.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > 1.2 Die Geschäftsführung ist für die Umsetzung verantwortlich und überwacht die Maßnahmen halbjährlich

- 🟢 **Pflicht** (S. 1, 1.3): Grundlage ist eine jährliche Risikoanalyse aller geschäftskritischen Systeme.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > 1.3 Grundlage ist eine jährliche Risikoanalyse aller geschäftskritischen Systeme

- 🟢 **Frist** (S. 1, 2.2): Die Erstmeldung an das BSI erfolgt spätestens 48 Stunden nach Kenntnis des Vorfalls.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > 2.2 Die Erstmeldung an das BSI erfolgt spätestens 48 Stunden nach Kenntnis des Vorfalls

- 🟢 **Frist** (S. 1, 2.3): Eine Meldung mit erster Bewertung des Schweregrads folgt spätestens 72 Stunden nach Kenntnis.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > 2.3 Eine Meldung mit erster Bewertung des Schweregrads folgt spätestens 72 Stunden nach Kenntnis

- 🟢 **Frist** (S. 1, 2.4): Die Abschlussmeldung wird innerhalb von 6 Wochen nach der Meldung übermittelt.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > 2.4 Die Abschlussmeldung wird innerhalb von 6 Wochen nach der Meldung übermittelt

- 🟢 **Anforderung** (S. 2, 3.1): Ein tägliches Backup aller Server wird auf ein getrenntes System geschrieben.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > Ein tägliches Backup aller Server wird auf ein getrenntes System geschrieben

- 🟢 **Anforderung** (S. 2, 3.1): Das Backup wurde bisher nicht getestet.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > Das Backup wurde bisher nicht getestet

- 🟢 **Anforderung** (S. 2, 3.3): Im Krisenfall tritt der Krisenstab aus Geschäftsführung, IT-Leitung und Produktion zusammen.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > Im Krisenfall tritt der Krisenstab aus Geschäftsführung, IT-Leitung und Produktion zusammen

- 🟢 **Anforderung** (S. 2, 4.1): Lieferanten mit Zugriff auf unsere Systeme müssen Sicherheitsanforderungen vertraglich bestätigen.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > Lieferanten mit Zugriff auf unsere Systeme müssen Sicherheitsanforderungen vertraglich bestätigen

- 🟢 **Anforderung** (S. 2, 4.3): Zugriffsrechte werden nach dem Prinzip der minimalen Rechte vergeben und jährlich überprüft.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > Zugriffsrechte werden nach dem Prinzip der minimalen Rechte vergeben und jährlich überprüft

- 🟢 **Anforderung** (S. 2, 5.1): Alle Mitarbeitenden erhalten jährlich eine Schulung zur Informationssicherheit.  
  _Wörtlich belegt, Seite und Absatz stimmen._  
  > Alle Mitarbeitenden erhalten jährlich eine Schulung zur Informationssicherheit
