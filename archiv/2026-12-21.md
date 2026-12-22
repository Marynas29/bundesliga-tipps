# Bundesliga-Tipps – 15. Spieltag 2026/27 (Stand: 21.12.2026, Abendlauf)

**Lauf-Zeitpunkt:** Montag, 21.12.2026, ab 22:01 UTC — also 23:01 MEZ.
**Vortagsstand:** 20.12.2026 (Abendlauf), **15. Spieltag** — archiviert in `archiv/2026-12-20.md`.
**Wochentag geprüft:** `date` meldet `Mon Dec 21 22:01:36 UTC 2026`. **Es ist Montag — für die Benachrichtigung gilt damit die kompakte Form:** geänderte Tipps mit Begründung, die unveränderten als Sammelzeile, dazu ausdrücklich Quellenprobleme, Recherchelücken und Korrekturen am Vortagsstand. *(Die vollständige Neunerliste ist nur donnerstags Pflicht — der nächste Donnerstag ist der 24.12.2026.)*

> **Erster Lauf der Winterpause, der denselben Spieltag ein zweites Mal tippt. Alle neun Tipps bleiben unverändert — und das ist heute ein Befund, keine Bequemlichkeit.**
>
> **Die sechs Befunde, die diesen Lauf tragen:**
>
> - ***Kein Spiel wurde gespielt, also hat sich keine einzige Modellgrundlage verändert.*** Tabelle, Heim- und Auswärtsbilanzen, Ligaschnitt und damit alle achtzehn Modellwerte sind identisch mit dem Stand vom 20.12. **Ich habe sie trotzdem vollständig neu berechnet statt abgeschrieben** — mit einem Ergebnis, siehe nächster Punkt.
> - ***Die Nachrechnung hat zwei Fehler im Vortagsstand gefunden, und ich korrigiere sie offen.*** In der Übersichtstabelle vom 20.12. waren **zwei Abstände zur Rundungsgrenze falsch** (Partie 1 Heimwert, Partie 6 Auswärtswert), **beide um exakt 0,1500 zu klein.** **Auf keinen Tipp wirkt sich das aus** — beide Werte liegen weit von ihrer Grenze —, **aber falsch war es trotzdem.**
> - ***Der ungelöste Termin aus dem Vortagsstand ist gelöst:*** **`Werder – Union` steht auf Sonntag, 10.01., 15:30.** Die heutige Suche liefert erstmals eine Quellenlage, die alle neun Partien am Stück nennt und den Sonntagstermin trägt. **Die Slot-Arithmetik des 20.12. hat also richtig entschieden** — *und damit ist auch die per Ausschluss gewonnene Paarung `Köln – Freiburg` von außen bestätigt.*
> - **Zwei echte Neuigkeiten gibt es, beide bei Dortmund, und beide verschieben keinen Tipp:** **Schiedsrichter `Schröder` hat `Julian Ryersons` Reaktion nach der Gelb-Roten Karte in den Spielbericht aufgenommen; das DFB-Sportgericht prüft eine Strafe über das eine Pflichtspiel hinaus.** **Zu `Waldemar Antons` Rot liegt weiterhin kein Urteil vor.** **Für den 15. Spieltag ändert beides nichts: Ryerson fehlt gegen Mainz so oder so, Anton auch.**
> - **Eine Recherchelücke des Vortags ist geschlossen:** **Stuttgarts Trainer ist `Sebastian Hoeneß`** (seit April 2023, mehrfach belegt). **Die übrigen vierzehn Trainer sind weiterhin nicht einzeln nachgeprüft** — *und das bleibt eine Lücke, die ich benenne.*
> - **Die Vorgabe des Nutzers zur Ergebnisverteilung ist nach allen neun Tipps geprüft: zwei lauten auf 2:1 oder 1:2** (Partien 4 und 7), **im schlechtesten Fall drei.** **Die Grenze von sechs ist weit entfernt; es war nichts zu ändern.**

---

## Ergebnis dieses Laufs in neun Sätzen

1. **Neun Tipps für den 15. Spieltag** (08.–10.01.2027): **2:2, 2:3, 2:2, 2:1, 1:1, 3:2, 1:2, 4:1, 1:3.** ***Alle neun unverändert gegenüber dem 20.12.***
2. **Es wurde kein Pflichtspiel gespielt**, also ist keine Tabellenzeile, keine Bilanz und kein Modellwert verändert — **die Begründung für „unverändert" ist bei allen neun Partien dieselbe und ich tue nicht so, als wäre sie neun verschiedene.**
3. **Alle achtzehn Modellwerte sind heute mit Brucharithmetik (`fractions.Fraction`, keine Gleitkommafehler) neu gerechnet und reproduzieren den Vortagsstand exakt**; **die achtzehn Gegenproben „Heimtore + Auswärtstore = Gesamttore" stimmen alle.**
4. ***Zwei Zahlen des Vortagsstands waren falsch und sind hier berichtigt*** (Abstände zur Rundungsgrenze, Partien 1 und 6). **Keine Tippwirkung — die Korrektur steht trotzdem in der Benachrichtigung.**
5. **Der Spielplan ist von „rekonstruiert" auf „belegt" hochgestuft:** eine Suche liefert heute alle neun Partien mit Datum und Uhrzeit, **inklusive `Werder – Union` am Sonntag** und **`Köln – Freiburg` am Samstag.**
6. **`WebFetch` ist zum zweiundsiebzigsten Tag in Folge nicht nutzbar** (`anstosszeiten.de`, `getaddrinfo ENOTFOUND`). **Heute kostet es nichts Konkretes** — die `WebSearch`-Zusammenfassung hat geliefert, was gestern fehlte.
7. ***Der Montagslauf „Bundesliga-Lernabgleich" hat heute nichts geschrieben.*** `lernen.md` ist unverändert, der letzte Commit auf die Datei stammt vom 01.11.2026. **Der Vortagsstand hatte für heute die Schließung der Abrechnungslücke erwartet; sie ist nicht eingetreten.** *Siehe eigener Abschnitt — ich fasse die Datei nicht an, aber ich melde es.*
8. **Zwei neue Belegstellen zu Dortmund** (`Ryerson`: Sonderbericht des Schiedsrichters, Sportgerichtsprüfung läuft; `Anton`: kein Urteil), **eine geschlossene Trainerlücke** (`Hoeneß`), **zwei Transfergerüchte ohne Bestätigung** (Gladbach: `Andrich`, `Doekhi`). **Nach Lehre 11 verrechnet keines davon etwas.**
9. **Die Vorgabe zur Ergebnisverteilung ist nach allen neun Tipps geprüft: zwei von neun lauten auf 2:1/1:2, im schlechtesten Fall drei** — **kein Tipp musste ihretwegen geändert werden.**

---

## Hinweis zur Quellenlage (bitte zuerst lesen)

**`WebFetch` ist zum zweiundsiebzigsten Tag in Folge nicht nutzbar.** Der heutige Abruf ist wie an allen Vortagen an der DNS-Auflösung gescheitert, nicht an der Seite selbst:

| Host | Fehler | Was dort gestanden hätte |
|---|---|---|
| `www.anstosszeiten.de` | **`getaddrinfo ENOTFOUND`** | `…/bundesliga/spieltag-15/` — die Spieltagsübersicht mit allen neun Partien |

> **Das ist kein Recherchefehler und keine Sperre der Seite, sondern die Netzwerkeinstellung dieser Sitzung.** Der Nutzer ändert das unter „Network access" in den Einstellungen der Cloud-Umgebung (Umgebungsmenü in der Titelzeile der Sitzung, dann „Edit") — entweder eine weitere Zugriffsstufe oder `anstosszeiten.de`, `www.kicker.de`, `datencenter.dfb.de` und `www.bundesliga.com` unter „Allowed domains", mit gesetztem Häkchen bei „Allow package managers". Die Schritte stehen unter `https://code.claude.com/docs/en/claude-code-on-the-web`.
>
> **Die Fehlermeldung des Werkzeugs verlangt, nach einem solchen Fehlschlag keine weiteren Seiten zu versuchen, und ich habe es nicht getan.** Alle Angaben dieses Stands beruhen deshalb erneut ausschließlich auf `WebSearch`-Zusammenfassungen.
>
> ***Anders als gestern kostet der Ausfall heute nichts Konkretes, und das sage ich genauso deutlich wie am Vortag das Gegenteil:*** **Die erste Suche dieses Laufs hat die Spieltagsübersicht geliefert, die gestern nirgends am Stück zu bekommen war** — inklusive des Termins, den der 20.12.-Lauf nur über eine Strukturüberlegung entscheiden konnte.

**Weiterhin nicht erreichbar als Direktabruf:** `www.kicker.de`, `www.bundesliga.com`, `datencenter.dfb.de`, `www.transfermarkt.de`, `www.weltfussball.de`, alle Vereinsseiten.

| Belegklasse | 19.12. | 20.12. | **21.12.** |
|---|---|---|---|
| **Spielplan des getippten Spieltags** | amtlich, sechs abgepfiffen | rekonstruiert, ein Termin ungelöst | ***alle neun Partien mit Datum und Uhrzeit in einer Quellenlage — der offene Termin ist entschieden*** |
| **Vereins- bzw. Rundfunkmeldungen zu Ausfällen** | vierzehn | keine mit Geltung für den 15. Spieltag | **keine mit Geltung für den 15. Spieltag** — *eine Sammelseite (`scoresahead`) nennt Ausfälle für „den nächsten Spieltag", datiert aber auf den 19.12. und meint damit den 14. — **nicht verwendet*** |
| **Trainerzitate mit Personalbezug** | vier | null | **null** — *ein Zitat ohne Personalbezug: `Blessin` stellt ein bis zwei Winterzugänge in Aussicht* |
| **Amtliche Startelfs / Kaderaufgebote** | sechs gespielte | null für den 15. Spieltag | **null für den 15. Spieltag** |
| **Amtliche Sperrentscheide** | fünf | null neue | **null neue — aber eine neue Verfahrensmeldung:** der Schiedsrichter-Sonderbericht zu `Ryerson` |
| **Äußere Tabellenbestätigung** | teils veraltet | nirgends vollständig aktuell | ***`kicker` bestätigt die Spitze mit 14 Spielen: 31 / 30 / 30 / 29*** — **die selbst gerechnete Tabelle hält der Gegenprobe stand** |
| **H2H-Ergebnisse** | nicht mehr geführt | nicht geführt | **nicht geführt** — siehe Selbstkontrolle 3 |

---

## Zum Stand des Lernabgleichs — und eine Meldung, die hierher gehört

**`lernen.md` ist vor dem Tippen gelesen worden, wie es die Nutzervorgabe vom 22.10.2026 für jeden Abendlauf verlangt.** Die **dreizehn aktiven Lehren** sind vollständig und mit gleicher Nummerierung in die Regelliste unter „Die Tipps" übernommen. **Kein Montagslauf hat bisher eine Lehre geändert**, deshalb war nichts nachzuziehen.

> ***Und genau das ist heute die Meldung:*** **Heute war Montag. Der Montagslauf „Bundesliga-Lernabgleich" hätte den 14. Spieltag abrechnen und `lernen.md` fortschreiben sollen — er hat es nicht getan.**
>
> | Prüfung | Befund |
> |---|---|
> | Inhalt von `lernen.md` | **unverändert**; letzter abgerechneter Spieltag ist weiterhin der **6.** |
> | Letzter Commit auf `lernen.md` | **`93a60ce`, 01.11.2026** — *und selbst der trägt die Nachricht eines Abendlaufs* |
> | Commits von heute | **keine**; der jüngste ist `6c74520` „Bundesliga-Tipps 2026-12-20" |
>
> **Der Vortagsstand hatte für heute ausdrücklich erwartet, dass der Montagslauf „zum ersten Mal einen vollständigen Spieltag mit vollständiger Tipphistorie" abrechnet.** **Das ist nicht eingetreten.** **Die Spieltage 7 bis 14 bleiben unabgerechnet — zweiundsiebzig Partien.**
>
> ***Ich fasse `lernen.md` nicht an; das verbietet die Nutzervorgabe vom 22.10.2026 unmissverständlich.*** **Ich melde den Befund und sonst nichts** — *mit der Einordnung, dass dies der zweite Montag in Folge ohne Abrechnung ist und die Lücke damit nicht kleiner, sondern größer wird.*

---

## Spielplan 15. Spieltag — heute belegt statt rekonstruiert

| # | Partie | Termin | Belegstärke heute |
|---|---|---|---|
| 1 | **Borussia Dortmund – 1. FSV Mainz 05** | **Fr 08.01.2027, 20:30**, Signal-Iduna-Park | ***sehr gut*** — **`datencenter.dfb.de` amtlich**, dazu `fussballdaten`, `liga-spielplan`; *`sozone.de` nennt Sa 15:30 → verworfen* |
| 2 | **VfB Stuttgart – FC Augsburg** | **Sa 09.01., 15:30**, MHPArena | **gut** — *gestern eine Quelle, heute als zeitgenau angesetzt bestätigt* |
| 3 | **TSG Hoffenheim – SV 07 Elversberg** | **Sa 09.01., 15:30**, PreZero Arena | **gut** — *gestern eine Quelle, heute in der Spieltagsübersicht bestätigt* |
| 4 | **Eintracht Frankfurt – FC Schalke 04** | **Sa 09.01., 15:30**, Deutsche Bank Park | ***sehr gut*** — amtlich und mehrfach bestätigt |
| 5 | **1. FC Köln – SC Freiburg** | **Sa 09.01., 15:30**, RheinEnergieStadion | ***gut — und das ist die wichtigste Hochstufung des Tages:*** die Paarung stand gestern **allein auf einer Ausschlussrechnung**, heute steht sie in der Spieltagsübersicht |
| 6 | **SC Paderborn 07 – RB Leipzig** | **Sa 09.01., 15:30**, Home-Deluxe-Arena | **gut** — `scp07.de` und die heutige Übersicht |
| 7 | **Bor. Mönchengladbach – FC Bayern München** | **Sa 09.01., 18:30**, Borussia-Park | ***sehr gut*** — amtlich; der abweichende 15:30-Stand bleibt verworfen |
| 8 | **SV Werder Bremen – 1. FC Union Berlin** | **So 10.01., 15:30**, Weserstadion | ***gelöst*** — **gestern „Termin ungelöst", heute trägt die Übersicht den Sonntagstermin** |
| 9 | **Hamburger SV – Bayer 04 Leverkusen** | **So 10.01., 17:30**, Volksparkstadion | **gut** — *gestern eine Quelle, heute in der Übersicht bestätigt* |

> ***Wie der gestern offene Termin entschieden wurde, und warum ich das nicht als meinen Verdienst verbuche:*** **Der 20.12.-Lauf stand vor zwei Quellen für Samstag und zwei für Sonntag und hat sich über die Slot-Arithmetik für Sonntag entschieden.** **Die heutige Spieltagsübersicht nennt Sonntag, 10.01., 15:30.** **Die Entscheidung war also richtig — aber sie war am 20.12. eine Strukturüberlegung und ist erst heute ein Beleg.** *Der Unterschied ist wichtig, weil dieselbe Überlegung auch hätte danebenliegen können.*
>
> **Eine Angabe habe ich heute geprüft und verworfen:** **`sozone.de` führt `Dortmund – Mainz` auf Sa 09.01., 15:30.** **Nach Lehre 12 gegen den Spielplan geprüft:** der Freitagstermin ist amtlich belegt und außerdem der einzige Freitagstermin des Spieltags — *ohne ihn hätte der Spieltag acht Samstags- und Sonntagspartien plus eine neunte ohne Slot.* **Verworfen.**
>
> **Und eine Angabe, die wie ein Widerspruch aussieht und keiner ist:** `fotmob` nennt **`Gladbach – Union` für Sa, 16.01.2027.** **Das ist der 16. Spieltag, nicht der 15.** *Nach Lehre 12 geprüft und als nicht einschlägig eingeordnet, nicht als falsch.*

### Belastungsprüfung — weiterhin keine einzige Partie betroffen

| Wettbewerb | Nächster Termin | Vor dem 15. Spieltag? |
|---|---|---|
| **Champions League** | **20./21.01.2027** (Stand 19.12.-Lauf, seither nicht neu belegt) | **nein** |
| **Europa League / Conference League** | Ligaphasen am 10.12. bzw. 17.12.2026 beendet | **nein** |
| **DFB-Pokal** | **Viertelfinale 02./03. und 09./10.02.2027** | **nein** |

> **Kein Verein hat zwischen heute und dem 15. Spieltag ein Pflichtspiel. Lehre 3 löst bei keiner der neun Partien aus.** *Der CL-Termin ist weiterhin eine aus dem Vortagsstand übernommene, heute nicht nachbelegte Angabe — nach Lehre 13 gekennzeichnet. Da er in jeder Lesart nach dem 10.01. liegt, trägt er nichts.*

---

## Tabelle — Endstand des 14. Spieltags, alle Vereine 14 Spiele

**Unverändert gegenüber dem 20.12., weil kein Spiel stattgefunden hat.** *Heute erstmals von außen an der Spitze bestätigt.*

| Pl. | Mannschaft | Sp | Tore | Diff | Pkt |
|---|---|---|---|---|---|
| 1 | **Bayer 04 Leverkusen** | 14 | 36:20 | +16 | **31** |
| 2 | **SC Freiburg** | 14 | 30:15 | +15 | **30** |
| 3 | **Borussia Dortmund** | 14 | 23:13 | +10 | **30** |
| 4 | **FC Bayern München** | 14 | 34:13 | +21 | **29** |
| 5 | **RB Leipzig** | 14 | 38:23 | +15 | **25** |
| 6 | FC Augsburg | 14 | 34:27 | +7 | 21 |
| 7 | SV 07 Elversberg | 14 | 27:28 | −1 | 20 |
| 8 | Eintracht Frankfurt | 14 | 23:29 | −6 | 20 |
| 9 | SV Werder Bremen | 14 | 25:25 | 0 | 19 |
| 10 | TSG Hoffenheim | 14 | 25:25 | 0 | 19 |
| 11 | 1. FC Köln | 14 | 22:20 | +2 | 17 |
| 12 | FSV Mainz 05 | 14 | 27:30 | −3 | 17 |
| 13 | VfB Stuttgart | 14 | 22:25 | −3 | 17 |
| 14 | Hamburger SV | 14 | 14:29 | −15 | 17 |
| 15 | SC Paderborn 07 | 14 | 19:24 | −5 | 13 |
| 16 | FC Schalke 04 | 14 | 11:22 | −11 | 13 |
| 17 | 1. FC Union Berlin | 14 | 12:37 | −25 | 7 |
| 18 | Borussia Mönchengladbach | 14 | 19:36 | −17 | 6 |

> ***Die äußere Gegenprobe, die gestern fehlte, liegt heute vor:*** **`kicker` führt mit 14 Spielen Leverkusen 31, Freiburg 30, Dortmund 30 (schlechtere Differenz, +10 zu +15) und Bayern 29** — **Punkt für Punkt und Platz für Platz die selbst gerechnete Tabelle.** `bulibox` bestätigt die Plätze 1 und 2. *Das ist die erste vollständige äußere Bestätigung der Spitzengruppe seit drei Läufen.*
>
> **Das DFB-Datencenter führt weiterhin 13 Spiele je Verein** (Dortmund 30 vor Leverkusen 28 und Freiburg 27). **Nach Lehre 12 als veralteter Stand eingeordnet, nicht als Widerspruch** — es ist der Stand vor dem 14. Spieltag.
>
> ***Die geratene Tabellenstelle bleibt geraten:*** **Werder und Hoffenheim stehen bei 19 Punkten, 25:25 Toren und 25 erzielten Toren exakt gleich; den entscheidenden direkten Vergleich habe ich auch heute nicht belegt.** **Ich führe Werder auf 9 und Hoffenheim auf 10, weil es irgendeine Reihenfolge braucht, und sage erneut: diese Reihenfolge ist nicht belegt.** *Auf keinen Tipp wirkt sie sich aus — in das Modell gehen nur Tore ein, keine Plätze.*

### Heim- und Auswärtsbilanzen nach 14 Spieltagen

**Tore je Heim- bzw. Auswärtsspiel** (*erzielt / kassiert*; **fett** = *die Seite, die am 15. Spieltag zählt*)**.** **Unverändert; heute vollständig neu gegengerechnet.**

| Mannschaft | Heim | je Spiel | Auswärts | je Spiel |
|---|---|---|---|---|
| **Dortmund** | ***7 Sp, 15:7*** | ***2,1429 / 1,0000*** | 7 Sp, 8:6 | 1,1429 / 0,8571 |
| **Mainz** | 8 Sp, 12:19 | 1,5000 / 2,3750 | ***6 Sp, 15:11*** | ***2,5000 / 1,8333*** |
| **Stuttgart** | ***6 Sp, 11:8*** | ***1,8333 / 1,3333*** | 8 Sp, 11:17 | 1,3750 / 2,1250 |
| **Augsburg** | 8 Sp, 17:10 | 2,1250 / 1,2500 | ***6 Sp, 17:17*** | ***2,8333 / 2,8333*** |
| **Hoffenheim** | ***7 Sp, 14:13*** | ***2,0000 / 1,8571*** | 7 Sp, 11:12 | 1,5714 / 1,7143 |
| **Elversberg** | 7 Sp, 18:12 | 2,5714 / 1,7143 | ***7 Sp, 9:16*** | ***1,2857 / 2,2857*** |
| **Frankfurt** | ***6 Sp, 10:8*** | ***1,6667 / 1,3333*** | 8 Sp, 13:21 | 1,6250 / 2,6250 |
| **Schalke** | 8 Sp, 3:7 | 0,3750 / 0,8750 | ***6 Sp, 8:15*** | ***1,3333 / 2,5000*** |
| **Köln** | ***6 Sp, 15:5*** | ***2,5000 / 0,8333*** | 8 Sp, 7:15 | 0,8750 / 1,8750 |
| **Freiburg** | 8 Sp, 19:9 | 2,3750 / 1,1250 | ***6 Sp, 11:6*** | ***1,8333 / 1,0000*** |
| **Paderborn** | ***7 Sp, 15:11*** | ***2,1429 / 1,5714*** | 7 Sp, 4:13 | 0,5714 / 1,8571 |
| **Leipzig** | 7 Sp, 26:5 | 3,7143 / 0,7143 | ***7 Sp, 12:18*** | ***1,7143 / 2,5714*** |
| **Gladbach** | ***6 Sp, 9:13*** | ***1,5000 / 2,1667*** | 8 Sp, 10:23 | 1,2500 / 2,8750 |
| **Bayern** | 7 Sp, 24:5 | 3,4286 / 0,7143 | ***7 Sp, 10:8*** | ***1,4286 / 1,1429*** |
| **Werder** | ***7 Sp, 17:11*** | ***2,4286 / 1,5714*** | 7 Sp, 8:14 | 1,1429 / 2,0000 |
| **Union Berlin** | 8 Sp, 9:19 | 1,1250 / 2,3750 | ***6 Sp, 3:18*** | ***0,5000 / 3,0000*** |
| **Hamburger SV** | ***6 Sp, 7:10*** | ***1,1667 / 1,6667*** | 8 Sp, 7:19 | 0,8750 / 2,3750 |
| **Leverkusen** | 7 Sp, 21:7 | 3,0000 / 1,0000 | ***7 Sp, 15:13*** | ***2,1429 / 1,8571*** |

| Ligaschnitt | bis 14. Spieltag | Probe |
|---|---|---|
| **Heimtore je Spiel** | **262 in 126 = 2,0793651** | Summe aller Heimtore = 262 ✓ |
| **Auswärtstore je Spiel** | **179 in 126 = 1,4206349** | Summe aller Auswärtstore = 179 ✓ |
| **Tore je Spiel** | 441 in 126 = 3,5000 | Heimspiele je Verein summieren auf 126 ✓ |

> **Die achtzehn Gegenproben sind heute erneut gerechnet und stimmen alle:** für jeden Verein ergibt „Heimtore + Auswärtstore" exakt die Torzahl der Gesamttabelle und „Heimgegentore + Auswärtsgegentore" exakt die Gegentorzahl. **Die Spalten summieren auf 126 Heimspiele, 262 Heimtore, 179 Auswärtstore.**
>
> *Die Normierung lautet unverändert:* **Heimwert = Heimtorquote × (Auswärts-Gegentorquote des Gastes ÷ 2,0793651); Auswärtswert = Auswärtstorquote × (Heim-Gegentorquote des Gastgebers ÷ 1,4206349).**

---

## Direkte Vergleiche — nicht geführt

**Unverändert gegenüber dem 20.12.:** die Belegklasse ist am 19.12. eingestellt worden, und für die neun Paarungen des 15. Spieltags ist kein H2H-Ergebnis recherchiert. **Nach Lehre 8 trüge eine H2H-Serie ohnehin kein „zu null" und schlüge keine Formangabe.** *Ich führe die Tabelle nicht und sage, dass sie fehlt — das ist dieselbe Lücke wie gestern, nicht eine neue.*

## Trainer — eine Lücke geschlossen, vierzehn offen

| Verein | Trainer | Stand |
|---|---|---|
| **Stuttgart** | **`Sebastian Hoeneß`** | ***heute belegt*** — im Amt seit April 2023, von mehreren Quellen übereinstimmend geführt; **kein Wechsel** |
| **Gladbach** | **`Alexander Blessin`** | belegt, heute erneut bestätigt (seit 22.09.2026, nach `Polanski`) |
| **Union Berlin** | **`Jess Thorup`** | belegt, heute erneut bestätigt (seit 30.11.2026, nach `Lustrinelli`) |
| **Schalke** | **`Miron Muslić`** | belegt am 19.12. durch eigene Pressekonferenz |
| **Freiburg** | **`Julian Schuster`** | belegt am 19.12. |
| Dortmund, Mainz, Augsburg, Hoffenheim, Elversberg, Frankfurt, Köln, Paderborn, Leipzig, Bayern, Werder, HSV, Leverkusen | *nicht einzeln nachgeprüft* | — |

> **Die Trainerfrage war gestern als bewusste Lücke ausgewiesen, und heute ist sie ein Stück kleiner:** **bei den drei Vereinen mit dem höchsten Wechselrisiko — Gladbach, Union, Stuttgart — ist die Lage jetzt belegt, und bei keinem hat sich etwas geändert.** **Es gibt keine belegte Wechselmeldung in der Liga, und ich erfinde keine.**
>
> *Was offen bleibt und offen genannt wird:* **dreizehn Trainer sind weiterhin nicht nachgeprüft.** **Die Winterpause ist der klassische Zeitraum für Wechsel**, und der erste Lauf, der wieder eine echte Personallage vorfindet, muss die Liste von Grund auf belegen.

---

# Die Tipps

**Allgemeine Nachrichtenlage:** **Die Bundesliga ist in der Winterpause; seit dem Abpfiff des 14. Spieltags am Sonntagabend ist kein Pflichtspiel gespielt worden.** Die Tabelle, die in die Pause geht, ist heute von außen bestätigt: **Bayer Leverkusen überwintert mit 31 Punkten vor dem SC Freiburg und Borussia Dortmund (je 30, Freiburg mit der besseren Differenz) und dem FC Bayern (29).** **Die einzige Nachrichtenlage mit Tippbezug betrifft Dortmund, und sie ist juristischer, nicht sportlicher Natur:** **Schiedsrichter `Schröder` hat die Reaktion von `Julian Ryerson` nach dessen Gelb-Roter Karte in Leipzig (79.) in den Spielbericht aufgenommen; das DFB-Sportgericht prüft deshalb eine Strafe, die über die automatische Sperre von einem Pflichtspiel hinausgeht.** **Zu `Waldemar Antons` Roter Karte wegen eines Ellenbogeneinsatzes liegt weiterhin kein Urteil vor**; die Berichte erwarten mehrere Spiele. **Für den 15. Spieltag ändert das nichts — beide fehlen gegen Mainz in jeder denkbaren Variante**, und eine längere Sperre wirkt erst auf spätere Spieltage. **`Angelo Stiller` (Stuttgart) und `Baum` (Frankfurt) fehlen gesperrt wie gehabt.** **Ansonsten gilt der Winterpause-Vorbehalt unverändert:** zwischen diesem Stand und dem Anpfiff am 08.01.2027 liegen **achtzehn Tage mit Trainingslagern und einem ab dem 01.01. geöffneten Transferfenster.** **Gladbachs Trainer `Blessin` hat ein bis zwei Winterzugänge in Aussicht gestellt** (Gerüchte nennen `Robert Andrich` und `Danilho Doekhi`, beide **unbestätigt und aus Einzelquellen**), **Union hat Bedarf in Abwehr und Angriff, Schalkes `Baumann` hat Zugänge angekündigt.** ***Kein einziger Transfer ist vollzogen, keine Ausfallmeldung hat Geltung für den 08.01., keine Aufstellung existiert.*** **Die Tipps beruhen daher wie gestern auf Tabelle, Toren und Heim-/Auswärtsbilanz — und auf sonst nichts.** Das ist der vom Routine-Prompt vorgesehene Fall, und er ist hiermit erneut vermerkt.

### Die Regeln, nach denen ich diesen Spieltag angelegt habe

**Vollständig aus `lernen.md` übernommen, dreizehn aktive Lehren, Nummerierung wie dort.** Die Liste läuft gleich, weil `lernen.md` unverändert ist. **Sobald ein Montagslauf eine Lehre ändert, zieht der nächste Abendlauf diese Liste nach** — *heute war nichts nachzuziehen, weil der Montagslauf nichts geschrieben hat.*

1. **Eine Torflaute wiegt schwerer als ein guter Tabellenplatz.**
2. **Ausfälle beim Gegner senken dessen Tore, sie erhöhen nicht automatisch meine.** *Eine Ausfallmeldung ohne Angabe zur Ersatzlösung verschiebt den Tipp nicht.*
3. **Drei Tage nach einem weiten Auswärtsspiel in Europa ein halber Tor-Abschlag**, bei einem Heimspiel in Europa keiner. *Ausnahme: belegter Schonungstermin.*
4. **Aufsteiger und punktloser Tabellenletzter nach Spielweise und Personallage, nicht nach Tabellenplatz oder Heimrecht.**
5. **Die Tabellenposition der Heimmannschaft begründet keinen Auswärtstipp**, solange keine partiebezogene Information dazukommt.
6. **Wenige, grob geschnittene Schwellen, deren Zweige einander ausschließen.**
7. **Eine Sturmnot verhindert keinen Heimsieg, wenn die Flügel treffen.**
8. **Eine H2H-Serie ist belastbarer als eine Formvermutung, aber sie ist kein Schutz** — *sie trägt kein „zu null".*
9. **Die Torschützen stehen oft nicht auf meinen Listen.**
10. **Ein Kaderaufgebot oder eine Startelf schlägt jede Trainingsmeldung und jede Prognose.** *Mannschaftstraining ist kein Kaderaufgebot.*
11. **Ein Tipp steht nicht auf einer offenen Frage.** *Unbelegter Status wird als Schwelle notiert, nicht verrechnet.*
12. **Jede Ergebnisangabe wird gegen den Spielplan geprüft, bevor sie verwendet wird.**
13. **„Undatiert" ist ein Grund zum Nachprüfen, nicht zum Verwerfen.** *Zwei unabhängige Quellen genügen.*

### Zusätzlich: Vorgabe des Nutzers zur Ergebnisverteilung

**Höchstens sechs der neun Tipps dürfen auf 2:1 oder 1:2 lauten, beide Richtungen zusammengezählt.** Dies ist keine Lehre, steht nicht in der Regelliste und wird nicht nach `lernen.md` geschrieben. Die Prüfung steht unten im Abschnitt „Verteilung und Selbstkontrolle".

---

### 1. Borussia Dortmund – 1. FSV Mainz 05
**Freitag, 08.01.2027, 20:30 Uhr, Signal-Iduna-Park**

**Tipp: 2:2**

**Begründung:** Dortmund hat mit 13 Gegentoren die beste Abwehr der Liga und zu Hause erst sieben in sieben Spielen kassiert, **aber mit 23 Toren auch die schwächste Offensive der Spitzengruppe** — nach **Lehre 1** wiegt diese Torflaute schwerer als Platz drei. Mainz ist auswärts die zweitstärkste Offensive der unteren Tabellenhälfte (15 Tore in sechs Auswärtsspielen, 2,50 je Spiel). **`Waldemar Anton` (Rot) und `Julian Ryerson` (Gelb-Rot) fehlen gesperrt** — die halbe rechte Abwehrseite; **nach Lehre 2 rechne ich diese Ausfälle nicht in Mainzer Tore um**, weil keine Ersatzlösung belegt ist.

*Modellwert: **1,8893 : 1,7598** → gerundet 2:2.*

> **Die einzige neue Information des Tages betrifft diese Partie, und sie verschiebt nichts:** **Der Schiedsrichter hat `Ryersons` Reaktion gemeldet, das Sportgericht prüft eine Strafe über das eine Spiel hinaus.** **Ob `Ryerson` ein Spiel oder vier gesperrt wird, ändert für den 08.01. nichts — er fehlt in beiden Fällen.** *Dasselbe gilt für `Anton`, zu dem weiterhin kein Urteil vorliegt.* **Tipprelevant würde ein Urteil erst für den 16. Spieltag.**

**unverändert.** *(Tipp vom 20.12.: 2:2. Modellwert heute neu gerechnet, identisch.)*

---

### 2. VfB Stuttgart – FC Augsburg
**Samstag, 09.01.2027, 15:30 Uhr, MHPArena**

**Tipp: 2:3**

**Begründung:** Augsburg ist die auffälligste Auswärtsmannschaft der Liga — **17:17 Tore in sechs Auswärtsspielen**, also 2,83 erzielt und 2,83 kassiert je Spiel. Stuttgart steht zu Hause bei bescheidenen 1,83 Toren je Spiel, ist bei 17 Punkten stehengeblieben und **verliert `Angelo Stiller` nach dessen Gelb-Roter Karte (89. in Freiburg) für dieses Spiel.** Die Modellrechnung ergibt für beide Seiten fast identische Torerwartungen; **den Ausschlag gibt Augsburgs Auswärtstorquote, nicht Stuttgarts Heimrecht.**

*Modellwert: **2,4981 : 2,6592** → gerundet 2:3.*

> ***Weiterhin die fragilste Zahl des Spieltags, und sie entscheidet die Tendenz:*** **Stuttgarts Heimwert liegt 0,0019 unter der Rundungsgrenze 2,5** — heute mit Brucharithmetik nachgerechnet und bestätigt — **exakt 1309/524 = 2,498092**. **Läge er darüber, hieße der Tipp 3:3 — Remis statt Auswärtssieg.** **Eine inhaltliche Gegeninformation, die ihn über die Grenze hebt, gibt es auch heute nicht**; die einzige Personalie (`Stillers` Sperre) wirkte in die Gegenrichtung und wird nach **Lehre 2** nicht verrechnet. *Dass `Sebastian Hoeneß` als Trainer bestätigt ist, nimmt der Partie immerhin das Trainerrisiko — es hebt aber keine Zahl.*

**unverändert.**

---

### 3. TSG Hoffenheim – SV 07 Elversberg
**Samstag, 09.01.2027, 15:30 Uhr, PreZero Arena**

**Tipp: 2:2**

**Begründung:** Hoffenheim kommt mit dem 5:1 in Berlin und einem ausgeglichenen Gesamtbild (25:25) in die Pause, ist zu Hause aber die durchlässigere Hälfte der eigenen Bilanz — **13 Gegentore in sieben Heimspielen, 1,86 je Spiel.** Elversberg ist als Aufsteiger auswärts schwächer (9:16 in sieben Spielen), hat aber am 14. Spieltag gegen den HSV ein 1:1 geholt. **Nach Lehre 4 tippe ich den Aufsteiger nach Spielweise, nicht nach Platz sieben** — und die ist auswärts defensiv anfällig, aber nie torlos.

*Modellwert: **2,1985 : 1,6808** → gerundet 2:2.*

> **Eine Quelle habe ich hier geprüft und nicht verwendet:** eine Ausfall-Sammelseite nennt für Hoffenheim `Burger` und `Kabak` als gesperrt „bis 21.12." sowie `Bernardo` mit Adduktorenproblemen. **Die Seite ist auf den 19.12. datiert und meint den 14. Spieltag; die genannte Sperrfrist endet heute.** **Nach Lehre 12 und Lehre 11 nicht verwendet** — *für den 09.01. sagt sie nichts.*

**unverändert.**

---

### 4. Eintracht Frankfurt – FC Schalke 04
**Samstag, 09.01.2027, 15:30 Uhr, Deutsche Bank Park**

**Tipp: 2:1**

**Begründung:** Frankfurt ist mit 23:29 Toren die schwächste Mannschaft der oberen Tabellenhälfte und hat gerade 1:4 in Leverkusen verloren, dort zudem **`Baum` per Roter Karte verloren**, der hier gesperrt fehlt. Schalke ist auswärts die bessere Hälfte seiner eigenen Saison (8:15 statt 3:7 zu Hause) und hat zwei Siege aus drei Spielen geholt. **Frankfurts Heimquote von 1,67 Toren je Spiel gegen Schalkes Auswärts-Gegentorquote von 2,50 trägt den knappen Heimsieg** — nach **Lehre 8** aber kein „zu null".

*Modellwert: **2,0038 : 1,2514** → gerundet 2:1.*

**unverändert.**

---

### 5. 1. FC Köln – SC Freiburg
**Samstag, 09.01.2027, 15:30 Uhr, RheinEnergieStadion**

**Tipp: 1:1**

**Begründung:** **Das Duell der beiden besten Spezialisten der Liga für genau diese Rollen.** Köln hat zu Hause 15:5 Tore in sechs Spielen (0,83 Gegentore je Spiel), Freiburg auswärts 11:6 in sechs Spielen (1,00 Gegentore je Spiel) — **beide Abwehrreihen sind in ihrer jeweiligen Rolle die stabilsten der Liga.** Die Normierung dämpft deshalb beide Angriffe auf etwa einen Treffer. **Nach Lehre 5 begründet Kölns Tabellenplatz keinen Auswärtstipp**, und eine partiebezogene Information, die Freiburg nach vorn schiebt, gibt es für den 09.01. nicht.

*Modellwert: **1,2023 : 1,0754** → gerundet 1:1.*

> ***Die wichtigste Hochstufung des Tages betrifft diese Partie, und sie betrifft nicht den Tipp, sondern seinen Grund:*** **Gestern stand die Paarung allein auf einer Ausschlussrechnung — „es blieben Köln und Freiburg übrig".** **Heute steht sie in einer Spieltagsübersicht.** **Der Tipp ist derselbe; das Risiko, dass er auf einer falschen Paarung steht, ist weg.**

**unverändert.**

---

### 6. SC Paderborn 07 – RB Leipzig
**Samstag, 09.01.2027, 15:30 Uhr, Home-Deluxe-Arena**

**Tipp: 3:2**

**Begründung:** **Der Tipp sieht nach einer Überraschung aus und ist die nüchternste Rechnung des Spieltags.** Leipzig ist mit 38 erzielten Toren die beste Offensive der Liga, aber **die Zahl entsteht fast vollständig zu Hause: 26:5 in sieben Heimspielen gegen 12:18 auswärts** — auswärts kassiert Leipzig 2,57 Tore je Spiel. Paderborn ist das Spiegelbild: **15:11 zu Hause, 4:13 auswärts.** Als Aufsteiger wird er nach **Lehre 4** nach Spielweise getippt, nicht nach Platz 15. **Nach Lehre 1 wiegt Leipzigs Auswärtsschwäche schwerer als Platz fünf.**

*Modellwert: **2,6499 : 1,8962** → gerundet 3:2.*

> **Hier steht eine der beiden Korrekturen am Vortagsstand:** **Der Abstand des Leipziger Auswärtswerts zur Rundungsgrenze beträgt 0,3962, nicht 0,2462 wie am 20.12. ausgewiesen.** *Reiner Rechenfehler, keine Tippwirkung — 1,8962 rundet so oder so auf 2.*

**unverändert.**

---

### 7. Borussia Mönchengladbach – FC Bayern München
**Samstag, 09.01.2027, 18:30 Uhr, Borussia-Park**

**Tipp: 1:2**

**Begründung:** Gladbach ist Tabellenletzter mit 6 Punkten und 36 Gegentoren und hat zu Hause 9:13 Tore in sechs Spielen; gegen Schalke stand die Torschussbilanz lange 19:5 für die Borussia, und sie verlor trotzdem — **nach Lehre 4 tippe ich den Tabellenletzten nach Personallage und Spielweise, nicht nach Heimrecht.** Bayern ist auswärts deutlich schwächer als zu Hause (**10:8 in sieben Auswärtsspielen gegen 24:5 zu Hause**), hat in Hamburg 0:0 gespielt und liegt mit 29 Punkten auf Platz vier. **Genau diese Auswärtsschwäche hält den Tipp knapp** — das Modell gibt Bayern 2,18 Tore, nicht vier.

*Modellwert: **0,8244 : 2,1788** → gerundet 1:2.*

> **Der Vorbehalt von gestern ist heute etwas konkreter und bleibt doch unverrechenbar:** **Trainer `Blessin` hat ein bis zwei Winterzugänge in Aussicht gestellt; Gerüchte nennen `Robert Andrich` und `Danilho Doekhi`.** **Beide stammen aus Einzelquellen, keiner ist vollzogen.** **Nach Lehre 11 wird ein unbelegter Status nicht verrechnet** — *und nach Lehre 2 würde selbst ein vollzogener Zugang ohne Angabe zur Wirkung keinen Tipp verschieben.* **`Blessin` ist als Trainer heute erneut bestätigt; ein Wechsel steht dort nicht an.**

**unverändert.**

---

### 8. SV Werder Bremen – 1. FC Union Berlin
**Sonntag, 10.01.2027, 15:30 Uhr, Weserstadion** *(Termin heute belegt — gestern noch offen)*

**Tipp: 4:1**

**Begründung:** **Unions Auswärtsbilanz ist die schlechteste Einzelzahl der Liga: 3:18 Tore in sechs Auswärtsspielen, also 0,50 erzielte und 3,00 kassierte Tore je Spiel.** Dazu sechs Niederlagen in Folge, 7 Punkte, 37 Gegentore und zuletzt ein 1:5 gegen Hoffenheim. Werder steht zu Hause bei 17:11 Toren in sieben Spielen (2,43 je Spiel). **Nach Lehre 5 wäre Unions Tabellenplatz allein kein Argument** — das Argument ist die Auswärts-Gegentorquote, und die ist partiebezogen.

*Modellwert: **3,5038 : 0,5531** → gerundet 4:1.*

> ***Die zweitfragilste Rundung, unverändert und erneut nachgerechnet:*** **Werders Heimwert liegt 0,0038 über der Grenze 3,5.** Läge er darunter, hieße der Tipp **3:1** — *gleiche Tendenz, andere Höhe.* **Ich folge dem Modell und sage ausdrücklich, dass vier Tore auf vier Tausendstel Abstand stehen.**
>
> **Was heute dazukommt:** **Union hat nach Berichtslage Bedarf in Abwehr *und* Angriff und steht mit −20 bis −25 Tordifferenz auf einem direkten Abstiegsplatz; ein Kaderumbau im Januar ist angekündigt, aber kein Transfer vollzogen.** *Die 3,00 Gegentore je Auswärtsspiel bleiben damit die am wenigsten haltbare Grundlage dieses Spieltags — genau wie gestern, und das ist kein neuer Befund, sondern ein fortbestehender.*

**unverändert.**

---

### 9. Hamburger SV – Bayer 04 Leverkusen
**Sonntag, 10.01.2027, 17:30 Uhr, Volksparkstadion**

**Tipp: 1:3**

**Begründung:** Der HSV hat mit 14 erzielten Toren die schwächste Offensive der Liga und trifft zu Hause nur 1,17-mal je Spiel — **nach Lehre 1 wiegt das schwerer als die 17 Punkte und der Mittelfeldplatz.** Leverkusen überwintert als Tabellenführer mit 36 Toren und ist auch auswärts torstark (**15:13 in sieben Spielen, 2,14 je Spiel**), zuletzt mit dem 4:1 gegen Frankfurt. **Nach Lehre 8 trägt der Tipp kein „zu null"** — der HSV hat zu Hause in sechs Spielen sieben Tore erzielt.

*Modellwert: **1,0420 : 2,5140** → gerundet 1:3.*

> **Die drittfragilste Rundung: Leverkusens Auswärtswert liegt 0,0140 über der Grenze 2,5.** Läge er darunter, hieße der Tipp **1:2** — **gleiche Tendenz, andere Höhe, und ein dritter Tipp in der 2:1/1:2-Zählung.** *Auch dann bliebe die Vorgabe des Nutzers mit drei von neun weit eingehalten.*

**unverändert.**

---

## Verteilung und Selbstkontrolle

### Übersicht der neun Tipps

**Die Spalte „Abstand" ist heute neu gerechnet; zwei Werte des Vortagsstands waren falsch und sind hier berichtigt (fett kursiv markiert).**

| # | Partie | Termin | **Tipp** | Modellwert | Abstand zur nächsten Rundungsgrenze | Änderung |
|---|---|---|---|---|---|---|
| 1 | Dortmund – Mainz | Fr 20:30 | **2:2** | 1,8893 : 1,7598 | ***0,3893*** / 0,2598 | **unverändert** |
| 2 | Stuttgart – Augsburg | Sa 15:30 | **2:3** | 2,4981 : 2,6592 | ***0,0019*** / 0,1592 | **unverändert** |
| 3 | Hoffenheim – Elversberg | Sa 15:30 | **2:2** | 2,1985 : 1,6808 | 0,3015 / 0,1808 | **unverändert** |
| 4 | Frankfurt – Schalke | Sa 15:30 | **2:1** | 2,0038 : 1,2514 | 0,4962 / 0,2486 | **unverändert** |
| 5 | Köln – Freiburg | Sa 15:30 | **1:1** | 1,2023 : 1,0754 | 0,2977 / 0,4246 | **unverändert** |
| 6 | Paderborn – Leipzig | Sa 15:30 | **3:2** | 2,6499 : 1,8962 | 0,1499 / ***0,3962*** | **unverändert** |
| 7 | Gladbach – Bayern | Sa 18:30 | **1:2** | 0,8244 : 2,1788 | 0,3244 / 0,3212 | **unverändert** |
| 8 | Werder – Union | So 15:30 | **4:1** | 3,5038 : 0,5531 | ***0,0038*** / 0,0531 | **unverändert** |
| 9 | HSV – Leverkusen | So 17:30 | **1:3** | 1,0420 : 2,5140 | 0,4580 / ***0,0140*** | **unverändert** |

**Summe der getippten Tore: 18 Heimtore, 17 Auswärtstore in neun Partien** — 2,00 / 1,89 je Spiel gegen den Ligaschnitt von 2,08 / 1,42. **Vier der neun Tipps sehen die Auswärtsmannschaft vorn**, bei einem Ligaschnitt, der Heimmannschaften 0,66 Tore je Spiel voraus sieht. *Unverändert gegenüber gestern, und unverändert unerklärt — siehe Selbstkontrolle 5.*

### Prüfung der Nutzervorgabe zur Ergebnisverteilung

**Die Prüfung erfolgt, nachdem alle neun Tipps standen, und vor dem Speichern.**

| Tipp | Partien | Anzahl |
|---|---|---|
| **2:1** | Partie 4 (Frankfurt – Schalke) | **1** |
| **1:2** | Partie 7 (Gladbach – Bayern) | **1** |
| **zusammen 2:1 und 1:2** | | ***2 von 9*** |

> ***Die Grenze von sechs ist eingehalten, mit vier Tipps Abstand. Es war nichts zu ändern, und es wurde nichts geändert.***
>
> **Der schlechteste Fall ist ebenfalls geprüft, wie es die Vorgabe für hebende Schwellen verlangt:** **Es gibt an diesem Spieltag keine Schwellen** (Begründung unten). **Was es gibt, sind drei fragile Rundungen, und eine davon könnte einen weiteren 1:2-Tipp erzeugen:** **kippte Partie 9 unter die Grenze 2,5, lautete sie 1:2** statt 1:3. **Dann wären es drei von neun.** **Auch im schlechtesten Fall reißt die Grenze nicht, und kein anderer Tipp müsste nachgeben.**
>
> *Unterschreiten ist kein Ziel: Sechs wäre erlaubt, zwei ist kein Verdienst, und es wurde kein Tipp verschoben, um Abstand zu gewinnen.*

### Vom Modell zum Tipp — die Rundungen

**Gerundet wird kaufmännisch: ab 0,5 aufwärts.** **Drei der achtzehn Werte liegen näher als 0,02 an ihrer Grenze.**

| Wert | Abstand | Folge beim Kippen | Tendenz betroffen? |
|---|---|---|---|
| **Stuttgarts Heimwert 2,4981** | **0,0019 unter 2,5** | 2:3 → **3:3** | ***JA — Auswärtssieg würde Remis*** |
| **Werders Heimwert 3,5038** | **0,0038 über 3,5** | 4:1 → **3:1** | nein |
| **Leverkusens Auswärtswert 2,5140** | **0,0140 über 2,5** | 1:3 → **1:2** | nein |

> ***Zur Rechenweise, weil sie heute der eigentliche Beitrag dieses Laufs ist:*** **Alle achtzehn Werte sind mit exakter Brucharithmetik gerechnet** (`fractions.Fraction`, Divisoren 262/126 und 179/126 als Brüche statt als gerundete Dezimalzahlen), **damit die Hundertstel-Entscheidungen nicht an Gleitkommafehlern hängen.** **Die Werte des 20.12. sind dadurch alle achtzehn bestätigt** — **die beiden Fehler des Vortagsstands steckten nicht in den Modellwerten, sondern in der Abstandsspalte darüber.** *Das ist die gutartige Variante des Fehlers, aber es ist einer.*

### Warum dieser Spieltag weiterhin ohne Schwellen angelegt ist

**Der 20.12.-Lauf hat Schwellen mit der Begründung abgelehnt, dass ihr Auslöser neunzehn Tage lang unprüfbar bleibt. Heute sind es achtzehn Tage, und die Begründung trägt unverändert** — mit einem Zusatz, der heute sichtbar geworden ist:

> **Die einzige Information, die seit gestern eingetroffen ist, war eine Verfahrensmeldung zu einer bereits feststehenden Sperre** — **also genau die Art von Nachricht, auf die eine Schwelle nicht wartet, weil sie den Tipp nicht bewegt.** **Hätte ich gestern eine Schwelle „falls `Ryerson` länger gesperrt wird" gebaut, wäre sie heute ausgelöst worden und hätte nichts verändert.** *Das ist kein Beweis, dass Schwellen nutzlos sind, aber es ist ein Datenpunkt für Lehrenvorschlag 55.*

### Welche Lehre wo gewirkt hat

**Die Nutzervorgabe vom 22.10.2026 verlangt diesen Abschnitt für alle neun Partien, einschließlich der Fälle, in denen ich bewusst gegen eine Lehre entschieden habe.**

| # | Partie | Wirkende Lehre | Wie sie gewirkt hat |
|---|---|---|---|
| 1 | Dortmund – Mainz | **1**, **2** und ***heute zusätzlich 11*** | **Lehre 1** hält den Dortmunder Heimwert bei 1,89 trotz Platz drei und bester Abwehr — 23 Tore in 14 Spielen sind eine Torflaute. **Lehre 2** hält `Antons` und `Ryersons` Sperren aus der Rechnung. ***Lehre 11 ist heute neu dazugekommen:*** die offene Frage „wie lang wird `Ryerson` gesperrt" wird **nicht verrechnet**, weil sie unbelegt ist — *und sie wirkt ohnehin erst auf den 16. Spieltag* |
| 2 | Stuttgart – Augsburg | **2**, *und eine bewusste Grenzentscheidung* | **Lehre 2** hält `Stillers` Sperre aus der Rechnung. **Die Rundung 2,4981 → 2 ist allein die Modellregel** — *und ich sage erneut offen, dass hier eine Tendenz an 0,0019 hängt* |
| 3 | Hoffenheim – Elversberg | **4**, ***heute zusätzlich 12*** | Elversberg ist als **Aufsteiger** nach Spielweise getippt, nicht nach Platz sieben. ***Lehre 12 hat heute aktiv etwas verhindert:*** eine Ausfallliste, die „den nächsten Spieltag" nennt, aber auf den 19.12. datiert, **wurde gegen den Spielplan geprüft und als Liste zum 14. Spieltag erkannt** — *und damit nicht verwendet* |
| 4 | Frankfurt – Schalke | **2** und **8** | **Lehre 2** hält `Baums` Sperre aus der Rechnung. **Lehre 8** verbietet das „zu null" gegen Schalke, obwohl Schalkes Auswärtsoffensive schwach ist |
| 5 | Köln – Freiburg | **5** und **8** | **Lehre 5**: Kölns elfter Platz begründet keinen Freiburger Auswärtstipp, solange nichts Partiebezogenes dazukommt — und es kommt nichts dazu. **Lehre 8**: trotz zweier exzellenter Defensivbilanzen kein 0:0 und kein „zu null" |
| 6 | Paderborn – Leipzig | **1** und **4** | **Lehre 1**: Leipzigs Platz fünf schützt nicht vor einer Auswärtsbilanz von 12:18. **Lehre 4**: Paderborn ist nach seiner Heimspielweise getippt, nicht nach Platz 15 |
| 7 | Gladbach – Bayern | **4**, **5** und ***heute zusätzlich 11*** | **Lehre 4**: der **Tabellenletzte** wird nach Spielweise getippt, nicht nach Heimrecht — das hält den Gladbacher Wert bei 0,82. **Lehre 5** wirkt *gegen* mich: sie verbietet, den Auswärtstipp mit Gladbachs Tabellenplatz zu begründen, deshalb trägt ihn Bayerns Auswärtsquote. ***Lehre 11 neu:*** die Transfergerüchte `Andrich`/`Doekhi` sind **notiert und nicht verrechnet** |
| 8 | Werder – Union | **5** | **Lehre 5**: Nicht Unions siebzehnter Platz trägt den Tipp, sondern die partiebezogene Auswärts-Gegentorquote von 3,00 je Spiel |
| 9 | HSV – Leverkusen | **1** und **8** | **Lehre 1**: Die schwächste Offensive der Liga wiegt schwerer als Platz 14 und 17 Punkte. **Lehre 8**: kein „zu null" gegen den HSV im eigenen Stadion |

**Wo ich bewusst gegen eine Lehre entschieden habe:**

| Lehre | Partie | Entscheidung und Begründung |
|---|---|---|
| **Lehre 6** *(wenige, grob geschnittene Schwellen)* | **alle neun** | ***Ich habe erneut gar keine Schwellen gebaut, und das ist eine Abweichung, kein Erfüllen.*** Lehre 6 fordert *wenige* Schwellen, nicht *keine*. **Begründung oben; sie ist heute um einen Datenpunkt reicher, aber nicht um ein Argument.** *Wenn der Montagslauf das anders sieht, ist der Einwand berechtigt* |
| **Lehre 11** *(kein Tipp auf einer offenen Frage)* | **alle neun** | ***Formal steht jeder dieser neun Tipps auf offenen Fragen*** — keine Personallage, keine Aufstellung, keine Trainerbestätigung für dreizehn Vereine. **Ich verrechne den unbelegten Status nicht, notiere ihn aber als pauschalen Winterpause-Vorbehalt statt als Schwelle.** *Buchstabe verletzt, Zweck erfüllt; der Routine-Prompt verlangt ausdrücklich, in der Pause trotzdem zu tippen und sie zu vermerken* |
| **Lehre 10** *(Kaderaufgebot schlägt Prognose)* | **alle neun** | **Nicht anwendbar:** es existiert für keine Partie ein Kaderaufgebot, eine Startelf oder auch nur eine Prognose. **Lehre 10 ist an diesem Spieltag leer** |

### Selbstkontrolle — Befunde über meine eigene Arbeit

1. ***Zwei Zahlen des Vortagsstands waren falsch, und nur weil ich nachgerechnet habe statt abzuschreiben, ist es aufgefallen.*** **Partie 1 Heimwert: 0,3893 statt 0,2402; Partie 6 Auswärtswert: 0,3962 statt 0,2462.** **Beide Fehler betragen exakt 0,1500** — *das sieht nach einem systematischen Griff in die falsche Zeile aus, nicht nach Zufall.* **Keine Tippwirkung, weil beide Werte weit von ihrer Grenze liegen** — **aber hätte der Fehler einen Grenzfall getroffen, hätte er eine Tendenz verschoben.** ***Das ist der wichtigste Befund dieses Laufs über die eigene Arbeit.***
2. **Ich habe heute an einem Tag ohne Spiele weniger recherchiert als an einem Spieltag — sechs Suchen statt fünfzehn.** **Das halte ich für angemessen und nenne es trotzdem**, damit nicht der Eindruck entsteht, dieser Stand beruhe auf derselben Breite wie der vom 20.12. *Vier der sechs Suchen hatten verwertbare Treffer, zwei kaum.*
3. **Die H2H-Vergleiche sind weiterhin nicht geführt, und dreizehn Trainer sind weiterhin nicht nachgeprüft.** **Beides ist begründet, beides bleibt eine Lücke.** *Immerhin: die drei Vereine mit dem höchsten Trainerrisiko sind seit heute belegt.*
4. ***Eine Tabellenstelle ist weiterhin geraten*** (Werder/Hoffenheim, Platz 9 und 10). **Der direkte Vergleich war auch heute nicht zu belegen, und ich habe nicht eigens danach gesucht.** *Das ist eine Suche, die ich hätte machen können und nicht gemacht habe.*
5. **Der Trend, den ich nicht erklären kann, ist unverändert da:** **Vier von neun Tipps sehen die Auswärtsmannschaft vorn**, obwohl der Ligaschnitt Heimmannschaften 0,66 Tore je Spiel voraus sieht. **Ich habe auch heute nicht geprüft, ob das Verfahren systematisch dazu neigt** — *und an einem spielfreien Tag wäre genau dafür Zeit gewesen.*
6. ***Dass alle neun Tipps unverändert bleiben, ist das Ergebnis einer Prüfung und nicht ihr Ersatz.*** **Geprüft wurden: Spielplan (eine Änderung — Termin gelöst), Tabelle (keine), Bilanzen (keine), Sperren (eine Verfahrensmeldung, keine Tippwirkung), Trainer (eine Bestätigung), Transfers (nichts Vollzogenes).** **Keine dieser Prüfungen hat einen Grund zur Änderung ergeben.** *Wenn an den nächsten siebzehn Abenden dasselbe gilt, wird dieser Abschnitt siebzehnmal dasselbe sagen — und das ist dann auch die Wahrheit.*

### Lehrenvorschläge für den Montagslauf

**Der Abendlauf ändert `lernen.md` nicht.** Diese Vorschläge stehen hier, damit der Montagslauf sie übernehmen oder verwerfen kann.

- **Lehrenvorschlag 60 (neu, aus diesem Lauf):** ***Ein Stand, der unverändert übernommen wird, wird nachgerechnet und nicht abgeschrieben.*** **Heute hat genau das zwei Fehler im Vortagsstand gefunden.** *Die Regel kostet an einem spielfreien Tag ein paar Minuten und hätte am 20.12. den Fehler verhindert, der dort entstanden ist.*
- **Lehrenvorschlag 61 (neu, aus diesem Lauf):** ***Eine Ausfallliste ohne ausdrückliche Spieltagsnummer ist gegen das Datum ihrer Erstellung zu prüfen, nicht gegen ihre eigene Behauptung, sie betreffe „den nächsten Spieltag".*** Heute hat Lehre 12 das aufgefangen; **als eigene Regel wäre es schneller.**
- **Weiterhin offen aus früheren Läufen:** **55** (Schwellenzweige gegen die aktiven Lehren prüfen), **56** (Schonungs-Ausnahme der Lehre 3 zu eng), **57** (Lehre 12 gilt auch für selbst formulierte Suchanfragen), **58** (Regel für Rundungen im Hundertstelbereich), **59** (Paarungslisten per Ausschluss kennzeichnen und gegenprüfen). ***Lehrenvorschlag 59 hat sich heute erledigt im besten Sinn:*** die per Ausschluss gewonnene Paarung `Köln – Freiburg` ist von außen bestätigt — **die Regel wäre trotzdem richtig.**
- **Die Datengrundlage für zwei offene Prüfaufträge aus `lernen.md` liegt seit gestern vor** (`Hložek` hat trotz Wadenproblem begonnen und getroffen; Schalke hat zu Hause getroffen). **Sie sind weiterhin unbeantwortet, weil der Montagslauf heute nicht geschrieben hat.**

---

## Heute geprüft und verworfen

| Angabe | Quelle | Warum verworfen |
|---|---|---|
| **`Dortmund – Mainz` „Sa 09.01., 15:30"** | `sozone.de` | **Lehre 12**: amtlicher Freitagstermin 20:30 belegt; ohne ihn hätte der Spieltag keinen Freitagsslot und eine Partie zu viel am Wochenende |
| **`Gladbach – Union` „Sa 16.01.2027"** | `fotmob` | **Kein Widerspruch — das ist der 16. Spieltag.** Nach Lehre 12 geprüft und als nicht einschlägig eingeordnet |
| **Ausfallliste „42 Spieler bei 8 Klubs für den nächsten Spieltag"** | `scoresahead` | **Datiert 19.12., meint den 14. Spieltag** (genannte Sperrfristen enden am 21.12.). **Für den 09.01. ohne Aussage** |
| **Tabelle mit 13 Spielen je Verein** (Dortmund 30, Leverkusen 28, Freiburg 27) | `datencenter.dfb.de` | **Lehre 12**: Stand vor dem 14. Spieltag, als veraltet eingeordnet, nicht als Widerspruch |
| **Flashscore-Übersichten „21. / 34. Spieltag"** | `flashscore` | **Saison 2025/26**, eine Seite als 488 Tage alt ausgewiesen. **Nicht einschlägig** |
| **Sperrmeldungen zu `Anton` von 2016 und 2021** | `sport1`, `vfb.de` | **Lehre 12**: andere Saisons, anderer Verein. **Nicht verwendet** |
| **Transfergerüchte `Andrich` / `Doekhi` zu Gladbach** | `bulinews` | **Nicht verworfen, aber nicht verrechnet** — Einzelquelle, kein Vollzug. **Lehre 11** |
| **Verletzungsmeldung `Mühlhaus` (Eintracht Frankfurt)** | `radiofrankfurt` | **Frauen-Bundesliga.** Dieser Lauf tippt die Herren-Bundesliga. **Nicht einschlägig** |

---

## Ausblick — was der nächste Lauf vorfindet

**Der nächste Abendlauf feuert am 22.12.2026 um 23:01 MEZ und findet denselben 15. Spieltag vor — siebzehn Tage vor dessen Anpfiff.**

| Was | Status beim nächsten Lauf | Was zu tun ist |
|---|---|---|
| **Die neun Tipps** | unverändert tippbar | **Vergleich mit diesem Stand ist Pflicht.** *Erwartung: erneut neunmal „unverändert" — aber erst nach Prüfung, nicht statt ihrer* |
| **Die Modellwerte** | **nachgerechnet und bestätigt** | ***Erneut nachrechnen, nicht abschreiben*** — heute hat genau das zwei Fehler gefunden |
| **`Ryersons` Strafmaß** | **Verfahren läuft beim DFB-Sportgericht** | ***Die lohnendste Nachrecherche der nächsten Tage.*** **Wirkt nicht auf den 15., sondern auf den 16. Spieltag** |
| **`Antons` Strafmaß** | **kein Urteil** | Nachprüfen; die Berichte erwarten mehrere Spiele |
| **Der Spielplan** | **vollständig belegt** | **Keine offene Stelle mehr.** *Nur gegenprüfen, falls die DFL nachterminiert* |
| **`lernen.md`** | **unverändert, Abrechnung des 14. Spieltags fehlt** | **Lesen, anwenden, melden — nicht schreiben** |

> ***Die zwei Dinge, die sich in dieser Pause noch ändern können:*** **das Transferfenster ab 01.01.2027** — **Gladbach (ein bis zwei Zugänge angekündigt), Union (Kaderumbau), Schalke (Zugänge angekündigt)** —, **und Trainerwechsel, für die die Winterpause der klassische Zeitraum ist.** ***Gladbach und Union sind genau die beiden Mannschaften, deren Modellwerte auf den extremsten Zahlen der Liga stehen*** (Gladbach 1,50 Heimtore, Union 3,00 Auswärtsgegentore). **Ein Zugang, der dort einschlägt, ist die einzige Information, die in dieser Pause einen Tipp bewegen kann.**
>
> **Der 24.12. ist Donnerstag** — **dort gilt die vollständige Neunerliste in der Benachrichtigung**, auch wenn alle neun Tipps unverändert sind. Danach wieder am 31.12. und am 07.01.
>
> **Und die Meldung, die der nächste Montagslauf vorfindet:** ***die Abrechnung der Spieltage 7 bis 14 steht weiterhin aus — zweiundsiebzig Partien, und seit heute ein Montag mehr.***

---

## Quellen dieses Laufs

**`WebFetch` war nicht nutzbar; alle Angaben stammen aus `WebSearch`-Zusammenfassungen.** Die sechs Suchen dieses Laufs:

| # | Suche | Wesentliche Treffer |
|---|---|---|
| 1 | *15. Spieltag Spielplan 8.–10.01.2027 Anstoßzeiten* | **`datencenter.dfb.de`**, `anstosszeiten`, `fussballdaten`, `liga-spielplan`, `t-online`, `sozone` — ***alle neun Partien mit Datum und Uhrzeit; `Werder – Union` am Sonntag*** |
| 2 | *DFB-Sportgericht Sperre `Anton`* | `dfb.de`, `sport1`, `fussballdaten`, `90min`, `sport.de` — **kein Urteil; Ellenbogeneinsatz, Rot nach Videobeleg; mehrere Spiele erwartet** |
| 3 | *Trainerwechsel Winterpause Gladbach / Union / Stuttgart* | `wikipedia` (de/en), `baykusen`-Trainerliste, `newsflash24` — **`Hoeneß` (Stuttgart, seit 04/2023), `Blessin` (Gladbach, seit 22.09.26), `Thorup` (Union, seit 30.11.26)** |
| 4 | *Tabelle nach dem 14. Spieltag* | **`kicker`**, `bulibox`, `datencenter.dfb.de`, `sportschau` — ***31 / 30 / 30 / 29 bestätigt; DFB-Datencenter noch bei 13 Spielen*** |
| 5 | *Wintertransfers Gladbach / Union* | `bmg-news`, `bulinews`, `diebewertung`, `reviersport`, `bundesliga.com` — **`Blessin` kündigt ein bis zwei Zugänge an; `Andrich`/`Doekhi` als Gerüchte; Union mit Bedarf in Abwehr und Angriff; Schalke kündigt Zugänge an** |
| 6 | *`Ryerson` Sperre Länge / Verletzungslage 21.12.* | `ruhrnachrichten`, `tribuna`, `sport.de`, `90min`, `scoresahead`, `flashscore` — ***Sonderbericht des Schiedsrichters, Sportgerichtsprüfung, Dauer offen; keine brauchbare Ausfallliste für den 15. Spieltag*** |

*Sechs Suchen, davon vier mit verwertbaren Treffern. Ein `WebFetch`-Versuch, gescheitert. Alle achtzehn Modellwerte lokal mit exakter Brucharithmetik nachgerechnet.*
