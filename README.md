# Nachteilsausgleich finden

Fragebogen-Tool für Grundschullehrkräfte in NRW. Die Lehrkraft beantwortet Fragen, wählt aus vorgeschlagenen Nachteilsausgleichen aus und erhält die ausgefüllte „Vereinbarung von Maßnahmen zum Nachteilsausgleich“ zum Drucken.

Rechtsgrundlage: § 48a Schulgesetz NRW (Nachteilsausgleich und Notenschutz). Das Tool macht Vorschläge, die Entscheidung trifft die Schulleitung.

Datenschutz: Das Tool fragt keine Namen ab und speichert nichts. Alles bleibt im Browser der Lehrkraft.

## Maßnahmentabelle bearbeiten (für das Prüfteam)

Alle Maßnahmen stehen in der Datei `massnahmen.csv`. Das Tool liest sie bei jedem Öffnen neu ein. Eine Änderung ist etwa eine Minute nach dem Speichern im Tool sichtbar.

So geht es:

1. Auf GitHub die Datei `massnahmen.csv` öffnen.
2. Oben rechts auf den Stift („Edit this file“) klicken.
3. Die Zeile ändern, ergänzen oder löschen.
4. Unten auf „Commit changes“ klicken.

Jede Zeile ist eine Maßnahme. Die Spalten sind durch Semikolons (`;`) getrennt. Ein Semikolon darf deshalb nicht im Text vorkommen.

| Spalte | Bedeutung |
| --- | --- |
| id | Kurzzeichen, eindeutig, z. B. Z1 |
| kategorie | Zeit, Raum und Arbeitsplatz, Hilfsmittel, Aufgabenform und Material, Personelle Unterstützung, Unterstützung im Unterricht oder Grenzfall |
| massnahme | Text, wie er im Tool und im Formular erscheint |
| passt_bei | Erschwernisse, bei denen die Maßnahme vorgeschlagen wird (Liste unten) |
| nicht_wenn_geprueft | Kompetenzen, bei denen die Maßnahme nicht vorgeschlagen wird, weil sie die Leistung ersetzen würde |
| nur_bei_bereich | Maßnahme nur bei diesen Bereichen zeigen (meist leer) |
| hinweis | Grenze oder Hinweis, wird im Tool angezeigt |
| quelle | Herkunft, wird im Tool nicht angezeigt |
| grenzfall | `ja`, wenn die Maßnahme nur mit Warnhinweis gezeigt werden soll |
| typisch_bei | Bereiche, für die die Maßnahme typisch ist |
| formular | Kästchen im Schulformular, z. B. 3.1a. Leer bedeutet: erscheint unter 4. Individuell vereinbarte Maßnahmen |

Mehrere Werte in einer Spalte werden mit Komma getrennt, ohne Leerzeichen.

Erschwernisse: lesen, schreiben, tempo, konzentration, unruhe, ablenkung, struktur, sehen, hoeren, sprechen, koerper, deutsch, rechnen, stress

Kompetenzen: rechtschreiben, lesen, texte, handschrift, rechnen, kopfrechnen, hoerverstehen, sprechen, wortschatz, fach

Bereiche: lrs, rechen, autismus, adhs, sehen, hoeren, koerper, dyspraxie, sprache, emsoz, chronisch, akut, zuwanderung, sonstiges

Formular-Kästchen: 3.1a bis 3.1d (Zeit), 3.2a bis 3.2g (Aufgabenstellung und Material), 3.3a bis 3.3f (Hilfsmittel), 3.4a bis 3.4g (Leistungsnachweise), 3.5a bis 3.5g (Lernumgebung), jeweils in der Reihenfolge des Formulars.

Wenn etwas schiefgeht: Unter „History“ der Datei lässt sich jede frühere Fassung wiederherstellen.
