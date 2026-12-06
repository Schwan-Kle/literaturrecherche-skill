# Zitationsnetz und bibliometrische Auswertung

Lies diese Datei, bevor du ein Zitationsnetz ausgibst, Kennzahlen einordnest, eine bibliometrische Auswertung machst oder ein Diagramm zeichnest. Alle genannten Quellen mit geprüften DOIs: `methodenquellen.md`.

## Inhalt

- [Wozu und welche Stufe](#wozu-und-welche-stufe)
- [Die drei Beziehungsarten](#die-drei-beziehungsarten)
- [Stufe 1: Netz zur Quellenliste](#stufe-1-netz-zur-quellenliste)
- [Stufe 2: Bibliometrische Auswertung wie im Reviewpaper](#stufe-2-bibliometrische-auswertung-wie-im-reviewpaper)
- [Python-Gerüst](#python-gerüst)
- [Zitationssuche als Suchmethode](#zitationssuche-als-suchmethode)
- [Kennzahlen verantwortungsvoll lesen](#kennzahlen-verantwortungsvoll-lesen)
- [Datenqualität prüfen](#datenqualität-prüfen)
- [Diagrammformen](#diagrammformen)
- [Berichtsvorlagen](#berichtsvorlagen)
- [Ehrlichkeitsgrenzen](#ehrlichkeitsgrenzen)

## Wozu und welche Stufe

Die Quellenliste sagt, *was* es gibt; das Netz sagt, *wie es zusammenhängt*: welche Arbeiten Fundamente sind, wo die aktuelle Forschungsfront liegt, welche Stränge nebeneinander laufen.

| Stufe | Auslöser | Korpus | Ergebnis |
|---|---|---|---|
| **1 – Netz zur Quellenliste** | volle Stufe der Recherche | 2–6 Startwerke aus den Kernquellen, eine Ebene | Fundamente, Knotenpunkte, nicht Verbundenes |
| **2 – Bibliometrische Auswertung** | „wie im Reviewpaper", Feldübersicht, Forschungsstränge, Rezeption als Hauptergebnis | gesichteter Korpus aus der gewählten Anfrage, 30–100 Werke | Leistungsanalyse, Cluster, Front, Hauptpfad, Methodenkasten |

Welche Stufe gilt, in einem Halbsatz sagen. Stufe 2 vorher ankündigen und den Aufwand nennen (ein Abruf je Korpuswerk).

## Die drei Beziehungsarten

| Beziehung | Definition | Zeigt | Quelle |
|---|---|---|---|
| **direkte Zitation** | A zitiert B | Abstammung, Wissensfluss, Entwicklungslinie | – |
| **bibliographische Kopplung** | A und B zitieren dieselbe Arbeit | Ähnlichkeit der Grundlagen, **Forschungsfront**; sofort verfügbar, auch für neue Arbeiten | Kessler 1963 |
| **Kozitation** | A und B werden gemeinsam zitiert | wie das Feld A und B zusammen wahrnimmt, **Fundamente**; braucht Zeit | Small 1973 |

Für das Clustering großer Korpora widersprechen sich die Befunde je nach Maßstab: Boyack & Klavans (2010) fanden Kopplung leicht vor Kozitation und direkte Zitation am schwächsten; Klavans & Boyack (2017) fanden für themenbezogene Taxonomien auf sehr großen Korpora direkte Zitation am genauesten. Für eine Fachrecherche folgt: **Kopplung für die Front, Kozitation für Fundamente, direkte Zitation für Abstammung** – und offenlegen, welche verwendet wurde.

**`related_works` ist keine Zitationsbeziehung.** OpenAlex bildet verwandte Werke algorithmisch über gemeinsame Themen. Nie als Kopplung oder Kozitation ausgeben.

## Stufe 1: Netz zur Quellenliste

1. **Zitationsverlauf** – `get_work` je Startwerk: `citations_by_year`, `cited_by_count`, `fwci`, Zitationsperzentil, `is_retracted` (erscheint nur, wenn wahr).
2. **Kanten** – `list_citations` je Startwerk: `references` (rückwärts, Fundamente) und `cited_by`/`citing` (vorwärts, Rezeption). Höchstens 50 je Seite, Standardsortierung nach Zitationszahl. `include_retracted: true` setzen.
3. **Einordnung** – `analyze_works` (`citation_impact`) oder `group_works` für Anteil Top 1 % / Top 10 %.

Live geprüfte OQL-Formen zum direkten Zählen (mit `preview: true`, vorab `check_oql`):

| Frage | OQL | Ergebnis |
|---|---|---|
| Kozitationsstärke A × B | `works where it cites [A](W…) and it cites [B](W…)` | Zahl der Werke, die beide zitieren |
| Kopplungsstärke A × B | `works where it's cited by [A](W…) and it's cited by [B](W…)` | Zahl gemeinsamer Referenzen |
| Übersichtsarbeiten zum Feld | `works where it cites [A] and it cites [B]` plus Typfilter `review` | aktuelle Reviews |
| Kandidaten mit ähnlichem Fundament | `works where it cites a work in the set (works cited by [S])` | danach paarweise Kopplungsstärke |

**Schwelle statt „bei allen".** Gemeinsame Fundamente bei zwei bis drei Startwerken: bei allen; ab vier Startwerken: bei mindestens der Hälfte. Schwelle angeben.

## Stufe 2: Bibliometrische Auswertung wie im Reviewpaper

Der Ablauf folgt der etablierten Science-Mapping-Praxis (Werkzeuge wie VOSviewer, bibliometrix, CiteSpace; Übersichten: Cobo et al. 2011, Zupic & Čater 2014, Donthu et al. 2021) und berichtet nach dem Mindeststandard BIBLIO (Montazeri et al. 2023).

### Schritt 1 – Korpus festlegen

- Anfrage wie ausgeführt, `reproduce_url`, Datum, Filter, Werktypen.
- **Sichten:** Fehltreffer entfernen. Ein ungesichteter Trefferhaufen ist kein Korpus.
- **Dubletten:** über DOI und OpenAlex-ID; Preprint und Verlagsfassung zusammenführen, Verlagsfassung behalten.
- **Zurückgezogenes:** mit `include_retracted: true` holen und markieren, nicht stillschweigend fehlen lassen.
- Ein- und Ausschlusskriterien und Zählfluss notieren (gefunden → nach Dubletten → gesichtet → eingeschlossen).

### Schritt 2 – Leistungsanalyse

`analyze_works` über die Korpusanfrage mit `by_year`, `citation_impact`, `top_sources`, `top_countries` (bei Bedarf `top_institutions`, `top_funders`). Daraus: Wachstum des Feldes, Zeitschriften, Länder, Anteil Top 10 % / Top 1 %. Kreuzauswertungen (z. B. Jahr × Land) mit `calculate_works`, dort den **Median** ausgeben.

### Schritt 3 – Kanten holen

- Je Korpuswerk `list_citations` mit `direction: references` (bei mehr als 50 Referenzen weitere Seiten).
- Ergebnis sofort als Kantenliste (`citing_id,cited_id`) in eine Datei schreiben; Metadaten der Knoten (Titel, Jahr, Erstautor, Zitationen) in eine zweite.
- Ab 30 Korpuswerken den Aufwand vorher ansagen.
- Für Kozitation der Fundamente zählen die Referenzen **der Korpuswerke**, auch wenn die referenzierten Werke selbst nicht im Korpus sind.

### Schritt 4 – Netze bauen und normieren

- **Kozitationsnetz:** Knoten = häufig zitierte Referenzen (Schwelle angeben, z. B. von mindestens 3 Korpuswerken oder den obersten 5 % zitiert); Kante = Zahl der Korpuswerke, die beide zitieren.
- **Kopplungsnetz:** Knoten = Korpuswerke; Kante = Zahl gemeinsamer Referenzen.
- **Normierung mit Assoziationsstärke** (association strength): `s_ij = c_ij / (s_i · s_j)` (proportional), mit `c_ij` = Kookkurrenz und `s_i` = Gesamtzahl der Kookkurrenzen von i. Probabilistische Maße eignen sich für Kookkurrenzdaten besser als Kosinus oder Jaccard (van Eck & Waltman 2009). Rohzählungen bevorzugen sonst einfach die meistzitierten Werke.

### Schritt 5 – Cluster bilden

- **Leiden-Algorithmus**, wenn `leidenalg`/`igraph` vorhanden (Traag, Waltman & van Eck 2019).
- Sonst **Louvain** aus `networkx` mit festem Seed – und dann **jeden Cluster auf Zusammenhang prüfen**: Louvain kann schlecht verbundene oder sogar zerfallene Gemeinschaften liefern (Traag et al. 2019). Nicht zusammenhängende Cluster aufteilen und das berichten.
- **Robustheit:** mit zwei Auflösungen (z. B. 0,8 und 1,2) und zwei Seeds rechnen; nur Cluster berichten, deren Kern stabil bleibt. Cluster unter 3 Knoten nicht als Strang ausgeben.
- Parameter, Seed und Software berichten.

### Schritt 6 – Cluster benennen

Aus Titeln und Schlagwörtern der zentralsten Knoten (höchster gewichteter Grad im Cluster). Den Namen ausdrücklich als **Interpretation** kennzeichnen. Je Cluster: Größe, Kernarbeiten, Zeitraum (Median-Erscheinungsjahr), Anteil des Korpus.

### Schritt 7 – Entwicklung und Zeit

- **Hauptpfadanalyse** über das direkte Zitationsnetz der Korpuswerke (Hummon & Doreian 1989): Graph azyklisch machen (Kanten nur von jüngeren zu älteren Werken), Kanten nach **Search Path Count** gewichten (Batagelj 2003), Hauptpfad von der stärksten Quellkante aus vorwärts verfolgen (lokale Vorwärtssuche; weitere Varianten bei Liu & Lu 2012). Ohne dieses Verfahren keine Entwicklungslinien zeichnen.
- **Front:** Korpuswerke der letzten fünf Jahre mit der höchsten normierten Kopplung.
- **Zeitverlauf:** aus `citations_by_year` (siehe Datenqualität).
- **Verzögerte Rezeption:** nur als Hinweis mit offengelegter Schwelle (Ke et al. 2015, „Sleeping Beauties").

### Schritt 8 – Nachvollziehbarkeit

Kantenliste, Knotentabelle, Skript und Clusterzuordnung als Dateien ablegen und auf Wunsch übergeben. Für eigene Weiterarbeit Export als GraphML oder als Netz- und Kartendatei für VOSviewer (VOSviewer, van Eck & Waltman; OpenAlex-Jahr 2009).

## Python-Gerüst

Getestet mit `networkx` (Louvain ab Version 2.8). Leiden nur, wenn `leidenalg` installiert ist – nicht nachinstallieren, wenn die Umgebung keine Installationen zulässt.

```python
import csv, itertools, collections, networkx as nx

# kanten.csv: citing_id,cited_id  (aus list_citations, direction=references)
refs = collections.defaultdict(set)
with open("kanten.csv") as f:
    for r in csv.DictReader(f):
        refs[r["citing_id"]].add(r["cited_id"])
korpus = set(refs)

def assoziationsstaerke(G):
    s = {n: sum(d["w"] for *_, d in G.edges(n, data=True)) for n in G}
    for a, b, d in G.edges(data=True):
        d["weight"] = d["w"] / (s[a] * s[b])
    return G

# Kozitation: Referenzen, die von >= MIN Korpuswerken zitiert werden
MIN = 3
haeufig = collections.Counter(r for rs in refs.values() for r in rs)
knoten = {r for r, n in haeufig.items() if n >= MIN}
K = nx.Graph()
for rs in refs.values():
    for a, b in itertools.combinations(sorted(rs & knoten), 2):
        K.add_edge(a, b, w=K.get_edge_data(a, b, {"w": 0})["w"] + 1)
assoziationsstaerke(K)

# Kopplung: Korpuswerke mit gemeinsamen Referenzen
C = nx.Graph()
for a, b in itertools.combinations(sorted(korpus), 2):
    n = len(refs[a] & refs[b])
    if n:
        C.add_edge(a, b, w=n)
assoziationsstaerke(C)

def cluster(G, aufloesung=1.0, seed=42):
    teile = nx.community.louvain_communities(G, weight="weight",
                                             resolution=aufloesung, seed=seed)
    # Zusammenhang prüfen, zerfallene Cluster aufteilen
    out = []
    for t in teile:
        out += [set(c) for c in nx.connected_components(G.subgraph(t))]
    return out

def hauptpfad(edges, jahr):
    # edges: (citing, cited); Richtung alt -> neu für den Wissensfluss
    D = nx.DiGraph((b, a) for a, b in edges if jahr.get(b, 0) <= jahr.get(a, 0))
    D.remove_edges_from([(u, v) for u, v in D.edges if u == v])
    if not nx.is_directed_acyclic_graph(D):
        D.remove_edges_from(nx.find_cycle(D))  # Rest-Zyklen bei gleichem Jahr
    order = list(nx.topological_sort(D))
    vor = {n: 1 if D.in_degree(n) == 0 else 0 for n in order}
    for n in order:
        for m in D.successors(n):
            vor[m] += vor[n]
    nach = {n: 1 if D.out_degree(n) == 0 else 0 for n in reversed(order)}
    for n in reversed(order):
        for m in D.successors(n):
            nach[n] += nach[m]
    spc = {(u, v): vor[u] * nach[v] for u, v in D.edges}
    start = max((n for n in D if D.in_degree(n) == 0),
                key=lambda n: max((spc[(n, m)] for m in D.successors(n)), default=0))
    pfad = [start]
    while D.out_degree(pfad[-1]):
        pfad.append(max(D.successors(pfad[-1]), key=lambda m: spc[(pfad[-1], m)]))
    return pfad
```

Die Zyklenbehandlung ist eine Vereinfachung; verbleiben nach dem Entfernen eines Zyklus weitere, die Schleife wiederholen und die Zahl entfernter Kanten berichten.

## Zitationssuche als Suchmethode

Zitationssuche **ergänzt** die Textsuche, sie ersetzt sie nicht: Belter (2015) fand mit einer zitationsbasierten Suche 74 % der eingeschlossenen Studien aus 14 Reviews, nicht alle; OpenAlex speichert vor allem Referenzen auf indexierte Werke, nicht indexierte fehlen systematisch (Culbert et al. 2025).

Vorgehen nach den Snowballing-Leitlinien (Wohlin 2014) und dem Citation-Chasing-Ansatz (Haddaway, Grainger & Gray 2022): Startmenge = Kernquellen im Index → Runde rückwärts und vorwärts → relevante neue Arbeiten werden Startmenge der nächsten Runde → **Abbruch**, wenn eine Runde keine neuen relevanten Arbeiten bringt, höchstens zwei bis drei Runden. In der Suchgüte: Runden und je Runde neue relevante Arbeiten.

## Kennzahlen verantwortungsvoll lesen

Grundsätze nach dem Leiden-Manifest (Hicks et al. 2015), DORA und der Indikatorenübersicht von Waltman (2016):

1. **Kennzahlen stützen das inhaltliche Urteil, sie ersetzen es nicht.**
2. **Lokal relevante, auch nicht englischsprachige Forschung schützen:** deutschsprachige Praxisliteratur nie wegen niedriger oder fehlender Kennzahlen abwerten – sie ist meist schlicht nicht erfasst.
3. **Fachunterschiede normieren, Perzentile bevorzugen:** Perzentilklassen (Top 1 %, Top 10 %) statt Mittelwerte; über Mengen den Median, nie den mittleren FWCI.
4. **Keine Scheingenauigkeit:** FWCI auf eine Nachkommastelle, immer mit Datenstand. In Tests lieferte dieselbe Arbeit in derselben Sitzung je nach Werkzeug unterschiedliche FWCI-Werte.
5. **Keine Zeitschriftenkennzahl als Ersatz für die Qualität einer Arbeit** (DORA).
6. **FWCI** ist laut OpenAlex das Verhältnis tatsächlicher zu erwarteten Zitationen in einem Vierjahresfenster, normiert nach Werktyp, Jahr und Teilgebiet. Für Arbeiten jünger als vier Jahre: **vorläufig**.
7. **Zitationsperzentil** aus `get_work` als „Zitationsperzentil laut OpenAlex" bezeichnen; ob es feldnormiert ist, sagt das Werkzeugschema nicht – ausdrücklich feldnormiert ist der FWCI.

## Datenqualität prüfen

- **Jahresreihe beginnt bei 2012.** `citations_by_year` lieferte in Tests für Arbeiten von 1998, 2003 und 2015 jeweils erst ab 2012. Folgen: Summe der Jahreswerte ≠ Gesamtzahl; ein altersbereinigter Vergleich über die Jahresreihe ist für Arbeiten vor etwa 2012 unzulässig.
- **Unplausible Jahre verwerfen:** Zitationen vor dem Erscheinungsjahr kamen im Test vor – nicht darstellen, benennen.
- **Fehlende Daten** bedeuten fehlende Erfassung, nicht fehlende Bedeutung.
- **Abdeckung:** OpenAlex hat weniger Abstracts und weniger aufgelöste Referenzen als kommerzielle Datenbanken (Culbert et al. 2025; Alperin et al. 2024, Preprint). Netzaussagen sind Untergrenzen.

## Diagrammformen

Eine wählen, höchstens zwei je Antwort.

1. **Zitationsverlauf** (Zitationen pro Jahr, eine Linie je Arbeit; bei großen Unterschieden logarithmische Achse, gekennzeichnet).
2. **Altersbereinigter Vergleich** (Zitationen gegen Jahre seit Erscheinen) – nur mit vollständiger Jahresreihe.
3. **Netzkarte** (Knoten = Arbeiten, Farbe = Cluster, Größe = Zitationen im Korpus, Kantenstärke = normiertes Gewicht). Bis etwa 40 Knoten lesbar beschriften, darüber nur die zentralsten. Beziehungsart und Normierung in die Legende.
4. **Leistungsdiagramm** (Publikationen pro Jahr, ggf. nach Cluster gestapelt).
5. **Einordnungsbalken** (Perzentilstellung der Kernquellen).

Deutsche Beschriftung, vierstellige Jahre, **Datenstand, Quelle und Methode unter das Diagramm**, dazu ein Satz, der die Aussage benennt.

## Berichtsvorlagen

### Stufe 1

```markdown
## Zitationsnetz

*Methode: [Beziehungsart] aus OpenAlex, Startwerke Nr. [x], [y]; [n] Kanten; Schwelle [..];
zurückgezogene Werke einbezogen und markiert. Zitationsabsicht nicht verfügbar. Datenstand: [Datum].*

**Fundamente** (von [n] der Startwerke zitiert)
- **[Kurzzitat]** – [Rolle im Feld]

**Knotenpunkte**
- **[Kurzzitat]** – im Netz von [n] Arbeiten zitiert, [n] Zitationen gesamt, [Perzentilklasse].

**Nicht verbunden**
[Quellen ohne Kante – meist graue Literatur ohne DOI. Grenze des Verfahrens, keine Wertung.]
```

### Stufe 2 (nach BIBLIO)

```markdown
## Bibliometrische Auswertung

### Methodenkasten
- Datenquelle und Abrufdatum: OpenAlex, [Datum]; Anfrage: [OQL], [reproduce_url]
- Ein- und Ausschluss: [Kriterien]; Zählfluss: [gefunden] → [Dubletten bereinigt] → [gesichtet] → [eingeschlossen]
- Beziehungsarten: [Kozitation / Kopplung / direkte Zitation]; Schwellen: [..]
- Normierung: Assoziationsstärke; Clusterverfahren: [Leiden | Louvain mit Zusammenhangsprüfung], Auflösung [..], Seed [..], Robustheit: [geprüft bei ..]
- Software: [Python/networkx Version]; Dateien: [Kantenliste, Knotentabelle, Skript]
- Grenzen: unvollständige Referenzabdeckung (Culbert et al. 2025), graue Literatur ohne DOI nicht im Netz, Jahresreihe ab 2012, keine Zitationsabsicht

### Leistungsanalyse
[Publikationen pro Jahr, Zeitschriften, Länder, Anteil Top 10 % – Median statt Mittelwert]

### Cluster
| Cluster (Interpretation) | Größe | Kernarbeiten | Zeitraum (Median-Jahr) |
|---|---|---|---|

### Fundamente (Kozitation)
### Forschungsfront (Kopplung, letzte 5 Jahre)
### Hauptpfad (falls gerechnet)
### Nicht verbunden
### Einordnung
[Was die Struktur für die Fragestellung bedeutet – getrennt von den Daten, als Interpretation gekennzeichnet]
```

BIBLIO umfasst 20 Mindestpunkte über Titel, Abstract, Einleitung, Methoden, Ergebnisse und Diskussion. Für eine eingebettete Auswertung genügen Methodenkasten und Grenzen; für eine eigenständige bibliometrische Arbeit die Checkliste vollständig abarbeiten.

## Ehrlichkeitsgrenzen

- **Keine Zitationsabsicht** ohne einen Dienst, der sie liefert – keine Aussagen über Zustimmung oder Widerspruch.
- **Keine Zahlen ohne Datensatz.**
- **Zitationen messen Aufmerksamkeit, nicht Richtigkeit**, und sind zwischen Fächern nicht vergleichbar.
- **Clusternamen sind Interpretation**, keine Messung.
- **Ein konstruiertes Netz ist schlimmer als keines.** Ohne Verfahren keine Stränge, ohne Robustheitsprüfung keine Cluster.

**Entfällt** auf der kompakten Stufe, bei weniger als fünf Quellen mit DOI oder wenn keine zwei Startwerke Zitationsdaten haben.
