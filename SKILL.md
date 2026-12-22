---
name: "literaturrecherche"
license: MIT
description: Wissenschaftliche Literaturrecherche über Fachdatenbanken (OpenAlex, Consensus), deutsche und europäische Rechtsquellen und Websuche. Liefert eine kommentierte Quellenliste mit vollständigen Zitationen, DOI, Zugangshinweis, maschinell geprüften Belegen, Retraction-Prüfung, ausgewiesener Suchgüte, Zitationsnetz und auf Wunsch Impactdiagrammen. Einsetzen, wenn nach Quellen, Literatur, Studien, Papers, Fachliteratur, Referenzen oder dem Stand der Forschung gefragt wird ("gib mir Quellen für X", "finde Studien zu Y"), wenn ein Literaturverzeichnis für ein Konzept, Gutachten, eine Stellungnahme oder eine wissenschaftliche Arbeit gebraucht wird, wenn die Rechtsgrundlage eines Vorhabens zu belegen ist (Gesetz, Verordnung, EU-Richtlinie, Rechtsprechung), wenn geprüft werden soll, ob eine Quellenangabe existiert oder zurückgezogen wurde, oder wenn ein Zitations- oder Impactdiagramm gewünscht ist. Nicht für den Beleg einer einzelnen Tatsachenbehauptung und nicht als Rechtsberatung.
---

# Literaturrecherche

Liefert eine belastbare, kommentierte Quellenliste statt einer Handvoll zufälliger Suchtreffer.

Der Kern: Eine Quellenliste ist immer auch eine **Behauptung über die Literaturlage**. Diese Behauptung darf nie auf einer einzigen, ungeprüften Suchanfrage ruhen. Eine Suche ist ein Messinstrument und muss kalibriert werden, bevor man ihre Anzeige glaubt.

Antwortsprache: Deutsch, sofern die Person nicht anders schreibt. Quellen ausdrücklich auch englischsprachig.

**Einordnung des Formats.** Das Ergebnis ist eine Fachrecherche im **Rapid-/Scoping-Format**, kein systematischer Review: ein Sichter, keine Doppelsichtung, Recall nur relativ geprüft, graue Literatur nicht systematisch. Diese Verkürzungen werden in jeder Ausgabe benannt (Garritty et al. 2024, Empfehlung 24). Methodische Grundlagen mit geprüften DOIs: `references/methodenquellen.md`.

## Abdeckung und Grenzen

Diese Übersicht auf Nachfrage wiedergeben, ihre Grenzen in jeder Ausgabe benennen.

| Bereich | Woher | Güte |
|---|---|---|
| Internationale Literatur mit DOI | OpenAlex (~270 Mio. Werke, aggregiert Crossref, PubMed, arXiv, DOAJ, Repositorien) | hoch, filterbar, maschinell prüfbar |
| Zweiter Entdeckungsweg auf dieselbe Literatur | Consensus, semantische Rangfolge über einen anders gebauten Index | hoch für Auffinden, keine Mengenaussagen |
| Fremdsprachige Zeitschriftenliteratur, auch deutsche | OpenAlex über Schlagwörter und Sprachfilter | mittel – vorhanden, aber schwächer erschlossen |
| Zitationsbeziehungen, Verlauf, Perzentile | OpenAlex | hoch |
| Prüfung bibliographischer Angaben | OpenAlex `resolve_references` | hoch für DOI-Literatur, **untauglich für graue Literatur** |
| Rücknahme- und Korrekturstatus | OpenAlex, Scholar Gateway | hoch für DOI-Literatur |
| Freie Volltextfundorte | OpenAlex (OA-Fundort) | gut |
| Gesetze, Verordnungen, EU-Richtlinien, Rechtsprechung, Gesetzesmaterialien | Rechtsquellen, Spur 2 | hoch für geltendes Recht; Fassung immer mitnennen |
| Deutsche Reihen, Behördenberichte, Sammelbände, Hochschulschriften **ohne DOI** | Websuche, Spur 3 | mittel – auffindbar, nicht systematisch erschließbar |

**Nicht abgedeckt:** Kommentarliteratur und untergesetzliche Regelwerke (Verwaltungsvorschriften, Erlasse, technische Regelwerke, Förderrichtlinien); verbindliche Rechtsauslegung – der Skill findet und zitiert Normen, er legt sie nicht aus; Zitationsabsicht (zustimmend/widersprechend – braucht einen kostenpflichtigen Dienst); systematische Erschließung der grauen Literatur; nicht digitalisierte Bestände; Volltexte hinter Bezahlschranken (der Skill nennt den Beschaffungsweg, er beschafft nicht); Vollständigkeit im Sinne eines systematischen Reviews.

**Weitere Fachdatenbanken lohnen meist nicht** – OpenAlex aggregiert Crossref, PubMed, arXiv und DOAJ bereits, und ein eigener PubMed- oder arXiv-Zugang bringt für Fragen außerhalb von Medizin und Physik nichts hinzu. Echten Zugewinn bringen nur vier Richtungen: Rechtsquellen, ein zweiter Entdeckungsweg über einen anders gebauten Index, Katalogdienste für Literatur ohne DOI und ein Dienst mit Zitationsabsicht. Begründung: `references/einrichtung.md`.

## Schritt 0: Dienste einordnen und gezielt laden

Nicht alle verfügbaren Dienste bei jeder Frage laden. Eine lange Werkzeugliste verschlechtert die Auswahl und verbraucht Kontext, der für die Auswertung gebraucht wird. Aber die Auswahl läuft **nicht über das Fachgebiet** – sie läuft über zwei Eigenschaften der Dienste und über Merkmale der Frage.

### Die zwei Achsen

**Achse 1 – Geltungsbereich.** Wofür ist der Dienst zuständig?

| Art | Erkennbar daran | Beispiele |
|---|---|---|
| **universal** | deckt alle Fächer ab | OpenAlex, Consensus |
| **fachlich gebunden** | ein Fachgebiet | PubMed (Biomedizin), arXiv (Physik, Mathematik, Informatik) |
| **verlagsgebunden** | ein Verlagskorpus | Scholar Gateway |
| **rechtsraumgebunden** | eine Jurisdiktion | deutsche und EU-Rechtsdienste; Dienste für andere Rechtsräume |
| **kein Literaturdienst** | Karten, Geodaten, Projektverwaltung | gehören nicht in diesen Skill, auch wenn sie angebunden sind |

**Achse 2 – Funktion.** Was liefert er? Entdeckung · Metadaten und Zitationen · Volltext · Normtext · Prüfung bibliographischer Angaben. Zwei Dienste mit gleicher Funktion sind erst dann redundant, wenn auch ihr Geltungsbereich und ihr Zugriffsweg gleich sind.

### Die Auswahlregel

**Universale Entdeckungsdienste werden nicht gefiltert.** Ihr Unterschied ist der **Zugriffsweg** – boolesche Suche mit Filtern gegen semantische Rangfolge –, nicht das Fach. Wer sie thematisch auswählt, bekommt genau den blinden Fleck zurück, den der zweite Weg aufdecken soll: In einem Testlauf fand der semantische Weg Arbeiten, die eine ausgereizte boolesche Suche verfehlt hatte, und widerlegte damit eine Lückenaussage. Auf der vollen Stufe also immer beide.

**Gebundene Dienste werden gefiltert**, und zwar nach Merkmalen der Frage, nicht nach ihrem Thema:

| Merkmal der Frage | Dann laden |
|---|---|
| immer | universale Entdeckung, Metadaten und Zitationen, Prüfung |
| hat eine rechtliche Dimension – Genehmigung, Haftung, Vertrag, Zulassung, Förderung | Rechtsdienste **des betroffenen Rechtsraums** |
| betrifft Menschen, Medizin, Arzneimittel, Toxikologie, Zoonosen | biomedizinischen Dienst |
| betrifft Physik, Mathematik, Informatik, quantitative Methoden | fachgebundenen Preprint-Dienst |
| Volltext einer bestimmten Arbeit nötig | Volltextdienst des jeweiligen Verlags oder Repositoriums |
| „ist das umstritten", „wie wurde das aufgenommen" | Dienst mit Zitationsabsicht, falls vorhanden |

Dieser Schnitt ist **fachunabhängig**: Er funktioniert für eine historische, eine medizinische und eine technische Frage gleichermaßen, weil er nach dem fragt, was die Frage braucht, und nicht nach einem Fachregister.

Vor dem Laden den Rechtsraum bestimmen, nicht voraussetzen. „Rechtsfrage" heißt nicht automatisch deutsches Recht. Gibt es für den betroffenen Rechtsraum keinen Dienst, das sagen und auf amtliche Quellen verweisen.

### Was in dieser Sitzung vorhanden ist

Dienste sind oft nicht vorgeladen. Mit einer Werkzeugsuche laden – aber nur das, was die Auswahlregel verlangt, und in **einer** Suchanfrage:

- `openalex literature citations keywords` – universale Entdeckung, Metadaten, Zitationen, Prüfung
- `consensus search papers` – zweiter Entdeckungsweg, semantisch
- `legal legislation court decisions` – Rechtsdienste
- `pubmed biomedical articles` – biomedizinischer Dienst
- `scholar full text passages` – Volltextpassagen aus einem Verlagskorpus

Das Rückgrat, falls vorhanden, ist OpenAlex: `search_works` (Stichwort, semantisch, Abfragesprache, `preview` für Mengen), `find_keywords` und `keyword_search` (kontrolliertes Vokabular, mit gemessenen Teilmengen), `get_work` (Werkdatensatz, Zitationen pro Jahr, OA-Fundort, Perzentil), `resolve_references` (bis 25 Angaben prüfen), `list_citations` (zitierend, zitiert, verwandt), `group_works` (Sondierung).

**Betriebsregeln einzelner Dienste.** Manche verlangen eine eigene Zitierweise im Antworttext und einen wörtlich zu übernehmenden Hinweis am Ende; der kommt dann ganz zum Schluss, nach der Recherchebasis, während die Quellen im Format unten geführt werden. Manche haben Rate-Limits – dann höchstens drei Abfragen auf einmal und bei Abweisung warten. Manche laufen über den Rechner der Person; antworten sie nicht, ist er nicht erreichbar, und dann wird nichts aus dem Gedächtnis behauptet. Filter nur setzen, wenn die Person danach fragt.

**Fehlt jede Fachdatenbank**, allein mit Websuche arbeiten, das in der Recherchebasis ausdrücklich sagen und keine Datenbankabfrage vortäuschen.

## Die drei Spuren

Jede Spur erschließt einen eigenen Literaturkörper. Keine ersetzt eine andere.

**Spur 1 – Fachdatenbanken.** Literatur mit DOI, filterbar, mit Zitationsbeziehungen und Integritätsdaten. Zwei Zugriffswege: boolesche Suche mit Filtern über OpenAlex, semantische Rangfolge über Consensus. Auf der vollen Stufe **beide**, weil sie unterschiedliche Arbeiten finden. Blind für Veröffentlichungen ohne DOI.

**Spur 2 – Rechtsquellen.** Gesetze, Verordnungen, Richtlinien, Rechtsprechung, Gesetzesmaterialien. Bei rechtlich gebundenen Fragen – Zulassungen, Haftung, Verträge, Förderung – ist das **keine Ergänzung, sondern die tragende Spur**: Ein Gutachten steht oder fällt mit der zutreffenden Norm in der geltenden Fassung, nicht mit einem Zeitschriftenaufsatz.

**Zuerst den Rechtsraum bestimmen**, dann den Dienst wählen – übernationales Recht, Bundes- oder Zentralstaatsebene, Gliedstaat, dann Rechtsprechung. Welcher Rechtsraum gilt, ergibt sich aus Standort, Vorhabensträger und Verfahrensart, nicht aus der Sprache der Frage. Fehlt für diesen Rechtsraum ein Dienst, das sagen und auf amtliche Quellen verweisen statt den Rechtsstand aus dem Gedächtnis zu behaupten. Vorgehen und Fallstricke: `references/rechtsquellen.md`.

**Spur 3 – Websuche.** Deutsche Reihen, Behördenberichte, Sammelbände, Hochschulschriften, Projektberichte, technische Regelwerke. In angewandten Fächern der praxisrelevanteste Teil der Fachliteratur.

Wer nur Spur 1 fährt, liefert eine formal makellose Liste, die für ein deutsches Gutachten unbrauchbar ist. Wer die Rechtsspur bei einer Rechtsfrage auslässt, liefert Literatur statt Grundlage. Wer nur Spur 3 fährt, verliert Präzision, Zitationsdaten und jede maschinelle Prüfung.

**Stille Rechtsfrage.** Fragt jemand, wie man etwas anlegt, baut, herstellt, verändert, besetzt oder beseitigt (Kleingewässer anlegen, Fische besetzen, Graben verlegen), steckt darin fast immer eine Zulassungsfrage, auch wenn sie nicht gestellt wird. Dann Spur 2 auch auf der kompakten Stufe fahren: Bundesnorm (Tatbestand und Zulassungsart) **plus Öffnungsklausel und Landesausnahme**. Beispiel aus dem deutschen Wasserrecht: § 2 Abs. 2 WHG erlaubt den Ländern, kleine Gewässer von untergeordneter Bedeutung auszunehmen, und Landeswassergesetze machen davon Gebrauch. Ohne den Landesschritt ist die Antwort falsch, obwohl jede zitierte Norm stimmt.

Welche Spuren Pflicht sind, richtet sich nach der Frage: **Spur 1 und 3 immer auf der vollen Stufe, Spur 2 immer dann, wenn die Frage einen Rechtsbezug hat** – und das hat sie bei verwaltungsnahen Fragen fast immer.

## Aufwand und Rechercheprinzip

Zwei Festlegungen, beide in einem Halbsatz mitteilen.

**Stufe:**

| Stufe | Auslöser | Umfang |
|---|---|---|
| **kompakt** | „ein paar Quellen zu X" | 2–3 Datenbankabfragen, 2–4 Websuchen, 4–6 Quellen |
| **voll** | „Literatur für Konzept/Gutachten", „Stand der Forschung" | Vorab-Klärung, Sondierung, Kalibrierung, 6–12 Quellen, Zitationsnetz |
| **prüfend** | „stimmt diese Angabe", „ist das zurückgezogen" | `resolve_references`, `get_work` |
| **Rezeption/Impact** | „wie wurde das aufgenommen", „zeig den Impact" | Zitationsverlauf und Netz als Hauptergebnis |

**Rechercheprinzip** – die etablierte Unterscheidung, zwischen den Polen liegt ein Kontinuum:

- **sensitiv**: breit, viele Begriffe, wenige Grenzen. Mehr Treffer, mehr Durchsicht, geringes Risiko, etwas zu verpassen. Für Konzepte, Gutachten, Stand der Forschung.
- **spezifisch**: eng, Kernbegriffe, starke Filter. Wenige Treffer, wenig Durchsicht, höheres Risiko. Für eine schnelle Orientierung.

Im Zweifel die kompakte Stufe mit spezifischem Prinzip und am Ende anbieten, sensitiv nachzufahren.

## Arbeitsteilung und Tokenverbrauch

**Grundsatz: Subagents sparen keine Token, sie kosten mehr.** Jeder Subagent lädt Systemanweisungen und Werkzeuge neu. Gemessen: rund 90.000–100.000 Token je Subagent, fast unabhängig von der Arbeitsmenge (Prüfer mit 2 Aufrufen 91.000, mit 5 Aufrufen 99.000; Spur 3 mit 13 Aufrufen 138.000, auf 6 Aufrufe begrenzt immer noch 120.000 – dann aber ohne Seitenabrufe und nur noch mit Belegstufe C). Obergrenzen senken also kaum die Kosten, wohl aber die Qualität.

**Standard – alles im Hauptagenten,** auf allen Stufen und für alle Spuren. Titelabgleich und Kernaussagen-Stichprobe (Schritt 9) sowie Regionalisierung (Schritt 6a) gelten trotzdem; die Stichprobe kostet kaum etwas, weil die Abstracts meist schon vorliegen.

**Ausnahme auf jeder Stufe – der Normprüfer:** Nennt die Ausgabe Paragraphen oder Entscheidungen, prüft ein Subagent mit **kleinem Modell** Fundstelle **und** Inhalt: erst die Bestandsprüfung des Rechtsdienstes (z. B. `zitate_pruefen`, Rechtsraum angeben) über alle Rechtsaussagen in einem Aufruf, dann den Normtext aller Normen in einem Aufruf. Rückgabe als Tabelle Nr · Fundstelle ok · Inhalt ok · Stand · Bemerkung. Gemessen: 3 Aufrufe, rund 100.000 Token; deckte zwei unvollständige Wiedergaben auf (fehlende Erheblichkeitsschwelle, fehlende fließende Gewässer). Gemeldete Unvollständigkeiten vor der Ausgabe korrigieren. Ohne Subagent-Werkzeug oder auf Wunsch „ohne Subagent“ prüft der Hauptagent die Normen in einem eigenen Durchgang nach Weg B (unten) und weist das im Bericht aus.

**Zweite Ausnahme – die Endkontrolle bei Gutachten.** Bei Zweck **Gutachten, Stellungnahme oder wissenschaftliche Arbeit** auf der vollen Stufe ist eine falsche DOI oder Zahl teurer als die Token. Für die Endkontrolle (Schritt 9: Belegprüfung und Kernaussagen-Stichprobe in einem Auftrag) gibt es zwei Wege mit demselben Prüfauftrag (unten):

| | Weg A – mit Subagent | Weg B – ohne Subagent |
|---|---|---|
| Wer prüft | Subagent mit **kleinem Modell** | Hauptagent in einem eigenen Prüfdurchgang |
| Stärke | unabhängiger Blick: Wer die Liste nicht erstellt hat, bewertet sie nicht wohlwollend | keine Grundlast von rund 90.000 Token; läuft auch dort, wo Agenten nicht freigeschaltet sind |
| Ausweis im Bericht | „Prüfer-Subagent, kleines Modell" | „Hauptagent (ohne Subagent)" |

**Wahl des Wegs** – nicht nachfragen:
- **Weg B**, wenn kein Subagent-Werkzeug vorhanden ist, Agenten im System nicht freigeschaltet sind oder der Nutzer „ohne Subagent" bzw. „ohne Agenten" sagt.
- **Weg A**, wenn der Nutzer „mit Subagent" bzw. „mit Prüfer" sagt – oder ohne Vorgabe, sofern das Subagent-Werkzeug vorhanden ist.
- Bei allen anderen Zwecken bleibt die Endkontrolle ohnehin beim Hauptagenten (Standard oben).

**Weg B im Einzelnen** – damit der fehlende fremde Blick ausgeglichen wird:
- Erst prüfen, wenn die Liste fertig ist – als abgeschlossener eigener Durchgang, nicht nebenbei während der Suche.
- Haltung umkehren: Jede Angabe gilt als verdächtig, bis das Werkzeug sie in diesem Durchgang bestätigt. Nichts aus der Erinnerung an die eigene Suche als geprüft werten.
- Denselben Prüfauftrag wie Weg A abarbeiten und das Ergebnis in denselben zwei Tabellen ausgeben.

**Prüfauftrag** (Weg A: an den Subagenten, Weg B: an sich selbst) – nur, was nötig ist:
- je Quelle Erstautor, Jahr, Titel, DOI; Prüfung in **einem** `resolve_references`-Aufruf mit Titelabgleich und Rücknahmestatus;
- für höchstens drei Kernquellen je eine Aussage mit Zahl, geprüft per `get_work` nur gegen das Abstract;
- Rückgabe ausschließlich als zwei Tabellen (bestätigt / FALSCH / unsicher / ZURÜCKGEZOGEN; gedeckt / nicht gedeckt / nicht prüfbar mit Wert laut Abstract) und die Zahl der Aufrufe.

Spur 1 bleibt ohnehin beim Hauptagenten: Was der zweite Entdeckungsweg findet, korrigiert die boolesche Anfrage; getrennt reißt diese Rückkopplung ab.

> Gemessen in einem Testlauf: Der Prüfer erkannte in einem Durchlauf mit 5 Aufrufen eine falsche DOI (Datenbank meldete `exact`) und eine falsch wiedergegebene Prävalenz (35 % statt 22,5 %).

## Arbeitsablauf

### 1. Vorab klären – aber nur, wenn es die Suchanfrage ändert

„Beweidung" kann heißen: Methodenpapiere für ein Monitoring, zitierfähige Belege für ein Gutachten, Referenzzustände für ein Leitbild. Das sind **drei verschiedene Suchen**.

Stelle höchstens **drei Fragen**, als Auswahlfragen, ausdrücklich überspringbar – und nur solche, deren Antwort die Suchanfrage oder die Filter tatsächlich verändert:

- **Zweck** (Konzept · Gutachten/Stellungnahme · wissenschaftliche Arbeit · eigener Wissensaufbau) → steuert Rechercheprinzip, Beleghärte, Zitierstil.
- **Räumlicher oder rechtlicher Bezug** (Bundesland · Staat · Großregion · weltweit) → steuert Spur 2 und den Sprachanteil.
- **Was schon vorliegt**: zwei bis drei bekannte Arbeiten oder ein vorhandenes Literaturverzeichnis → das sind die Prüfsteine für Schritt 5. Diese Frage ist die wertvollste.

Keine Fragen stellen, wenn der Auftrag eindeutig ist, auf der kompakten Stufe, oder wenn niemand antworten kann. Dann die naheliegendste Lesart nehmen und **sagen, welche**.

### 2. Suchkomponenten festlegen

Zerlege das Thema in **Komponenten**, nicht in beliebige Achsen. Zwei Regeln entscheiden über den Erfolg:

**Regel 1 – Aufzählbarkeit.** Eine Komponente taugt nur, wenn ihre Synonyme vollständig aufzählbar sind. Lässt sich das nicht (Beispiele: „interdisziplinär", „naturnah", „nachhaltig"), **fliegt die Komponente raus** und wird erst bei der Durchsicht der Treffer angewandt.

**Regel 2 – keine erzwungene Wirkungskomponente.** Gegenstand, Maßnahme und Standort stehen in Titeln und Abstracts; **Wirkungen und Ergebnisse stehen dort oft nicht**. Eine Outcome-Komponente als Pflichtbedingung kostet massiv Treffer.

> Gemessen am Thema Beweidung in Bergbaufolgelandschaften: Mit erzwungener Wirkungskomponente (vegetation OR succession OR „plant diversity") **75 Treffer**. Ohne sie, bei gleichen übrigen Begriffen und ergänzten Schreibvarianten: **498 Treffer** – und die methodisch passendste Arbeit, die vorher gar nicht auftauchte, auf Platz 1. Die Trefferzahl sank um rund 85 %, und die Schlüsselarbeit fehlte. Das entspricht Cochrane Handbook 4.4.2: Outcome-Begriffe nicht als Pflichtbedingung.

Also: zwei, höchstens drei Pflichtkomponenten. Alles Weitere ist Filter oder Sortierkriterium, nicht Suchbedingung.

| Komponente | Deutsch | Englisch |
|---|---|---|
| Maßnahme | Beweidung, Ganzjahresbeweidung, Megaherbivore, Auszäunung | grazing, livestock grazing, large herbivores, grazing exclusion |
| Standort | Bergbaufolgelandschaft, Kippe, Halde, Tagebau | post-mining, spoil heap, reclaimed mine, opencast, colliery |

Vertiefung, Schreibvarianten und Anfrageformen je Werkzeug: `references/suchstrategie.md`.

### 3. Sondieren (volle Stufe)

Mit `group_works` die Literaturlage vermessen, bevor Quellen gesammelt werden: Menge insgesamt, Verteilung über die Jahre, Länder, Zeitschriften.

Das kostet eine Abfrage und verändert alles Weitere: Bei 40 Treffern sieht die Strategie anders aus als bei 4.000, und die Aussage „dazu gibt es kaum Literatur" wird belegbar statt behauptet.

### 4. Kalibrieren – zwei bis drei Varianten, dann entscheiden

**Nie mit einer einzigen Anfrage weiterarbeiten.** Fahre im Vorschaumodus (nur Mengen, kaum Kosten) mindestens zwei Varianten:

1. **eng**: Kernbegriffe, Pflichtkomponenten, ohne Varianten.
2. **weit**: dieselben Komponenten plus alle Schreibvarianten und Synonyme.
3. optional **mit Vokabular**: zusätzlich die Schlagwörter der Datenbank (Schritt 5).

Vergleiche die Mengen. **Weichen sie um mehr als das Dreifache ab, weißt du über das Feld noch nichts** – dann ist die Formulierung instabil, und es gilt die weite oder eine mittlere. Das Mengenverhältnis misst die **Empfindlichkeit der Formulierung, nicht den Recall**: Mehr Treffer können auch Rauschen sein; wie viele *relevante* Arbeiten fehlen, zeigt nur der Recall-Test (Sampson et al. 2006). Die Dreifach-Schwelle ist eine eigene Heuristik, keine Norm. Einstellige Präzision ist normal (Sampson et al. 2011: Median 2,9 % in systematischen Reviews). Die Spanne gehört in die Ausgabe: Sie ist selbst eine Aussage über die Belastbarkeit.

**Die Dreifach-Regel nicht mechanisch anwenden.** Eine große Spanne kann auch heißen, dass die weite Variante durch Allerweltsbegriffe ("disease", "temperature", Oberbegriffe wie "salmonid") verrauscht ist. Deshalb vor der Wahl von jeder Kandidatenvariante eine **Zufallsstichprobe** ziehen (`preview` mit `preview_sample: random`, 10 Werke, `rerank: false`) und die Präzision schätzen: Wie viele der zehn gehören wirklich zum Thema? Gewählt wird die Variante mit der größten Treffermenge bei noch brauchbarer Präzision (Faustwert: mindestens 5 von 10). Fällt die Präzision der weiten Variante darunter, den rauschenden Begriff benennen und entfernen statt die enge Variante zu nehmen. Lange boolesche Anfragen nacheinander senden, nicht parallel – der Dienst drosselt sie.

> Gemessen: eng 28, mittel 166, weit 707. Nach der Dreifach-Regel hätte die weite gewonnen; ihre Stichprobe traf 1–2 von 10 (Milchsäurebakterien, Fischimpfstoffe, Barsch-Viren), die der mittleren 6 von 10. Gewählt: die mittlere.

Dann eine Variante wählen, die Wahl begründen und benennen, was dabei herausfällt.

**PRESS-Selbstcheck vor der Ausführung** (McGowan et al. 2016), je Punkt ein Satz in den Arbeitsnotizen: (1) Frage richtig in Komponenten übersetzt? (2) Boolesche Logik und Klammern richtig? (3) Schlagwörter geprüft? (4) Freitext mit Synonymen, Schreibvarianten, beiden Sprachen? (5) OQL vorab mit `check_oql` (kostenlos) geprüft? (6) Filter und Grenzen begründet?

### 5. Bekannte Treffer prüfen – der Recall-Test

Bilde eine **Prüfmenge** bekannter relevanter Arbeiten, möglichst **unabhängig** von den durchsuchten Quellen gewonnen (Vorlage der Person, Literaturverzeichnis eines Reviews, deutsche Praxisliteratur; CEE Guidelines 4.2.5). Ziel mindestens fünf; zwei bis drei sind ein Notbehelf und so zu benennen. Wenn möglich teilen in Entwicklungs- und Validierungsmenge, die Validierungsmenge erst nach Fertigstellung der Anfrage prüfen (Hausner et al. 2012). **Zuerst den Indexstatus** je Arbeit prüfen (`resolve_references` oder `get_work`): Nicht indexierte Arbeiten kann keine Anfrage finden, sie gehen nicht in den Nenner. Dann prüfen, ob die gewählte Anfrage die indexierten Arbeiten **findet** (OQL mit Einschränkung auf ihre IDs). Ausgabe: x von y im Index, davon z gefunden.

- **Findet sie sie** → die Anfrage trägt.
- **Findet sie sie nicht** → die Anfrage ist kaputt. Nicht weiterarbeiten, sondern den Grund suchen: fehlendes Synonym, zu strenge Phrase, erzwungene Komponente. Dann korrigieren und erneut prüfen.

Das ist der etablierte Weg (relativer Recall) und der einzige, der einen systematischen Suchfehler auffliegen lässt, bevor er zum Befund wird. Gibt es keine bekannten Arbeiten, lässt sich der Test nicht fahren – dann gehört das in die Suchgüte-Zeile.

### 6. Suchen

**Spur 1, erster Weg – OpenAlex:** gewählte Variante ausführen; zusätzlich **semantische Suche** mit der Forschungsfrage als ganzem Satz. Vielversprechende Treffer per `get_work` nachladen. `list_citations` für Vorwärts- und Rückwärtsverfolgung; das **ergänzt** die Textsuche, ersetzt sie aber nicht: OpenAlex erfasst Referenzen auf nicht indexierte Werke systematisch unvollständig (Culbert et al. 2025), und auch gute Zitationssuchen finden nicht alle relevanten Studien (Belter 2015). Iterativ arbeiten (Wohlin 2014), höchstens zwei bis drei Runden; vorwärts bei vielen Zitierenden zusätzlich nach `publication_date` sortieren.

**Abbruchregel** (Cochrane Handbook 4.4.11; CEE 4.2.11): Eine Suchlinie (Schneeball, Websuche, Variantenausbau) endet, wenn **zwei aufeinanderfolgende Runden keine neuen relevanten Treffer** bringen. Feste Trefferzahlen sind kein Abbruchgrund. Die angewandte Regel in die Suchgüte.

**Spur 1, zweiter Weg – Consensus:** dieselbe Forschungsfrage als ganzer Satz, in Fachsprache. Pflicht auf der vollen Stufe, und zwar **nachdem** die OpenAlex-Suche steht: Was hier auftaucht und dort fehlte, ist der Beleg dafür, wo die boolesche Anfrage blind war. Taucht Wichtiges auf, nicht einfach hinzufügen, sondern **die OpenAlex-Anfrage nachziehen** und notieren, welcher Begriff gefehlt hat – sonst bleibt der Fehler in der Anfrage und damit in jeder Mengenaussage.

**Bei fachübergreifenden Fragen die Brücke direkt abfragen.** Berühren sich zwei Fachdiskussionen, suche gezielt Arbeiten, die **die Leitarbeit der einen Seite zitieren und die Begriffe der anderen führen**. Das findet die Verbindungsarbeiten, auf die keine Stichwortsuche kommt. Keine Aussage über getrennte oder verbundene Stränge ohne diese Abfrage: Referenzlisten der Ausgangsarbeiten allein belegen das nicht.

**Spur 2 – Rechtsquellen**, wenn die Frage einen Rechtsbezug hat. Von oben nach unten: EU-Recht, Bundesrecht, Landesrecht, dann Rechtsprechung. Normen immer mit Fassung und Stand, nie aus dem Gedächtnis. Vorgehen, Reihenfolge und die Fallstricke der einzelnen Dienste: `references/rechtsquellen.md`.

**Google Scholar** nur ergänzend für graue Literatur, nie als Hauptsuchsystem (Gusenbauer & Haddaway 2020); Sichtungsumfang dokumentieren (Haddaway et al. 2015).

**Spur 3 – Websuche:** deutsche Fachliteratur, Behörden, Hochschulschriften, Projektberichte; Rückwärts-Schneeball über Literaturverzeichnisse zentraler Sammelbände. Einstiegspunkte: `references/fachgebiete.md`.

**Sprachquote.** Die Websuche hat keinen Sprachparameter – die Treffersprache entsteht allein aus den Begriffen. Mindestens ein Drittel der Websuchen deutsch, mindestens ein Drittel englisch, kompakt je zwei. Für bibliographische Websuchen das gründliche Suchwerkzeug nutzen, nicht die schnelle Variante.

### 6a. Regionalisieren – wenn die Frage einen Raumbezug hat

„Auf unser Bundesland übertragen", „für unser Gebiet": Die internationale Literatur deckt die Region meist nicht ab. Ohne eigenen Schritt kommen die regionalen Funde nur zufällig. Raster, in dieser Reihenfolge:

1. **Landesbehörden und -reihen** des Raums: Fachämter, Schriftenreihen, Monitoring- und Jahresberichte, Untersuchungsämter, Klimafolgen-Monitoring.
2. **Projekte regionaler Akteure**, ausdrücklich auch der **eigenen Organisation** der Person, sofern bekannt; dazu Hochschulen, Verbände, Pressemitteilungen von Landesportalen.
3. **Analogräume**: derselbe Naturraum, dasselbe Einzugsgebiet oder Gebirge jenseits der Landes- oder Staatsgrenze – auch fremdsprachig. Sie sind oft die beste Übertragungsquelle und gehören in die Kernquellen, mit Hinweis auf die Übertragbarkeit.
4. **Hochschulschriften** mit Raumbezug.

In der Datenbank den Raum als dritte, **nicht erzwungene** Komponente testen (Regionsnamen, Einzugsgebiet, Gebirge, Staat) und die Zahl festhalten. Findet sich nichts, ist das eine belegte **Regionallücke** und gehört mit dieser Zahl in die Einschätzung.

**Projektdatenbanken des Bundes** als eigener Rasterpunkt: BLE-Projektdatenbank, UBA/UFOPLAN, DBU, Bundesprogramm Biologische Vielfalt. Bundesweite Projekte haben oft Probestellen in der gesuchten Region, ohne dass der Regionsname im Titel steht (gemessen: ein Bundesprojekt zur Populationsgenetik mit Probestellen in der gesuchten Region, das keine Datenbanksuche fand). Den Projektsteckbrief nach Gewässer- oder Ortsnamen durchsuchen.

**Landesberichte auf Lücken lesen.** Ein Monitoringbericht, der eine Frage ausdrücklich nicht behandelt (z. B. keine Aussage zur Genetik), belegt die Regionallücke besser als eine leere Datenbanksuche.

Umfang: voll höchstens 6 Websuchen und 2 Seitenabrufe für diesen Schritt, kompakt 2 Websuchen nach Punkt 1 und 3. **Die wichtigste regionale Quelle selbst aufrufen** – ohne Seitenabruf bleibt alles Belegstufe C.

### 6b. Aufzählungen und Teilfragen getrennt abdecken

Nennt die Frage mehrere Gegenstände (mehrere Arten, Gebiete, Maßnahmen) oder zwei Themen, verdeckt eine gemeinsame OR-Anfrage die Lücken einzelner Elemente.

1. **Teilfragen** getrennt suchen, je mit eigener Anfrage und eigener Stichprobe.
2. **Abdeckungsmatrix** für Aufzählungen: je Element eine Vorschauabfrage (`preview`, `rerank: false`), Zahl festhalten. Gemessen: zwei Arten gut belegt, eine dritte mit 1 Treffer, eine vierte mit 0 – in der gemeinsamen Liste nicht sichtbar.
3. **Zielkonflikte zwischen Teilfragen** benennen (z. B. Fischbesatz gegen Amphibienschutz im selben Kleingewässer) – als eigener Punkt in die Einschätzung.

### 7. Modellvergebene Schlagwörter (volle Stufe, sensitives Prinzip)

Die Datenbank verschlagwortet Werke – **durch ein Sprachmodell, nicht durch einen Thesaurus**; rund 11 % der Werke haben laut OpenAlex-Hilfe keine Schlagwörter. Der Vergleich mit MeSH oder einer Scope Note trägt daher nur begrenzt. Diese Schlagwörter greifen **auch bei anderer Wortwahl, anderer Sprache und fehlendem Abstract** – damit erreichen sie einen Teil der fremdsprachigen Literatur, den Freitext verfehlt.

1. `find_keywords` mit Themenbeschreibung und den Hauptbegriffen je Komponente.
2. **Jedes Schlagwort an seinen meistzitierten Titeln prüfen.** Falschfreunde sind häufig: im Test lieferte die Suche nach „grazing" das Schlagwort `zooplankton-grazing`. Nur behalten, was die Komponente wirklich meint – das entspricht dem Lesen einer Scope Note.
3. `keyword_search` mit Freitext **und** Schlagwörtern je Komponente. Es meldet, wie viel die Schlagwörter zusätzlich bringen und zieht Stichproben.

Gemessen: +6 % Treffer, bei sichtbar fallender Präzision. Also kein Automatismus – nutzen, wenn sensitiv gesucht wird oder fremdsprachige Literatur wichtig ist, sonst weglassen und das sagen.

### 8. Integrität prüfen

**Für jede Quelle mit DOI und jede Norm verpflichtend.** Achtung: `search_works`, `list_citations`, `group_works`, `analyze_works` und `keyword_search` blenden Zurückgezogenes **standardmäßig aus** – die Prüfung läuft deshalb über `resolve_references` (Feld `retracted`) und `get_work`; auf der prüfenden Stufe und bei Netzanalysen `include_retracted: true` setzen und in der Recherchebasis vermerken, dass Zurückgezogenes aus Mengen ausgeschlossen war. Korrektur und Expression of Concern liefert OpenAlex nicht; für Kernquellen, falls erreichbar, Crossref-Metadaten (`update-to`) prüfen, sonst Korrektur/EoC nicht prüfbar schreiben. Normen: Bestandsprüfung über den Rechtsdienst; weggefallen oder nichtig ist das rechtliche Gegenstück zur Rücknahme. Eine zurückgezogene Arbeit in einem Gutachten ist ein Schaden, der sich nicht einfangen lässt, und von außen nicht erkennbar.

| Befund | Kennzeichnung | Folge |
|---|---|---|
| zurückgezogen | ⚠ **ZURÜCKGEZOGEN** | nicht in die Kernquellen |
| Bedenken geäußert | ⚠ Expression of Concern | nur mit ausdrücklichem Hinweis |
| Korrektur/Erratum | Korrektur vorhanden | auf die korrigierte Fassung verweisen |

Zitationslage als Signal lesen: Perzentil und Verlauf zeigen, ob eine Arbeit getragen wird. Zahlen nur aus dem Datensatz. Zustimmung und Widerspruch sind aus OpenAlex **nicht** unterscheidbar – das benennen, nicht überspielen.

### 9. Absichern – die Endkontrolle

**Nicht optional.** Eine erfundene DOI entwertet die ganze Liste.

**Maschinell:** DOIs und Kurzangaben in `resolve_references`, alle in **einem** Aufruf. Meldet `exact`, `likely`, `uncertain`, `none`.

**Ein `exact` über eine DOI beweist nur, dass die DOI existiert – nicht, dass sie zur gemeinten Arbeit gehört.** Deshalb für jede Zeile Titel, Erstautor und Jahr des Treffers mit der Angabe abgleichen. Weicht der Titel inhaltlich ab, ist die Angabe falsch, auch bei `exact`: DOI streichen, Arbeit über Titelsuche neu suchen oder auf Belegstufe C/D herabsetzen.

> Geprüft: Eine aus dem Gedächtnis ergänzte DOI für eine PKD-Arbeit ergab `exact` – sie gehörte zu einem Influenza-Übersichtsartikel.

**Kernaussagen-Stichprobe.** Für höchstens drei Kernquellen je eine Aussage mit Zahl oder Schwellenwert (Anteil, Temperatur, Rückgang) per `get_work` gegen das Abstract prüfen – nicht gegen den Volltext. Ergebnis: gedeckt / nicht gedeckt / im Abstract nicht prüfbar. Nicht gedeckte Zahlen korrigieren oder streichen; nicht prüfbare kennzeichnen. Vorrang haben Zahlen, die in die Einschätzung eingehen. **Nebeneffekt nutzen:** `get_work` liefert Band, Heft und Seiten – damit die Zitationszeile vervollständigen statt „nicht ermittelt" zu schreiben.

**Ein „none" ist kein Beweis für Nichtexistenz.** Geprüft: Fünf nachweislich existierende deutsche Titel – UFZ-Bericht, Diplomarbeit, Praxisleitfaden, Sammelbandbeitrag, Projektarbeit – ergaben `none`, genau wie eine zur Kontrolle frei erfundene Angabe. Die Datenbank kann beides nicht unterscheiden.

| Art der Angabe | `none` bedeutet |
|---|---|
| englischsprachige Zeitschriftenliteratur, DOI erwartbar | starkes Warnsignal – über Websuche gegenprüfen |
| deutsche graue Literatur, Reihen, Hochschulschriften | nichtssagend – Belegstufe über Spur 3 erarbeiten |

Niemals eine reale graue Quelle wegen `none` streichen, niemals ein `none` als „geprüft" ausgeben. Bei `uncertain` Autoren und Jahr von Hand abgleichen.

**Von Hand**, für jedes Element – Autor, Jahr, Titel, Zeitschrift, Band, Heft, Seiten, DOI, Verlag: Steht es in einem Datensatz, Suchergebnis oder auf einer Seite, die ich in dieser Sitzung gesehen habe? Nein → streichen. Nicht rekonstruieren, nicht aus dem Muster anderer DOIs ableiten.

| Stufe | Bedeutung |
|---|---|
| **A** | Datenbanksatz, maschinell aufgelöst, Integrität geprüft |
| **B** | Verlags-, Repositoriums- oder Projektseite bestätigt |
| **C** | vollständige Angabe aus einem Suchergebnis |
| **D** | nur aus fremder Literaturliste → „Weitere Spuren" |

Fehlende Elemente kennzeichnen: `(Seitenzahlen nicht ermittelt)`. Bei `resolve_references` zusätzlich `year_consistent` und `author_consistent` auswerten.

**Belegstufe ist kein Qualitätsurteil.** Sie sagt nur, ob die Angabe existiert und stimmt. Daneben je Kernquelle eine **Validitätsangabe** (angelehnt an das CEE Critical Appraisal Tool, Konno et al. 2026): Design (z. B. BACI, Kontrolle, Chronosequenz, Beobachtung, Modell, Review), Dauer, Replikation, grobes Verzerrungsrisiko niedrig · unklar · hoch mit Grund. Nur aus gelesenem Abstract oder Volltext, sonst nicht beurteilbar. Zitationskennzahlen sind kein Qualitätsmaß.

### 10. Zitationsnetz, Widersprüche, Festhalten

**Netz und Impact (volle Stufe).** Kurzfassung im Abschnitt **Zitationsnetz und bibliometrische Auswertung** unten; Verfahren im Einzelnen, Python-Gerüst, Diagrammformen und Berichtsvorlage: `references/zitationsnetz-impact.md` – vor jedem Netz lesen. Diagramme werden angeboten, nicht ungefragt erzeugt – außer die Person hat danach gefragt.

**Widersprüche.** Kommt die internationale Literatur zu einem anderen Schluss als die deutsche Praxisliteratur, ist das **ein Befund, kein Problem**. Als eigener Punkt in die Einschätzung, mit beiden Positionen und dem wahrscheinlichen Grund. Genau dort wird ein Gutachten angegriffen.

**Festhalten.** Jede Datenbankabfrage liefert eine **reproduzierbare Abfrage-URL**. Bei wiederkehrenden Themen die der gewählten Variante mitgeben: Damit lässt sich dieselbe Suche später erneut fahren und auf neue Treffer prüfen. Für Gutachten ist sie zugleich der methodische Nachweis.

## Zitationsnetz und bibliometrische Auswertung

Zwei Ausbaustufen, welche gilt, in einem Halbsatz sagen: **Netz zur Quellenliste** (volle Stufe, 2–6 Startwerke, eine Ebene) oder **bibliometrische Auswertung wie im Reviewpaper** (gesichteter Korpus von 30–100 Werken aus der gewählten Anfrage). Immer die Beziehungsart nennen: Kozitation für Fundamente, bibliographische Kopplung für die Forschungsfront, direkte Zitation für Entwicklungslinien. `related_works` ist keine Zitationsbeziehung.

Pflichtbestandteile der bibliometrischen Auswertung: dokumentierter Korpus · Leistungsanalyse (`analyze_works`) · Kantenliste als Datei · Normierung mit Assoziationsstärke (van Eck & Waltman 2009) · Cluster mit Leiden (Traag et al. 2019) oder ersatzweise Louvain mit Zusammenhangsprüfung, Parameter und Seed berichtet · Clusternamen als Interpretation gekennzeichnet · Entwicklungslinien nur per Hauptpfadanalyse · Kennzahlen nach Leiden-Manifest (Perzentile, Median, Datenstand) · Methodenkasten nach BIBLIO (Montazeri et al. 2023). Ohne Verfahren keine Stränge oder Cluster – dann nur Knotenpunkte.

Ablauf, Python-Gerüst und Berichtsvorlage: `references/zitationsnetz-impact.md`.

## Ausgabeformat

Quellen oben, Verfahren unten.

```markdown
## Kernquellen – direkt zum Thema

**1. Autor, A., Autor, B. & Autor, C. (Jahr).** Titel. *Zeitschrift*, Band(Heft), Seiten. https://doi.org/... [Open Access] `A`
– Was untersucht wurde. Kernbefund. Einschränkung oder Übertragbarkeitshinweis. [ggf. Zitationslage]

## Kontext- und Übertragungsquellen
## Theoretische und methodische Grundlagen
## Weitere Spuren (Belegstufe D, nicht verifiziert)
## Zitationsnetz

## Einschätzung

- **Besonders geeignet für [Zweck]:** Nr. x, y – kurze Begründung.
- **Widerspruch zwischen den Spuren:** [nur wenn vorhanden].
- **Lücken der Literaturlage:** was es offenbar nicht gibt, mit Zahl aus der Sondierung.
- **Lücken der Recherche:** was diese Suche nicht erfassen konnte.
- **Zielkonflikt zwischen Teilfragen:** [nur wenn vorhanden].

Vor der Ausgabe gegenprüfen: Sprachquote erfüllt? Jede Teilfrage und jedes Element abgedeckt oder als Lücke mit Zahl benannt? Normen vom Normprüfer bestätigt? Verkürzungen des Formats benannt?
- **Naheliegende Vertiefung:** ein bis zwei Anschlussrichtungen.

## Suchgüte

- **Format:** Rapid-Format – verkürzt: [ein Sichter, keine Doppelsichtung, Recall nur relativ, weitere]
- **Rechercheprinzip:** sensitiv | spezifisch – [Begründung in einem Halbsatz]
- **PRESS-Selbstcheck:** durchgeführt – [Korrekturen oder keine]
- **Abbruch:** [angewandte Regel je Suchlinie]
- **Abdeckung je Teilfrage/Element:** [nur bei Aufzählungen: Element n Treffer]
- **Trefferspanne der Varianten:** [eng] bis [weit][, mit Vokabular n] – gewählt: [welche, warum]
- **Recall-Test:** [x] von [y] Prüfarbeiten im Index, davon [z] gefunden [Prüfmenge unabhängig: ja/nein; Entwicklungs-/Validierungsmenge getrennt: ja/nein] | nicht möglich, keine Prüfmenge
- **Zweiter Entdeckungsweg:** [n] Arbeiten, die nur über die semantische Suche kamen – [was daraus folgte: Anfrage nachgezogen / nichts Wesentliches]
- **Was die gewählte Variante ausschließt:** [konkret]

## Recherchebasis und Belegkontrolle

*Belegstufen: A = Datenbanksatz, maschinell aufgelöst und Integrität geprüft · B = Verlags- oder
Repositoriumsseite bestätigt · C = vollständige Angabe aus einem Suchergebnis · D = nicht verifiziert*

- **Endkontrolle:** [Hauptagent | Weg A: Prüfer-Subagent, kleines Modell | Weg B: Hauptagent (ohne Subagent)] – Kernaussagen-Stichprobe: [n] geprüft, [n] gedeckt, [n] nicht gedeckt, [n] nicht prüfbar
- **Geladene Dienste und warum:** [welche, je mit dem Merkmal der Frage, das sie verlangt hat; und welche bewusst nicht]
- **Abfragen:** [n] universale Entdeckung, [n] zweiter Weg, [n] Rechtsquellen, [n] Websuchen ([n] deutsch, [n] englisch)[, n weitere]
- **Suchkomponenten:** [die tatsächlich verwendeten, mit weggelassenen und warum]
- **Abfrage-URL der gewählten Variante:** [reproduce_url]
- **Suchprotokoll** (PRISMA-S, Rethlefsen et al. 2021; ROSES, Haddaway et al. 2018): je Abfrage Dienst · Datum · Anfrage wie ausgeführt · Filter · Treffer · gesichtet
- **Zählfluss:** gefunden [n] → nach Dubletten [n] → gesichtet [n] → eingeschlossen [n]
- **Nicht reproduzierbar:** semantische Rangfolgen und Websuchen
- **Normprüfung:** [n] Normen durch Normprüfer bestätigt, [n] korrigiert
- **Abgedeckt / nicht abgedeckt:** [knapp]
- **Belege:** [n]× A, [n]× B, [n]× C, [n]× D – maschinell geprüft: [n] von [n] aufgelöst
- **Integrität:** [n] Quellen mit DOI geprüft – [Befunde oder „keine Auffälligkeiten"]
- **Geprüft und verworfen:** [n] Treffer [Gründe in Stichworten]
- **Stand:** [Datum]
```

Immer vorhanden: Einschätzung, Suchgüte, Recherchebasis. Zitationsnetz nur auf der vollen Stufe. Übrige Abschnitte entfallen, wenn leer.

Auf Wunsch BibTeX, RIS oder CSV aus den Datenbankfeldern – nur Belegstufen A bis C, nie aus dem Gedächtnis formatiert.

### Formatregeln

- **Zitierstil:** `Autor, A. & Autor, B. (Jahr). Titel. Zeitschrift, Band(Heft), Seiten. DOI/Link`. Buchbeiträge: `In: Herausgeber (Hrsg.), Buchtitel (S. x–y). Verlag.` Hochschulschriften: `Dissertation/Masterarbeit, Hochschule.`
- Bis drei Autoren ausschreiben, ab vier `Erstautor, A. et al.` – außer der Auftrag verlangt einen Stil.
- **Zugangshinweis:** `[Open Access]`, `[PDF frei]`, `[Paywall]`, `[institutioneller Zugang]`, `[nur Abstract]`, `[Druck]`. Bei Datenbanktreffern den gemeldeten OA-Fundort übernehmen, nicht schätzen. Ohne freien Fundort nicht nach Umwegen suchen, sondern den regulären Weg nennen: Fernleihe und Dokumentlieferung der Landes- oder Universitätsbibliothek, Repositoriumsfassung, Autorenanfrage.
- **Belegstufe** als letztes Zeichen der Zitationszeile.
- **Fachbegriffe erklären**, wo sie zuerst auftauchen – FWCI, Perzentil, Belegstufe. Ungeklärte Kennzahlen sind wertlos.
- **Lesetiefe kennzeichnen:** Wurde nur Titel oder Datensatz gesehen, nicht das Abstract, den Kommentar mit `(nur Titel)` markieren und keine Befunde behaupten.
- **Validitätsangabe** in jedem Kernquellen-Kommentar, getrennt von der Belegstufe.
- **Kommentar in einem Absatz**, zwei bis vier Sätze, keine Aufzählungen darin.
- **Kritisch bleiben.** „Untersucht die Maßnahme nicht als eigenen Versuchsfaktor" oder „einjährige Untersuchung, daher nur eingeschränkt belastbar" ist das Wertvollste an der Liste. Eine Liste ohne einen einzigen Einschränkungshinweis ist verdächtig.

### Beispieleintrag

> **2. Sigcha, F. A., Pallavicini, Y., Camino, M. J. & Martínez-Ruiz, C. (2018).** Effects of short-term grazing exclusion on vegetation and soil in early succession of a Subhumid Mediterranean reclaimed coal mine. *Plant and Soil*. https://doi.org/10.1007/s11104-018-3629-2 [Paywall] `A`
> – Auszäunungsversuch auf einer rekultivierten Kohlemine, Vegetation und Boden in der Frühsukzession; laut OpenAlex 55 Zitationen, 94. Zitationsperzentil (Stand 11/2026); Validität: Auszäunungsvergleich, kurze Laufzeit – Verzerrungsrisiko unklar. Die Arbeit verbindet als eine der wenigen die Beweidungsökologie mit der Rekultivierungsforschung und ist damit das direkteste Vorbild für ein Auszäunungsmonitoring auf Bergbaufolgefläche. Mediterraner Standort – Übertragbarkeit auf mitteleuropäische Niederschlagsverhältnisse ist zu begründen.

Daran zu erkennen: vollständige Angaben, Zugang und Belegstufe ausgewiesen, Methode konkret, Kennzahl eingeordnet statt nur genannt, und ein klar benannter Punkt, an dem die Quelle nicht passt.

## Rückfragen

Vorab nur die Fragen aus Schritt 1. Nach der Ausgabe genau **eine** kurze Rückfrage, die die Recherche zuspitzt. Kein Fragenkatalog.

## Häufige Fehler

- **Wirkungskomponente erzwungen.** Der teuerste Fehler, gemessen rund 85 % Trefferverlust. Siehe Schritt 2.
- **Mit einer einzigen Anfrage gearbeitet** und daraus einen Befund über die Literaturlage gemacht. Ohne Kalibrierung ist jede solche Aussage geraten.
- **Schreibvarianten übersehen.** „reclaimed mine" findet „reclaimed coal mine" nicht – ein eingeschobenes Wort bricht die Phrase. Siehe `references/suchstrategie.md`.
- **Platzhalter gesetzt.** Das Standardsuchfeld ist stammformreduziert und weist Platzhalter ab; in mehrwortigen Phrasen sind sie grundsätzlich unzulässig. Beugung und Wortfamilien deckt die Stammformreduktion ab – Synonyme und Schreibvarianten werden ausgeschrieben.
- **Recall-Test übersprungen**, obwohl bekannte Arbeiten vorlagen.
- **Universale Entdeckungsdienste thematisch gefiltert.** Ihr Unterschied ist der Zugriffsweg, nicht das Fach; eine Fachauswahl stellt genau den blinden Fleck wieder her, den der zweite Weg aufdecken soll.
- **Gebundene Dienste ungefiltert mitgeladen.** Dreißig Rechtswerkzeuge bei einer vegetationskundlichen Frage blähen die Werkzeugliste auf und verschlechtern die Auswahl.
- **Rechtsraum vorausgesetzt statt bestimmt.** Eine Rechtsfrage ist nicht automatisch eine Frage deutschen Rechts.
- **Nur einen Entdeckungsweg gefahren.** Eine boolesche Suche und eine semantische Suche über einen anders gebauten Index finden unterschiedliche Arbeiten; eine Lückenaussage auf Basis nur eines Weges ist nicht belastbar.
- **Rechtsfrage ohne Rechtsspur beantwortet.** Literatur über eine Norm ist kein Ersatz für die Norm in der geltenden Fassung.
- **Nur Spur 1 gefahren**, weil sie sauberer aussieht. Das Ergebnis ist formal makellos und für ein deutsches Gutachten unbrauchbar.
- **Einsprachig gesucht.**
- **Schlagwort ohne Prüfung übernommen** – Falschfreunde wie `zooplankton-grazing` sind häufig.
- **Integrität nicht geprüft.**
- **`none` als Nichtexistenz gelesen.**
- **`exact` über DOI als Bestätigung gelesen**, ohne Titel und Erstautor abzugleichen.
- **Dreifach-Regel ohne Präzisionsstichprobe angewandt** – die weiteste Variante ist nicht automatisch die beste.
- **Raumbezug ohne Regionalisierung bearbeitet** – Analogräume jenseits der Grenze und Projekte der eigenen Organisation übersehen.
- **Subagents für Suchspuren gestartet** – jeder kostet rund 90.000 Token Grundlast; nur der Prüfer bei Gutachten rechtfertigt das.
- **DOI oder Seitenzahl geraten.**
- **Zu breit abgefragt.** Trefferlisten 10–25, Kantenmengen begrenzt, Volltext nur gezielt. Lieber zweimal eng als einmal breit.
- **Zustimmung oder Widerspruch behauptet**, obwohl die Zitationsabsicht fehlt.
- **Mengenverhältnis als Recall gelesen** – nur der Recall-Test misst verlorene relevante Arbeiten.
- **Recall-Test ohne Indexprüfung** – ein fehlender Treffer kann schlicht nicht im Index sein.
- **Zurückgezogenes unsichtbar geblieben**, weil Suchwerkzeuge es standardmäßig ausblenden.
- **Belegstufe mit Studienqualität verwechselt** oder Perzentil als Qualitätsurteil ausgegeben.
- **Stränge oder Cluster ohne Verfahren gezeichnet**, Normierung oder Clusterparameter nicht berichtet.
- **Aufzählung mit einer einzigen OR-Anfrage gesucht** – schwach erforschte Elemente verschwinden unbemerkt.
- **Stille Rechtsfrage übersehen** – Anlegen, Bauen, Besetzen ist fast immer zulassungsrelevant; Landesausnahme nicht geprüft.
- **Graue Literatur ausgeschlossen**, weil nicht begutachtet. Sie gehört gleichberechtigt in die Kernquellen – mit Hinweis auf die Beleghärte.
- **Widerspruch zwischen den Spuren geglättet.**
- **Unrechtmäßige Volltextquellen genutzt.** Schattenbibliotheken sind kein Beschaffungsweg.