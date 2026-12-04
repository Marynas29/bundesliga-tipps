# Bundesliga-Tipps – 12. Spieltag 2026/27 (Stand: 03.12.2026, Abendlauf)

**Lauf-Zeitpunkt:** Donnerstag, 03.12.2026, ab 21:05 UTC — **also 22:05 MEZ.**
**Vortagsstand:** 02.12.2026 (Abendlauf), **12. Spieltag** — *archiviert in `archiv/2026-12-02.md`.*
**Wochentag geprüft:** `date` meldet `Thu Dec  3 21:04:39 UTC 2026`. ***Es ist Donnerstag — für die Benachrichtigung gilt damit nach Nutzervorgabe die vollständige Form: alle neun Partien einzeln, mit Anstoßzeit, Tipp und dem Vermerk „geändert von …" bzw. „unverändert".***

> ***Der bestimmende Umstand dieses Laufs: die beiden offenen Fragen des Vortagsstands sind beantwortet, und zwar beide in dieselbe Richtung — gegen eine Änderung.*** **Frankfurt – Dortmund endete 5:2 nach 90 Minuten, Bochum – Augsburg 1:2 nach 90 Minuten. Keines der beiden Spiele ging in die Verlängerung.** *Damit greift die Trennlinie, die ich gestern gezogen habe („Abschlag nur nach 120 Minuten"), bei keiner dieser Partien —* ***Schwelle P6n und Schwelle P10 sind erledigt, ohne ausgelöst zu haben, und beide Tipps bleiben stehen.***

**Ein Bundesligaspiel ist seit dem Vortagsstand nicht gespielt worden.** *Der 11. Spieltag endete am Sonntag, der 12. beginnt morgen.* ***Tabelle, Heim- und Auswärtsquoten und beide Ligaschnitte sind deshalb Zeile für Zeile identisch mit dem Vortagsstand*** — **in das Modell fließen nur Bundesligaergebnisse, und es hat keine gegeben.** *Ich habe alle achtzehn Modellwerte heute dennoch einzeln nachgerechnet; sie stimmen auf die zweite Stelle mit dem Vortagsstand überein.*

***Alle neun Tipps bleiben heute unverändert.*** **Das ist kein Nichtstun, sondern das Ergebnis zweier aufgelöster Fragen und dreier Korrekturen am eigenen Stand** — *die Korrekturen stehen unten in einem eigenen Abschnitt, weil die Projektanweisungen sie ausdrücklich verlangen.*

---

## Ergebnis dieses Laufs in acht Sätzen

1. **Beide Pokalspiele, die gestern bei Redaktionsschluss liefen, sind in 90 Minuten entschieden worden** — *Frankfurt 5:2 gegen Dortmund, Augsburg 1:2 in Bochum* — **und damit fällt für Frankfurt und Augsburg jeder Abschlag weg.**
2. ***Neun von neun Tipps unverändert; die gestrige Änderung an Partie 3 (4:1 → 3:1) hält und wird heute durch eine neue Quelle gestützt,*** *die für Leverkusen zusätzlich ein Europa-League-Spiel gegen Beşiktaş nennt.*
3. **Kompany hat die Torwartfrage auf der Donnerstags-Pressekonferenz beantwortet: `Jonas Urbig` ist raus, `Sven Ulreich` steht im Tor** — *damit ist die eine Hälfte von Schwelle P1n belegt, die andere (`Upamecano`) nicht, und die Schwelle löst nicht aus.*
4. ***Drei Korrekturen am Vortagsstand:*** **Bayerns Ausfallliste war unvollständig** (*`Gnabry`, `Davies`, `Saibari` fehlten darin*)**, Freiburgs `Muslija` fehlt gesperrt und nicht verletzt, und die heute gefundene Meldung „Gladbachs `Sander` gesperrt" ist für die Bundesliga falsch.**
5. ***Die Paderborn-Lücke ist nach sechs Tagen geschlossen:*** **`Timur Gayret` fehlt mit Kreuzbandverletzung, und Paderborns Trainer heißt `Ralf Kettemann`** — *beides widerlegt die gestrige Negativaussage „reist ohne Ausfälle".*
6. ***Die Selbstkritik des Vortags ist abgearbeitet, soweit es ging:*** **H2H-Bilanzen liegen heute für fünf von neun Partien vor, gestern für eine von neun.**
7. **Das Quellenproblem des Tages ist neu und benennbar:** ***`WebFetch` scheitert bei `www.bundesliga.com` und `profis.eintracht.de` an der Namensauflösung*** — **beide Hosts müssten in den Netzwerkeinstellungen der Sitzung freigegeben werden**; *genau diese beiden Seiten hätten die teuerste offene Frage dieses Laufs beantwortet.*
8. ***Die teuerste offene Frage bleibt `Ritsu Dōan` bei Partie 7*** — **und ich baue dazu bewusst keine Schwelle, weil die einzige Beobachtung, die ich von Frankfurt ohne `Dōan` habe, ein 5:2 mit drei Toren von `Ebnoutalib` ist.**

---

## Hinweis zur Quellenlage (bitte zuerst lesen)

***`WebFetch` ist zum vierundfünfzigsten Tag in Folge nicht nutzbar, aber heute mit einer neuen und genauer benennbaren Ursache.*** **Zwei Abrufe sind an der DNS-Auflösung gescheitert, nicht an der Seite selbst:**

| Host | Fehler | Was dort gestanden hätte |
|---|---|---|
| `www.bundesliga.com` | ***`getaddrinfo ENOTFOUND`*** | **die amtliche Übersicht „Voraussichtliche Aufstellungen und Ausfälle am 12. Spieltag"** — *die einzige Quelle, die alle achtzehn Vereine in einer Liste führt* |
| `profis.eintracht.de` | ***`getaddrinfo ENOTFOUND`*** | **Eintrachts eigene Spielvorschau „Vier im Visier"** — *die Vereinsquelle zu `Dōan`, also zur fragilsten Zahl dieses Stands* |

> ***Das ist kein Recherchefehler und keine Sperre der Seiten, sondern die Netzwerkeinstellung dieser Sitzung.*** **Nach der Fehlermeldung des Werkzeugs müssen beide Hosts in den Netzwerkeinstellungen freigegeben werden, damit ich sie lesen kann.** *Ich habe es nach dem zweiten gleichartigen Fehler nicht mit weiteren Seiten versucht, wie die Fehlermeldung es verlangt.* **Alle Angaben dieses Stands beruhen deshalb erneut auf `WebSearch`-Zusammenfassungen** — *ich habe von der `bundesliga.com`-Übersicht nur das, was eine Suchzusammenfassung daraus zitiert hat, und das ist weniger und schlechter prüfbar als die Seite selbst.*

**Weiterhin nicht erreichbar:** `www.kicker.de` (*Volltext*), `datencenter.dfb.de`, `www.transfermarkt.de`, `www.weltfussball.de`, alle Vereinsseiten.

---

## Zum Stand des Lernabgleichs — sieben leere Montage, der achte liegt nach dem Spieltag

**`lernen.md` ist heute gegen `origin/main` geprüft und unverändert:** ***ein einziger Commit, datiert 22.10.2026.*** *Die Datei enthält Abrechnungen für den 5. und 6. Spieltag und dreizehn aktive Lehren.*

***Die Spieltage 7 bis 11 sind gespielt und nicht abgerechnet.*** **Der Montagslauf „Bundesliga-Lernabgleich" hat seit dem 22.10.2026 nichts geschrieben** — *das sind sieben Montage.* **Die offenen Prüfaufträge am Ende von `lernen.md` beziehen sich noch auf den 7. Spieltag und sind unbeantwortet.**

> ***Was das für diesen Lauf bedeutet, und ich sage es zum wiederholten Mal unverblümt:*** **ich tippe nach Lehren, die aus zwei Spieltagen stammen, deren Bilanz 7 von 18 richtigen Tendenzen lautet — also innerhalb der Schwankung des blinden Ratens.** *Die fünf Spieltage, die seither gespielt wurden und die diese Lehren bestätigen oder widerlegen könnten, sind nicht ausgewertet.* ***Der Abendlauf darf `lernen.md` nicht schreiben, und ich schreibe sie nicht.*** **Die Lehrenvorschläge unten sind der einzige Weg, auf dem Erkenntnisse dieses Laufs je in das Gedächtnis gelangen — und sie stauen sich dort inzwischen auf.**

---

## Korrekturen am Vortagsstand — drei Stück, alle ausdrücklich benannt

***Die Projektanweisungen verlangen, Korrekturen am Vortagsstand ausdrücklich zu nennen. Hier sind sie, bevor irgendein Tipp kommt.***

### Korrektur 1 — Bayerns Ausfallliste war unvollständig

**Der Vortagsstand führte bei Bayern `Kane`, `Musiala`, `Laimer`, `Neuer`, die `Kimmich`-Sperre und `Upamecano` als angeschlagen.** ***Heute nennt Kompany auf der Pressekonferenz zusätzlich `Serge Gnabry` und `Alphonso Davies` als „noch nicht im Kader, in der letzten Phase der Wiedereingliederung" sowie `Ismael Saibari` mit Syndesmoseverletzung am Sprunggelenk*** (*`sport1`, `ran.joyn`, `fussballnationalmannschaft`, `fcbinside`, `thehardtackle`*)**.**

***Wichtig für die Ehrlichkeit dieses Stands: das ist keine Verschlechterung seit gestern, sondern eine Lücke in meiner gestrigen Liste.*** **`Gnabry` und `Davies` sind Wiedereingliederungsfälle, waren also schon gestern und auch während der fünf Heimspiele außen vor, aus denen Bayerns Quote von 4,20 Toren je Heimspiel stammt.** *Ich hatte sie nicht, weil ich gestern nach den Pokalausgängen und nicht nach Bayerns Kader gesucht habe.*

**Warum die Korrektur den Tipp nicht senkt:** ***weil die Quote 4,20 empirisch ist und genau in dem Zeitraum entstanden ist, in dem diese Spieler fehlten.*** *Sie zweimal abzuziehen — einmal in der Quote, einmal als Nachricht — wäre doppelte Verrechnung.* **`Michael Olise` ist nach Kompanys Worten fit, und Bayern hat am Dienstag 6:1 gegen Hertha gewonnen.**

### Korrektur 2 — Freiburgs `Muslija` fehlt gesperrt, nicht verletzt

**Der Vortagsstand schrieb: „Bei Freiburg fehlen `Jordy Makengo` und `Florent Muslija`", ohne Grund.** ***Heute nennt eine Vorschau ausdrücklich eine Sperre als Grund für `Muslijas` Fehlen.*** *Für den Tipp ändert das nichts — fehlt ist fehlt —,* **aber es ändert die Belegklasse: eine Sperre ist nachprüfbar und datierbar, eine unbegründete Ausfallnennung nicht.**

### Korrektur 3 — „Gladbachs `Sander` gesperrt" ist für die Bundesliga falsch

***Dies ist die wichtigste Korrektur des Tages, und sie ist ein Treffer für Lehrenvorschlag 3 des Vortagsstands.*** **Eine heute gefundene Vorschau führt `Philipp Sander` als „nach seiner Roten Karte gesperrt" für Leverkusen – Gladbach.** ***Das habe ich gegengeprüft, und es ist für die Bundesliga unzutreffend:***

- **Die Rote Karte fiel in der *zweiten Pokalrunde* gegen den Karlsruher SC** (*Notbremse gegen `Shio Fukuda`, Gelb zurückgenommen und in Rot geändert*)**.**
- **Das DFB-Sportgericht hat `Sander` für *zwei Pokalspiele* gesperrt.** ***„Für die Bundesliga gilt die Sperre nicht"*** (*`aachener-zeitung`, `gladbachlive`, `90min`, `gladbachtotal`, `ligaportal` — das Urteil ist rechtskräftig*)**.**
- **`Sander` ist am Samstag also spielberechtigt.**

> ***Genau dieser Fall stand gestern als Lehrenvorschlag 3 im Stand: „Eine Sperre des DFB-Sportgerichts gilt nicht wettbewerbsübergreifend, und diese Regel gehört in die Lehren, weil sie in beide Richtungen täuscht."*** **Gestern war der Belegfall `Medina`/`Gruda`/`Kimmich`, heute ist es `Sander` — und heute hätte die Täuschung mich einen Spieler zu Unrecht streichen lassen.** *Der Vorschlag hat damit innerhalb eines Tages einen zweiten, unabhängigen Belegfall. **Er ist vorrangig zu entscheiden.***

---

## Spielplan 12. Spieltag — unverändert, heute erneut gegengeprüft

***Alle neun Anstoßzeiten sind unverändert gegenüber dem Vortagsstand.*** **Zwei neue Zeitangaben sind heute aufgetreten und beide verworfen** (*siehe unten*)**.**

| # | Partie | Termin | Belegklasse heute |
|---|---|---|---|
| 1 | **FC Bayern München – SC Paderborn 07** | **Fr 04.12., 20:30**, Allianz Arena | ***primär***: `fcbayern.com` mit eigenem Vorbericht zum 12. Spieltag; **heute erneut**: `kicker`-Aufstellungsseite „bayern-gegen-paderborn-2026", `sportsmole`, `thehardtackle` |
| 2 | **RB Leipzig – 1. FSV Mainz 05** | **Sa 05.12., 15:30**, Red Bull Arena | ***primär***: `bundesliga-gruppe` (*Sky/DAZN*); **heute erneut**: `comunio` und `yahoo` zum 05.12., 15:30 |
| 3 | **Bayer 04 Leverkusen – Borussia Mönchengladbach** | **Sa 05.12., 15:30**, BayArena | ***primär***: `bayer04.de` mit eigener Terminierungsmeldung; **heute erneut**: `tipsterio`, `wetttippsheute`, `mightytips` zum 05.12. |
| 4 | **1. FC Union Berlin – Hamburger SV** | **Sa 05.12., 15:30**, Alte Försterei | ***primär***: `hsv.de`; **heute erneut**: `sportschau` (*rbb*) nennt Samstag 15:30 und das 250. Bundesligaspiel Unions, `kicker`-Aufstellungsseite „union-gegen-hsv-2026", `news.de` |
| 5 | **SC Freiburg – TSG Hoffenheim** | **Sa 05.12., 15:30**, Europa-Park Stadion | **sekundär**, *heute erneut*: `comunio` und `theplayoffs` führen den 05.12.; ***weiterhin keine Vereinsseite gefunden — das ist die letzte Terminlücke dieses Stands, sechster Tag*** |
| 6 | **FC Augsburg – 1. FC Köln** | **Sa 05.12., 15:30**, WWK Arena | ***primär***: `fc.de` mit eigener Terminierungsmeldung; **heute erneut**: `news.de` und `ligainsider` zum 05.12., 15:30 |
| 7 | **Eintracht Frankfurt – SV Werder Bremen** | **Sa 05.12., 18:30**, Deutsche Bank Park | ***primär***: `profis.eintracht.de` (*eigene Vorschau „Vier im Visier"*), `anstosszeiten.de`; **heute erneut**: `sport.de` und `wetttippsheute` nennen „Samstag, 5. Dezember 2026, 18:30 Uhr, Deutsche Bank Park" |
| 8 | **FC Schalke 04 – Borussia Dortmund** | **So 06.12., 15:30**, Veltins-Arena | ***primär***: `schalke04.de`, `sport.de` (*DAZN*); **heute erneut**: `flashscore` und `ligainsider` nennen 15:30, `kicker`-Aufstellungsseite „schalke-gegen-dortmund-2026" |
| 9 | **SV 07 Elversberg – VfB Stuttgart** | **So 06.12., 17:30**, Ursapharm-Arena | ***primär***: `DFB-Datencenter`, `vfb.de`; **heute erneut**: `tipsterio` zum 06.12., `kicker`-Aufstellungsseite „elversberg-gegen-stuttgart-2026" |

> ***Heute neu aufgetreten und nach Lehre 12 verworfen:***
>
> - **„17:30" für Partie 7** (*aus einer Suchzusammenfassung, die sich auf eine `comunio`/`whoscored`-Vorschau stützt*) — ***verworfen:*** **drei Quellen, darunter Eintrachts eigene Vorschau und `anstosszeiten.de`, nennen 18:30.** *17:30 ist die Anstoßzeit von Partie 9 am Sonntag; die Verwechslung liegt nahe.*
> - **„14:30" für Partie 8 und „16:30" für Partie 9** (*beide aus `bundesliga.com`-Liveticker-URLs der englischsprachigen Ausgabe*) — ***verworfen:*** **die Bundesliga spielt sonntags um 15:30 und 17:30; beide Werte sind gegenüber den primären Quellen genau eine Stunde zu früh und damit erkennbar eine Zeitzonenangabe und keine Anstoßzeit.**
>
> *Die Widersprüche der Vortage bleiben verworfen:* **`t-online`s Samstagstermin für Partie 1, die Ticketportale mit dem 5.12. für Partie 9, `anstosszeiten.de` mit Partie 2 als Freitagsspiel, `fanline`s „14:30" für Partie 5.**

### Belastungsprüfung — DFB-Pokal-Achtelfinale, jetzt vollständig abgepfiffen

***Dies ist die Tabelle, auf die es heute ankam: aus zehn Einträgen sind zehn abgepfiffene Spiele geworden, und es bleibt bei genau einem über 120 Minuten.***

| Verein | Pokalspiel | Ausgang | Minuten | Abstand zum Ligaspiel | Abschlag |
|---|---|---|---|---|---|
| **Stuttgart** | Di 01.12., Dynamo Dresden (H) | ***2:1 gewonnen***, weiter | 90 | **5,5 Tage** | **nein** |
| **Köln** | Di 01.12., bei Holstein Kiel | ***2:5 verloren***, ausgeschieden | 90 | ***93 h = 3,9 Tage*** | **nein** |
| **Bayern** | Di 01.12., Hertha BSC (H) | ***6:1 gewonnen***, weiter | 90 | 3,0 Tage | **nein** (*Heimspiel*) |
| **Gladbach** | Di 01.12., Darmstadt 98 (H) | ***1:2 verloren***, ausgeschieden | 90 | 3,8 Tage | **nein** (*Heimspiel*) |
| **Leverkusen** | Mi 02.12., RB Leipzig (H) | ***4:5 n.V.***, ausgeschieden | ***120*** | ***≈64,5 h = 2,7 Tage*** | ***ja, −0,50*** |
| **Leipzig** | Mi 02.12., bei Leverkusen | ***5:4 n.V. gewonnen***, weiter | ***120*** | ***≈64,5 h = 2,7 Tage*** | ***ja, −0,50 — ohne Wirkung*** |
| **Freiburg** | Mi 02.12., bei Kaiserslautern | ***gewonnen***, weiter | 90 | ***69,5 h = 2,9 Tage*** | **nein** |
| **Frankfurt** | Mi 02.12., 20:45, Bor. Dortmund (H) | ***5:2 gewonnen***, weiter — ***heute aufgelöst*** | ***90*** | 70 h | ***nein — P10 erledigt*** |
| **Dortmund** | Mi 02.12., 20:45, bei Frankfurt | ***2:5 verloren***, ausgeschieden — ***heute aufgelöst*** | ***90*** | 4,8 Tage | **nein** |
| **Augsburg** | Mi 02.12., 20:45, bei VfL Bochum | ***2:1 gewonnen***, weiter — ***heute aufgelöst*** | ***90*** | ***67 h = 2,8 Tage*** | ***nein — P6n erledigt*** |

**Nicht im Achtelfinale und damit ohne Mittwochsbelastung: Paderborn, Mainz, Union, HSV, Hoffenheim, Werder, Schalke, Elversberg.**

> ***Die Auflösung der beiden offenen Spiele ist die Nachricht dieses Laufs, und sie ist eine Nicht-Nachricht für die Tipps.*** **Frankfurt gewann 5:2** (*`Burkardt` 16. per Elfmeter, `Ebnoutalib` 67., 81., 90+4., `Chaibi` 90+2.; Dortmund durch `Fábio Silva` 52. und `Nmecha` 86.; 59.600 Zuschauer*) — **in 90 Minuten.** **Augsburg gewann 1:2 in Bochum** (*`Miyoshi` 14. für Bochum, `Gregoritsch` 54., `Rieder` 88. per Foulelfmeter; Schiedsrichter `Sven Jablonski`*) — **in 90 Minuten.**
>
> ***Damit ist meine gestrige Trennlinie zum ersten Mal auf die Probe gestellt worden, und sie hat genau das getan, was sie sollte: nichts.*** **Beide Schwellen, die ich gestern auf eine Verlängerung gesetzt habe, waren an eine Bedingung gebunden, die nicht eingetreten ist.** *Hätte ich gestern „Pokal ja/nein" statt „120 Minuten ja/nein" gewählt, stünden heute drei Tipps anders —* ***und ich hätte für diese Änderungen keinen anderen Grund als eine Methodenentscheidung, die keine Abrechnung geprüft hat.*** **Die Lücke in Lehre 3 bleibt damit offen und bleibt Sache des Montagslaufs** (*Lehrenvorschlag 1*)**.**
>
> ***Eine neue Angabe zur Belastung, die ich nenne und nicht verrechne:*** **eine `tipsterio`-Vorschau schreibt, Leverkusens Trainer müsse die Belastung steuern, weil nach dem Pokalspiel gegen Leipzig „am Donnerstag das Europa-League-Spiel gegen Beşiktaş" anstehe; `Andrichs` Wadenverletzung wird auf ein „2:0 in Zagreb" datiert, was Leverkusens Teilnahme am Europapokal unabhängig stützt.** *Der genannte Donnerstag kann nicht der 03.12. sein — das Pokalspiel war am 02.12., und niemand spielt an zwei aufeinanderfolgenden Tagen.* ***Also ist entweder der 10.12. gemeint oder die Angabe ist fehlerhaft; ich löse das nicht auf und verrechne es nicht.*** **Als Richtungsangabe stützt es Schwelle P3: eine Mannschaft mit 120 Minuten im Rücken und einem Europapokalspiel vor der Brust rotiert eher.**

---

## Trainer der achtzehn Vereine — zwei Angaben heute erstmals belegt, drei Fehlangaben verworfen

| Verein | Trainer | Belegklasse heute |
|---|---|---|
| **Paderborn** | ***`Ralf Kettemann`*** | ***heute erstmals belegt***: **mit eigenem Zitat, er wolle den Schwung aus dem 8:1 gegen Schalke nutzen** — *schließt die Trainerlücke bei Paderborn* |
| **Union Berlin** | `Jess Thorup` | **bestätigt**: `sport1`, `sportschau` (*rbb*), `ligaportal` zum Debüt am Samstag; *Vorgänger `Mauro Lustrinelli` entlassen* |
| **Frankfurt** | ***`Dino Toppmöller`*** | ***gegenbestätigt***: **Eintrachts eigener Kanal `tv.eintracht.de` führt Toppmöller als Cheftrainer**; *eine heutige Vorschau nannte `Adolf Hütter` —* ***verworfen*** |
| **Dortmund** | `Kovac` | **sekundär**: `kicker`-Aufstellungsprognose |
| **Schalke** | `Miron Muslic` | **sekundär**, heute mehrfach: `kicker`, `bundesliga.com`-Zusammenfassung, `flashscore` |
| **Leipzig** | `Demichelis` | **sekundär**: `comunio`-Aufstellungsprognose |
| **Freiburg** | `Julian Schuster` | **sekundär**: `theplayoffs`-Aufstellungsprognose |
| **Hoffenheim** | `Christian Ilzer` | **primär** (*Vortag*): `kicker`-Zitat; **heute erneut**: `theplayoffs` |
| **Stuttgart** | `Hoeneß` | **sekundär**: `kicker`-Aufstellungsprognose |
| **HSV** | `Merlin Polzin` | **sekundär**, heute: **war krank, soll laut Co-Trainer `Loïc Favé` am Samstag verfügbar sein** |
| **Köln** | `René Wagner` | **primär** (*Vortag*): `fc.de`; **heute erneut**: `comunio` nennt Wagner |
| **Leverkusen** | `Carles Martínez Novell` | **primär** (*Vortag*): eigene Pressekonferenz; ***`fotmob` führt weiter veraltet `Kasper Hjulmand` — vierter Tag in Folge erkannt und verworfen*** |
| **Bayern** | `Vincent Kompany` | ***primär***: eigene Pressekonferenz heute, gemeinsam mit `Christoph Freund` |
| **Elversberg** | `Wagner` (*Vorname nicht belegt*) | **sekundär**: `kicker`, `comunio` |
| **Augsburg** | *`Manuel Baum` (Vortagsstand)* | ***heute nicht gegenbestätigt und strittig*** — *siehe Vorbehalt unten* |
| *Übrige drei* | *unverändert aus dem Vortagsstand* | *keine Gegenmeldung heute* |

> ***Verworfen nach Lehre 12:*** **`Lukas Kwasniok` als Paderborner Trainer** (*eine Vorschau von 2023; Wikipedia datiert seine Paderborner Zeit auf 2021–2025*)**, `Adolf Hütter` als Frankfurter Trainer, `Kasper Hjulmand` als Leverkusener Trainer.**
>
> ***Ein ungelöster Widerspruch, den ich offenlege:*** **Augsburgs Trainer.** *Der Vortagsstand führt `Manuel Baum` mit `fcaugsburg.de` als primärer Quelle.* **Heute nennt ein Bericht zum Bochum-Spiel `Uwe Rösler`, eine Überschrift zum Köln-Spiel bringt `Kwasniok` ins Spiel, und keine der heutigen Quellen bestätigt `Baum`.** ***Ich löse das nicht auf und lasse den Vortagsstand stehen, weil er die bessere Belegklasse hat.*** *Für den Tipp ist es ohne Folgen —* **die Trainerfrage bewegt keinen Modellwert**, *und ich nenne sie, weil eine unbemerkte Trainerverwechslung bei einer Pressekonferenzauswertung teuer würde.*

---

## Tabelle nach dem 11. Spieltag — unverändert

***Kein Bundesligaspiel gespielt, keine Zeile bewegt. Pokalergebnisse fließen nicht in das Modell ein.***

| Pl. | Mannschaft | Sp | S-U-N | Tore | Diff | Pkt |
|---|---|---|---|---|---|---|
| 1 | **Borussia Dortmund** | 11 | 7-3-1 | 18:9 | +9 | **24** |
| 2 | **FC Bayern München** | 11 | 6-5-0 | 30:10 | +20 | **23** |
| 3 | **SC Freiburg** | 11 | 7-2-2 | 23:12 | +11 | **23** |
| 4 | **RB Leipzig** | 11 | 7-1-3 | 34:16 | +18 | **22** |
| 5 | **Bayer 04 Leverkusen** | 11 | 7-1-3 | 26:18 | +8 | **22** |
| 6 | SV Werder Bremen | 11 | 5-4-2 | 24:18 | +6 | 19 |
| 7 | Eintracht Frankfurt | 11 | 4-4-3 | 18:22 | −4 | 16 |
| 8 | FC Augsburg | 11 | 4-3-4 | 27:21 | +6 | 15 |
| 9 | VfB Stuttgart | 11 | 4-2-5 | 17:17 | 0 | 14 |
| 10 | 1. FC Köln | 11 | 3-4-4 | 16:15 | +1 | 13 |
| 11 | SC Paderborn 07 | 11 | 3-4-4 | 16:16 | 0 | 13 |
| 12 | FSV Mainz 05 | 11 | 4-1-6 | 21:23 | −2 | 13 |
| 13 | SV 07 Elversberg | 11 | 4-1-6 | 17:24 | −7 | 13 |
| 14 | Hamburger SV | 11 | 4-1-6 | 10:24 | −14 | 13 |
| 15 | TSG Hoffenheim | 11 | 4-0-7 | 16:22 | −6 | 12 |
| 16 | **FC Schalke 04** | 11 | 1-4-6 | 6:19 | −13 | **7** |
| 17 | **1. FC Union Berlin** | 11 | 1-4-6 | 9:28 | −19 | **7** |
| 18 | Borussia Mönchengladbach | 11 | 1-2-8 | 15:29 | −14 | 5 |

> ***Drei neue, ungesuchte Gegenproben, die alle aufgehen.*** **Eine Paderborn-Vorschau nennt den Verein „11. mit 13 Punkten aus 11 Spielen" — das bestätigt Zeile 11 vollständig** (*Platz, Punkte, Spiele*)**.** **Dieselbe Quelle nennt als letzte beiden Paderborner Ergebnisse „8:1 gegen Schalke" und davor „0:4 in Leverkusen" — das bestätigt den 11. und den 10. Spieltag und zugleich Schalkes Zeile.** **Ein Yahoo-Vorbericht nennt Leipzig „Fünfter mit 22 Punkten" — das bestätigt Zeile 4** (*Leipzig und Leverkusen stehen beide bei 22; die Reihenfolge entscheidet die Tordifferenz, +18 vor +8, also ist Leipzig Vierter und Leverkusen Fünfter —* ***Yahoos „Fünfter" ist damit eine Abweichung um einen Platz, die ich nenne und nicht übernehme***)**.** **Eine Freiburg-Vorschau nennt „Freiburg Dritter mit 23 Punkten, Hoffenheim 15. mit 12" — das bestätigt die Zeilen 3 und 15.**
>
> ***Eine vierte Gegenprobe über Frankfurt, die eine Lücke meines Modells sichtbar macht:*** **mehrere Berichte datieren `Dōans` Verletzung auf „das 2:2 gegen Stuttgart" am 11. Spieltag.** *Das bestätigt unabhängig je ein Remis in Frankfurts `4-4-3` und Stuttgarts `4-2-5`.*
>
> *Die inneren Gegenproben des Vortags gelten unverändert:* **Siege 76 = Niederlagen 76; 76 + 23 Remispartien = 99 Partien; Torsumme erzielt 343 = kassiert 343; Heimtore 209 + Auswärtstore 134 = 343; Heimspiele 99 = Auswärtsspiele 99.**

### Heim- und Auswärtsquoten — unverändert

**Tore je Heim- bzw. Auswärtsspiel** (*erzielt / kassiert*; **fett** = *die Seite, die am 12. Spieltag zählt*)**.** ***Keine Bewegung gegenüber dem Vortagsstand; alle achtzehn Vereine stehen bei elf Spielen.***

| Mannschaft | Heim | je Spiel | Auswärts | je Spiel |
|---|---|---|---|---|
| **Dortmund** | *6 Sp, 11:5* | *1,83 / 0,83* | **5 Sp, 7:4** | **1,40 / 0,80** |
| **Bayern** | **5 Sp, 21:5** | **4,20 / 1,00** | 6 Sp, 9:5 | 1,50 / 0,83 |
| **Freiburg** | **6 Sp, 16:7** | **2,67 / 1,17** | 5 Sp, 7:5 | 1,40 / 1,00 |
| **Leipzig** | **5 Sp, 23:2** | **4,60 / 0,40** | 6 Sp, 11:14 | 1,83 / 2,33 |
| **Leverkusen** | **5 Sp, 14:5** | **2,80 / 1,00** | 6 Sp, 12:13 | 2,00 / 2,17 |
| **Werder** | 6 Sp, 17:8 | 2,83 / 1,33 | **5 Sp, 7:10** | **1,40 / 2,00** |
| **Frankfurt** | **5 Sp, 8:7** | **1,60 / 1,40** | 6 Sp, 10:15 | 1,67 / 2,50 |
| **Augsburg** | **6 Sp, 12:8** | **2,00 / 1,33** | 5 Sp, 15:13 | 3,00 / 2,60 |
| **Stuttgart** | 5 Sp, 9:7 | 1,80 / 1,40 | **6 Sp, 8:10** | **1,33 / 1,67** |
| **Elversberg** | **5 Sp, 12:9** | **2,40 / 1,80** | 6 Sp, 5:15 | 0,83 / 2,50 |
| **Hoffenheim** | 6 Sp, 11:12 | 1,83 / 2,00 | **5 Sp, 5:10** | **1,00 / 2,00** |
| **HSV** | 5 Sp, 6:7 | 1,20 / 1,40 | **6 Sp, 4:17** | **0,67 / 2,83** |
| **Mainz** | 6 Sp, 9:13 | 1,50 / 2,17 | **5 Sp, 12:10** | **2,40 / 2,00** |
| **Köln** | 5 Sp, 11:4 | 2,20 / 0,80 | **6 Sp, 5:11** | **0,83 / 1,83** |
| **Paderborn** | 6 Sp, 14:7 | 2,33 / 1,17 | **5 Sp, 2:9** | **0,40 / 1,80** |
| **Schalke** | **6 Sp, 1:5** | **0,17 / 0,83** | 5 Sp, 5:14 | 1,00 / 2,80 |
| **Union Berlin** | **6 Sp, 7:12** | **1,17 / 2,00** | 5 Sp, 2:16 | 0,40 / 3,20 |
| **Gladbach** | 5 Sp, 7:11 | 1,40 / 2,20 | **6 Sp, 8:18** | **1,33 / 3,00** |
| **Ligaschnitt** | ***99 Sp, 209 Tore*** | ***2,11*** | ***99 Sp, 134 Tore*** | ***1,35*** |

*Die Normierung lautet unverändert:* **Heimwert = Heimtorquote × (Auswärts-Gegentorquote des Gastes ÷ 2,1111); Auswärtswert = Auswärtstorquote × (Heim-Gegentorquote des Gastgebers ÷ 1,3535).** ***Beide Divisoren sind unverändert, weil in der Liga keine Tore gefallen sind.***

---

## Direkte Vergleiche — heute fünf von neun statt gestern eine von neun

***Der Vortagsstand hat sich selbst vorgeworfen, Lehre 8 nicht anzuwenden: H2H lag nur für Partie 2 vor, für acht Partien war nicht einmal gesucht worden.*** **Das habe ich heute nachgeholt, soweit die Quellenlage es zuließ.**

| # | Partie | H2H-Befund | Belegklasse |
|---|---|---|---|
| 1 | **Bayern – Paderborn** | ***Bayern hat alle sechs bisherigen Duelle gewonnen*** | **brauchbar** — *stützt die Tendenz, nicht die Höhe* |
| 2 | **Leipzig – Mainz** | ***widersprüchlich*** — *Vortagsstand: „Mainz führt 5:3 bei 2 Remis" (10 Spiele); heute: „20 Pflichtspiele, Leipzig 9 Siege, 4 Remis, Mainz 7"* | ***nicht brauchbar*** — **die beiden Zählungen sind nicht in Einklang zu bringen** |
| 3 | **Leverkusen – Gladbach** | ***110 Duelle: Leverkusen 45 Siege, 37 Remis, Gladbach 28; Leverkusen in den letzten 13 direkten Duellen unbesiegt (9 Siege)*** | **brauchbar und stark** — *stützt die Tendenz* |
| 4 | **Union – HSV** | ***in sich widersprüchlich*** — *„5 Siege Union, 2 Remis, 2 HSV", dazu ein Torverhältnis 8:6 „leicht für die Hamburger"; neun Spiele und 8:6 Tore passen nicht zu fünf Unionsiegen* | ***nur die Richtung brauchbar***, **die Zahlen nicht** |
| 5 | **Freiburg – Hoffenheim** | ***36 Pflichtspiele: Freiburg 15 Siege, 13 Remis, Hoffenheim 8*** | **brauchbar** — *stützt die Tendenz* |
| 6 | **Augsburg – Köln** | ***nichts gefunden*** | **Lücke** |
| 7 | **Frankfurt – Werder** | ***nichts Aktuelles gefunden*** — *zwei Treffer betrafen das Rückspiel bzw. die Vorsaison und sind verworfen* | **Lücke** |
| 8 | **Schalke – Dortmund** | ***nur veraltet*** — *zwei Gesamtbilanzen (140 bzw. 160 Spiele), beide mit Dortmund vorn, jüngstes genanntes Duell ein 2:2 vom 11.03.2023* | ***nach Lehre 12 nicht verwendet*** — **eine Bilanz, deren jüngster Eintrag dreieinhalb Jahre alt ist, ist keine Serie** |
| 9 | **Elversberg – Stuttgart** | ***nichts gefunden*** — *Elversberg ist Aufsteiger, ein Bundesliga-H2H existiert kaum* | **Lücke, strukturell** |

> ***Was dieser Abschnitt für die Tipps leistet, und was nicht.*** **Nach Lehre 8 ist eine H2H-Serie belastbarer als eine Formvermutung, aber sie trägt kein „zu null".** *Drei Befunde sind brauchbar (Partien 1, 3, 5), und* ***alle drei stützen die Tendenz, die mein Modell ohnehin vorgibt*** — **sie bewegen keinen einzigen Tipp.** *Das ist ein ehrliches, aber mageres Ergebnis:* ***H2H hat heute nichts entschieden, es hat nur nichts widerlegt.*** **Vier Partien bleiben Lücken, und bei Partie 2 und 4 sind die gefundenen Zahlen in sich widersprüchlich** — *was nach Lehre 12 heißt: nicht verwenden, nicht glätten.*

---

# Die Tipps

**Allgemeine Nachrichtenlage:** *Das Achtelfinale des DFB-Pokals ist vollständig gespielt, und die zwei Spiele, die gestern bei Redaktionsschluss noch liefen, sind beide in 90 Minuten entschieden worden.* ***Die bestimmende Nachricht ist Frankfurts 5:2 gegen Dortmund: `Younes Ebnoutalib` traf dreifach (67., 81., 90+4.), `Burkardt` per Elfmeter (16.), `Chaibi` (90+2.) — und Dortmund, der Tabellenführer, ist nach dem dritten Spiel ohne Sieg aus dem Pokal.*** **Die zweite ist Augsburgs 2:1 in Bochum durch einen Foulelfmeter von `Fabian Rieder` in der 88. Minute, womit fünf Bundesligisten im Viertelfinale stehen (Bayern, Stuttgart, Freiburg, Frankfurt, Augsburg, dazu Leipzig) und Köln, Gladbach und Dortmund ausgeschieden sind.** *Die dritte ist Bayerns Torwartfrage:* ***`Jonas Urbig` ist nach seiner Schädelprellung — der dritten Kopfverletzung des Jahres — für Freitag aus, `Sven Ulreich` steht im Tor***, *und `Kimmich` bleibt in der Liga gesperrt.* **Dazu: `Jess Thorup` gibt am Samstag sein Union-Debüt im 250. Bundesligaspiel des Vereins, `Ritsu Dōan` fehlt Frankfurt seit dem 11. Spieltag mit einer Sprunggelenkverletzung, und bei Gladbach ist `Philipp Sander` entgegen einer heutigen Vorschau in der Liga spielberechtigt.**

### Die Regeln, nach denen ich diesen Spieltag angelegt habe

**Vollständig aus `lernen.md` übernommen, dreizehn aktive Lehren, Nummerierung wie dort.** ***Die Liste läuft gleich, weil `lernen.md` unverändert ist*** (*ein Commit, 22.10.2026; heute gegen `origin/main` geprüft*). **Sobald ein Montagslauf eine Lehre ändert, zieht der nächste Abendlauf diese Liste nach.**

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

***Höchstens sechs der neun Tipps dürfen auf 2:1 oder 1:2 lauten, beide Richtungen zusammengezählt.*** **Dies ist keine Lehre, steht nicht in der Regelliste und wird nicht nach `lernen.md` geschrieben.** *Die Prüfung steht unten im Abschnitt „Verteilung und Selbstkontrolle".*

---

### 1. FC Bayern München – SC Paderborn 07
**Freitag, 04.12.2026, 20:30 Uhr, Allianz Arena**

**Tipp: 4:0**
***unverändert***

**Modell: Bayern 4,20 × (1,80 ÷ 2,1111) = 3,58 → 4; Paderborn 0,40 × (1,00 ÷ 1,3535) = 0,30 → 0.** *Abstand zur Rundungsgrenze:* ***Bayern 0,08 über 3,5***, *Paderborn 0,20 unter 0,5 — beide unverändert.*

**Begründung.** Bayern hat zu Hause 21 Tore in fünf Spielen erzielt (4,20 je Spiel) und am Dienstag im Pokal 6:1 gegen Hertha nachgelegt; Paderborn hat in fünf Auswärtsspielen **zwei** Tore erzielt (0,40 je Spiel) und ist auswärts die schwächste Offensive der Liga. **Nach Lehre 8 stützt der direkte Vergleich die Tendenz: Bayern hat alle sechs bisherigen Duelle gewonnen — und nach derselben Lehre trägt diese Serie trotzdem kein „zu null" aus sich heraus.** *Die 0 für Paderborn steht auf 0,30 und damit auf der Quote, nicht auf der Serie.*

***Die Torwartfrage ist heute entschieden, und sie entscheidet den Tipp nicht.*** **`Vincent Kompany` hat auf der Pressekonferenz am Donnerstag erklärt: „Jonas ist auf jeden Fall morgen raus" — `Urbig` fällt mit Schädelprellung aus, es wird symptomatisch behandelt, und `Sven Ulreich` (38) steht im Bundesliga-Heimspiel im Tor** (*`sport1`, `ran.joyn`, `fussballnationalmannschaft`, `ad-hoc-news`, `nordbayern`*)**.** *`Urbig` war im Pokalspiel von `Gustaf Nilsson` am Kopf getroffen und nach einer Stunde ausgewechselt worden;* **es ist seine dritte Kopfverletzung in diesem Jahr.**

**Bayerns vollständige Ausfallliste, heute erstmals zusammenhängend belegt:** `Manuel Neuer` (*Fuß*), `Jonas Urbig` (*Schädelprellung*), `Harry Kane` (*Knöchel*), `Jamal Musiala` (*Oberschenkel*), `Konrad Laimer`, **`Serge Gnabry` und `Alphonso Davies`** (*beide „letzte Phase der Wiedereingliederung", noch nicht im Kader; Kompany hofft auf einen der beiden gegen Slavia Prag*), **`Ismael Saibari`** (*Syndesmose, Sprunggelenk*), dazu **`Joshua Kimmich` gesperrt** (*Einspruchsverhandlung erst am 10.12.*) und **`Dayot Upamecano` weiter fraglich** (*`thehardtackle` nennt eine Knieverletzung; eine zweite Quelle nennt ihn „nach dem Pokalspiel fraglich", eine dritte meldet Entwarnung —* ***der Widerspruch ist nicht aufgelöst***)**.** **`Michael Olise` ist nach Kompanys Worten fit.**

***Warum neun bis zehn Ausfälle diesen Tipp nicht senken, und das ist eine Rechnung und keine Nachsicht.*** **Drei dieser Namen — `Gnabry`, `Davies`, `Saibari` — standen gestern nicht in meiner Liste; das ist eine Korrektur meines Stands und keine neue Nachricht** (*siehe Korrektur 1*)**.** *Entscheidend ist:* ***Bayerns Quote von 4,20 Toren je Heimspiel ist empirisch und genau in dem Zeitraum entstanden, in dem diese Spieler fehlten.*** **Sie noch einmal abzuziehen hieße, denselben Ausfall zweimal zu verrechnen.** *Was tatsächlich neu ist, ist allein der Torwart —* **und ein Wechsel auf einen erfahrenen Ersatzmann müsste Paderborns 0,30 auf 0,50 heben, also um 67 Prozent, bei einer Mannschaft mit zwei Auswärtstoren in fünf Spielen.** ***Das trägt er nicht.***

***Die Paderborn-Lücke ist nach sechs Tagen geschlossen, und die gestrige Negativaussage ist widerlegt.*** **`Timur Gayret` fehlt Paderborn mit einer Kreuzbandverletzung, und Paderborns Trainer `Ralf Kettemann` ist mit Zitat belegt: er wolle den Schwung aus dem 8:1 gegen Schalke nutzen.** *Damit ist „reist ohne Ausfälle" vom Vortag als das entlarvt, was Lehrenvorschlag 4 behauptet:* ***eine Negativaussage ist kein Beleg, sondern eine Lücke*** — **heute hat eine einzige gezielte Suche sie geschlossen.** *Paderborn kommt mit 8:1 gegen Schalke und davor 0:4 in Leverkusen, also mit der größten Ergebnisspanne der Liga.*

- ***Schwelle P1n bleibt stehen, zur Hälfte belegt:*** **nennt Bayerns amtliches Kaderaufgebot für Freitag `Sven Ulreich` im Tor *und* führt `Upamecano` nicht auf → 3:0.** ***`Ulreich` ist heute durch den Trainer belegt; `Upamecano` ist offen, und nach Lehre 11 löst eine halb belegte Schwelle nicht aus.*** *Wirkung auf die Verteilungsvorgabe:* **keine — 3:0 ist keine 2:1/1:2-Form.**

---

### 2. RB Leipzig – 1. FSV Mainz 05
**Samstag, 05.12.2026, 15:30 Uhr, Red Bull Arena**

**Tipp: 4:1**
***unverändert***

**Modell: Leipzig 4,60 × (2,00 ÷ 2,1111) = 4,36; Pokalabschlag −0,50 → 3,86 → 4; Mainz 2,40 × (0,40 ÷ 1,3535) = 0,71 → 1** (*nach Lehre 9 auf 1 statt 0*)**.** *Abstand zur Rundungsgrenze nach Abschlag:* ***Leipzig 0,36.***

**Begründung.** Leipzig hat zu Hause 23 Tore in fünf Spielen erzielt und **zwei** kassiert (4,60 / 0,40) — das ist die extremste Heimbilanz der Liga; Mainz ist auswärts mit 2,40 erzielten Toren je Spiel die zweitstärkste Auswärtsoffensive, kassiert aber 2,00. **Leipzig fehlen `Assan Ouédraogo` (Schulter) und `Marc Guiu` (Oberschenkel); `Leopold Zingerle` wird als nicht spielberechtigt geführt.** *Die Vorsaison-Gegenprobe:* **ein Vorbericht nennt Leipzig „Fünfter mit 22 Punkten" — die Punktzahl stimmt, der Platz ist nach Tordifferenz der vierte, und ich übernehme die Platzangabe nicht.**

***Zwei offene Fragen des Vortagsstands sind bei Mainz heute geschlossen, und beide schließen gegen eine Änderung.*** **`Robin Zentner` steht in der aktuellsten Aufstellungsprognose im Tor** (*gestern „zuletzt fraglich", `Lasse Rieß` als Ersatz genannt*) **und `Phillipp Mwene` steht als Startelfkandidat darin** (*gestern einmal als Ausfall, einmal als angeschlagen geführt*)**.** **Mainz fehlen nach derselben Quelle `Dominik Kohr` (Syndesmose) und `Potulski` (Oberschenkel).** *Nach Lehre 10 ist eine Aufstellungsprognose kein Kaderaufgebot —* ***aber sie ist eine Aussage über die Verfügbarkeit, und zwei widersprüchliche Vortagsangaben sind damit in dieselbe Richtung aufgelöst.*** **Ein Torwartwechsel bei Mainz hätte Leipzigs 4,36 ohnehin nicht bewegt; dass er ausfällt, nimmt mir nur eine Schwelle.**

***Der Pokalabschlag ist hier gerechnet und bleibt wirkungslos — ich nenne ihn trotzdem, und das ist heute wichtiger als gestern.*** **Leipzig hat am Mittwoch in Leverkusen 120 Minuten gespielt, 5:4 gewonnen und spielt 64,5 Stunden später wieder.** *Dieselbe Belastung wie bei Leverkusen, derselbe Abschlag, anderes Ergebnis:* **4,36 − 0,50 = 3,86, und das rundet weiter auf 4.** ***Der Unterschied zu Partie 3 ist allein der Abstand zur Rundungsgrenze: 0,86 hier gegen 0,48 dort.*** **Dass meine gestrige Trennlinie an Partie 2 nichts bewirkt und an Partie 3 einen Tipp bewegt, ist genau der Nachweis, dass sie eine Linie und keine Rosinenpickerei ist** — *eine Vorschau erwartet für Leipzig nach dem Pokalspiel ausdrücklich Rotation und nennt für fast jede Position eine Alternative.*

- ***Schwelle P2 bleibt stehen:*** **nennt Leipzigs amtliches Kaderaufgebot drei oder mehr Spieler der Leverkusen-Startelf nicht → 3:1.** *Begründung:* **nach 120 Minuten und mit angekündigter Rotation trägt 3,86 nicht mehr, wenn der Block tatsächlich wechselt.** *Wirkung auf die Verteilungsvorgabe:* **keine — 3:1 ist keine 2:1/1:2-Form.**
- ***Zum H2H nach Lehre 8:*** **die Zahlen widersprechen sich** (*Vortag: Mainz führt 5:3 bei 2 Remis; heute: 20 Pflichtspiele, Leipzig 9–4–7 vorn*)**.** ***Nach Lehre 12 verwende ich keine von beiden*** — **und halte fest, dass Lehre 8 damit bei genau der Partie ausfällt, bei der sie gestern erstmals gegen einen eigenen Tipp vorgebracht wurde.**

---

### 3. Bayer 04 Leverkusen – Borussia Mönchengladbach
**Samstag, 05.12.2026, 15:30 Uhr, BayArena**

**Tipp: 3:1**
***unverändert*** — *die gestrige Änderung (4:1 → 3:1) hält*

**Modell: Leverkusen 2,80 × (3,00 ÷ 2,1111) = 3,98; Pokalabschlag −0,50 → 3,48 → 3; Gladbach 1,33 × (1,00 ÷ 1,3535) = 0,98 → 1.** *Abstand zur Rundungsgrenze nach Abschlag:* ***Leverkusen 0,02 unterhalb von 3,5*** — **der engste Wert dieses Stands, zum zweiten Tag in Folge, und der Tipp steht damit weiter auf einer dünnen Kante.**

**Begründung.** Leverkusen ist Fünfter, zu Hause 14:5 in fünf Spielen (2,80 / 1,00); Gladbach ist Tabellenletzter mit fünf Punkten und kassiert auswärts 3,00 Tore je Spiel — der schlechteste Wert der Liga. **Leverkusen hat am Mittwoch 120 Minuten gespielt (4:5 n.V. gegen Leipzig) und tritt rund 64,5 Stunden später wieder an; das ist der kürzeste Abstand des Spieltags bei der höchsten Belastung, und dafür steht der halbe Abschlag.** *Nach* **Lehre 4** *wird der Tabellenletzte nach Spielweise und Personallage getippt und nicht nach Platz:* **Gladbach bleibt bei 1 und nicht bei 0, obwohl Leverkusen zu Hause nur 1,00 Tore je Spiel kassiert.**

***Was heute für die gestrige Änderung spricht, und es ist mehr als gestern.*** **Erstens: der direkte Vergleich stützt die Tendenz deutlich — 110 Duelle, Leverkusen 45 Siege gegen 28, dazu 37 Remis, und Leverkusen ist in den letzten 13 direkten Duellen unbesiegt (neun Siege).** *Nach Lehre 8 ist das belastbarer als eine Formvermutung — und es stützt die* ***Tendenz***, *nicht die Höhe; die Höhe fällt wegen der Belastung.* **Zweitens: eine Vorschau nennt für Leverkusen zusätzlich ein Europa-League-Spiel gegen `Beşiktaş` und schreibt, der Trainer müsse die Belastung steuern** — *das Datum („Donnerstag") kann nicht der 03.12. sein und ist vermutlich der 10.12.;* ***ich verrechne es nicht, aber als Richtungsangabe verstärkt es die Rotationserwartung, auf der Schwelle P3 steht.***

***Was heute gegen eine weitere Senkung spricht.*** **Gladbach ist am Dienstag zu Hause gegen Zweitligist Darmstadt 98 mit 1:2 ausgeschieden**, und die Ausfallliste ist lang: **`Enzo Leopold` (Kreuzbandriss), `Lukas Ullrich` (Schlüsselbein), `Daiki Hashioka`, `Jan Leszczyński` (Meniskus); `Robin Hack` wird von einer Quelle als verletzt geführt, von einer anderen nicht** (*nach Lehre 11 offen, nicht verrechnet*)**.** *Nach Lehre 2 senkt das Gladbachs Tore und hebt nicht meine, und Gladbachs 0,98 liegt schon knapp unter 1.* **Bei Leverkusen fehlen `Robert Andrich` (Wade, bis Anfang Januar) und `Martin Terrier` (Muskel bzw. Oberschenkel — die Quellen beschreiben es unterschiedlich), `Lucas Vázquez` ist angeschlagen und fraglich.**

***Und die Korrektur, die diese Partie heute betrifft, geht zugunsten Gladbachs:*** **eine Vorschau führt `Philipp Sander` als gesperrt. Das ist für die Bundesliga falsch — seine Rotsperre aus der zweiten Pokalrunde gegen den KSC gilt für zwei *Pokalspiele*, nicht für die Liga, und das Urteil ist rechtskräftig.** ***`Sander` ist spielberechtigt*** (*siehe Korrektur 3*)**.** *Für die Zahl ändert das nichts — Gladbachs 0,98 rundet mit und ohne ihn auf 1 —,* **aber es ist der zweite Belegfall für Lehrenvorschlag 3 innerhalb eines Tages, und ohne die Gegenprüfung hätte ich einen Spieler zu Unrecht gestrichen.**

- ***Schwelle P3 bleibt stehen und hat heute mehr Grund als gestern:*** **nennt Leverkusens amtliches Kaderaufgebot für Samstag `Alejandro Grimaldo` *und* `Aleix García` nicht in der Startelf → 2:1.** *Heute keine Quelle zu `Grimaldo`;* **`García` wird in einer Aufstellungsprognose im Mittelfeld erwartet, also eher als Starter** (*Lehre 10: Prognose, kein Kaderaufgebot — nicht verrechnet*)**.** ***Wirkung auf die Verteilungsvorgabe: hebt die Zählung von drei auf vier.*** *Die Grenze von sechs wird dadurch nicht gerissen; es müsste kein anderer Tipp nachgeben.*

---

### 4. 1. FC Union Berlin – Hamburger SV
**Samstag, 05.12.2026, 15:30 Uhr, Stadion An der Alten Försterei**

**Tipp: 2:1**
***unverändert***

**Modell: Union 1,17 × (2,83 ÷ 2,1111) = 1,57 → 2; HSV 0,67 × (2,00 ÷ 1,3535) = 0,99 → 1.** *Abstand zur Rundungsgrenze:* ***Union 0,07 über 1,5***, *HSV 0,49 über 0,5 und 0,51 unter 1,5 — die 1 für den HSV ist die bestabgesicherte Rundung dieses Stands, Unions 2 eine der dünnsten.*

**Begründung.** Zwei Mannschaften mit 7 bzw. 13 Punkten, und die Partie wird von der schwächsten Auswärtsbilanz der Liga entschieden: **der HSV hat in sechs Auswärtsspielen vier Tore erzielt und siebzehn kassiert (0,67 / 2,83).** Union erzielt zu Hause 1,17 Tore je Spiel und kassiert 2,00 — **das ist der Grund, warum der HSV bei 0,99 und damit bei 1 landet und nicht bei 0.** Nach **Lehre 8** trägt dieser Tipp kein „zu null", nach **Lehre 5** begründet Unions Tabellenplatz 17 keinen Auswärtstipp, und nach **Lehre 1** tragen die vier HSV-Auswärtstore in sechs Spielen die 1.

***Thorups Debüt ist heute bestätigt und bleibt unverrechenbar.*** **`Jess Thorup` gibt am Samstag sein Union-Debüt; `sportschau` (rbb) nennt es das 250. Bundesligaspiel der Köpenicker, `sport1` zitiert ihn mit „Fokus nur auf uns" und „wir haben bis jetzt keine Bilder vom HSV gezeigt".** ***Zur Grundordnung hat er sich ausdrücklich nicht festgelegt: die Frage Dreier-, Vierer- oder Fünferkette sei „nur eine Zahl".*** *Nach Lehre 10 schlägt ein Kaderaufgebot jede Prognose, und nach Lehre 11 steht ein Tipp nicht auf einer offenen Frage —* **bei einem Trainer, der fünf Tage im Amt ist und seine Grundordnung offenhält, ist jede voraussichtliche Union-Aufstellung wertlos.** *Dieser Tipp steht bewusst auf den Quoten.*

***Zu `Khedira` und `Juranović`, und hier muss ich genau sein, weil es nahe an einer Schwelle liegt.*** **Der Vortagsstand hielt fest, dass beide bei Thorups erster Einheit fehlten.** **Heute nennt eine `kicker`-Aufstellungsprognose für Union: `Rönnow` – `M. Friedrich`, `Querfeld`, `van den Bosch` – `Haberer`, `Schäfer`, `Aebischer`, `Rothe` – `Jeong`, `Imeri` – `Ilic`.** ***Weder `Khedira` noch `Juranović` steht darin — und das ist trotzdem keine Ausfallmeldung.*** **Schwelle P4 verlangt eine Vereinsmeldung oder das amtliche Kaderaufgebot; eine Prognose ist nach Lehre 10 ausdrücklich das Schwächste in der Belegkette, und bei einem neuen Trainer ist sie es doppelt.** *Ich habe heute gezielt nach beiden Namen gesucht und* ***keine Quelle gefunden***. **Nach Lehre 11 bleibt es offen und wird nicht verrechnet.** *Weitere Union-Angaben aus dem Vortagsstand:* **`Nsoki` (Wade), `Markgraf` (Kreuzbandriss), `Skov` (Aufbautraining) als Ausfälle, `Burcu` fraglich.**

***Beim HSV hat sich die Lage heute leicht verbessert, und ich nenne es, obwohl es gegen meinen Tipp spricht.*** **`Mario Vuskovic` ist am Donnerstag ins volle Training zurückgekehrt** (*gestern fraglich*)**, `Fábio Vieira` ist zwei Wochen nach seinem Comeback wieder Startelfkandidat und „drängt in die erste Elf", und Trainer `Merlin Polzin` war krank, soll aber laut Co-Trainer `Loïc Favé` am Samstag verfügbar sein.** *Unverändert fehlen* **`Remberg` (Kreuzbandriss), `Nadir`, `Muheim`, `Poulsen`**; *fraglich bleiben* **`Sambi Lokonga`, `Capaldo`, `Amoako`.** ***Warum das den Tipp nicht dreht:*** **die 0,67 Auswärtstore je Spiel sind eine Quote aus sechs Spielen, und ein zurückkehrender Innenverteidiger plus ein Startelfkandidat heben sie nicht auf 1,5.** *Nach Lehre 2 — hier in der Gegenrichtung gelesen — ist eine Rückkehrmeldung ohne belegte Wirkung keine Torprognose.*

- ***Schwelle P4 bleibt stehen:*** **nennt eine Union-Vereinsmeldung oder das amtliche Kaderaufgebot `Rani Khedira` *und* `Josip Juranović` als Ausfall → 1:1.** *Begründung:* **Unions 1,57 hat nur 0,07 Luft; zwei Stammspieler unter einem neuen Trainer tragen diesen Abstand nicht.** *Wirkung auf die Verteilungsvorgabe:* ***senkt die Zählung von drei auf zwei*** — **Unterschreiten ist kein Ziel, und ich verschiebe deshalb keinen anderen Tipp.**
- ***Zum H2H nach Lehre 8:*** **die gefundene Bilanz ist in sich widersprüchlich** (*„5 Siege Union, 2 Remis, 2 HSV" neben einem Torverhältnis 8:6 „leicht für die Hamburger" — neun Spiele mit fünf Unionsiegen ergeben kein 8:6 für Hamburg*)**.** ***Die Richtung (Union leicht vorn) stützt die Tendenz, die Zahlen verwende ich nach Lehre 12 nicht.***

---

### 5. SC Freiburg – TSG Hoffenheim
**Samstag, 05.12.2026, 15:30 Uhr, Europa-Park Stadion**

**Tipp: 3:1**
***unverändert***

**Modell: Freiburg 2,67 × (2,00 ÷ 2,1111) = 2,53 → 3; Hoffenheim 1,00 × (1,17 ÷ 1,3535) = 0,86 → 1.** *Abstand zur Rundungsgrenze:* ***Freiburg 0,03 über 2,5***, *Hoffenheim 0,36 — unverändert.* ***Freiburgs 2,53 ist nach Partie 3 und Partie 7 der dritte hauchdünne Wert dieses Stands.***

**Begründung.** Freiburg ist mit 23 Punkten Dritter, zu Hause 16:7 in sechs Spielen (2,67 / 1,17); Hoffenheim ist Fünfzehnter mit 12 Punkten, auswärts 5:10 in fünf Spielen (1,00 / 2,00) und hat **vier Siege, null Remis, sieben Niederlagen** — die einzige Mannschaft der Liga ohne Punkteteilung. *Eine Vorschau bestätigt heute unabhängig „Freiburg Dritter mit 23 Punkten, Hoffenheim 15. mit 12".* **Nach Lehre 8 stützt der direkte Vergleich die Tendenz: 36 Pflichtspiele, Freiburg 15 Siege, 13 Remis, Hoffenheim 8** — *und nach derselben Lehre trägt er kein „zu null", weshalb Hoffenheims 0,86 bei 1 bleibt.*

***Hoffenheims Innenverteidigung bleibt aufgelöst, und die Sperre von `Kabak` ist heute als Rotsperre präzisiert.*** **`Ozan Kabak` fehlt gesperrt — eine Vorschau nennt heute ausdrücklich „Rotsperre".** ***Diese Sperre gilt, und zwar aus einem Grund, den ich nach Lehrenvorschlag 3 ausdrücklich prüfe:*** **Hoffenheim war nicht im Pokal-Achtelfinale, die Rote Karte kann also nur in der Bundesliga gefallen sein — eine Bundesligasperre wird in der Bundesliga abgesessen.** *Dazu fehlen* **`Albian Hajdari`, `Robin Hranáč`, `Valentin Gendrey` und `De Cat`; eine Vorschau zählt insgesamt acht Ausfälle.** **`Koki Machida` wird in beiden heutigen Aufstellungsprognosen in der Dreierkette erwartet** — *was den `kicker`-Befund des Vortags („nur ein fitter gelernter Innenverteidiger") stützt.* *Ilzers Worte vom Vortag gelten unverändert:* **„Wir müssen bis Weihnachten durchschrubben", und das werde „in Freiburg und zu Hause gegen Bayern München schwer genug".**

***Dies ist der vierte Tag in Folge, an dem diese Partie Lehre 2 ihren Preis zahlt.*** **Acht Hoffenheimer Ausfälle, darunter praktisch die gesamte gelernte Innenverteidigung, und Freiburg bleibt bei 3 statt 4 — weil Lehre 2 genau diesen Schluss verbietet.** *Eine Ersatzlösung ist auch heute nicht benannt: `Machida` in der Dreierkette ist die Beschreibung der Not, nicht ihre Behebung.* ***Hoffenheims 0,86 bleibt deshalb bei 1 und fällt nicht auf 0; Freiburgs 2,53 bleibt bei 3 und steigt nicht auf 4.***

***Zu Freiburgs eigener Lage, mit einer Korrektur am Vortagsstand.*** **`Florent Muslija` fehlt — und zwar nach der heutigen Vorschau *gesperrt*, nicht verletzt** (*gestern ohne Grund geführt; siehe Korrektur 2*)**.** **`Jordy Makengo` fehlt weiter.** *Die heutige Aufstellungsprognose nennt* **`Mio Backhaus` im Tor, `Kübler`, `Ginter`, `Lienhart`, `Treu` in der Abwehr und `Beste`, `Scherhant`, `Suzuki` hinter `Igor Matanovic`** — *eine zweite Prognose weicht im Mittelfeld ab (`Engelhardt` neben `Eggestein`).* **Freiburg hat am Mittwoch um 18:00 auswärts in Kaiserslautern gewonnen und steht im Viertelfinale; 90 Minuten, rund 69,5 Stunden Abstand, kein Europapokal und keine Verlängerung — nach meiner Trennlinie kein Abschlag.**

***Das ist weiter die Stelle, an der meine eigene Linie am meisten weh tut, und sie hat heute gehalten.*** **Freiburgs 2,53 hat 0,03 Luft; ein halber Abschlag machte daraus ein 2:1.** *Ich gebe ihn nicht, weil die 90-Minuten-Frage dem Montagslauf gehört.* ***Wer prüfen will, ob meine Trennlinie Rosinenpickerei ist, prüfe sie hier: an Partie 3 hat sie mir einen Tipp gegeben, den ich ändern wollte, an Partie 5 verweigert sie mir einen, den ich inhaltlich gern geändert hätte.***

- ***Schwelle P5 bleibt stehen:*** **nennt eine Freiburger Vereinsmeldung oder das amtliche Kaderaufgebot drei oder mehr Spieler der Kaiserslautern-Startelf nicht → 2:1.** *Heute nicht prüfbar:* **Freiburgs Startelf von Kaiserslautern ist in keiner erreichbaren Quelle genannt, und ein Kaderaufgebot für Samstag liegt nicht vor.** ***Wirkung auf die Verteilungsvorgabe: hebt die Zählung von drei auf vier*** — *die Grenze von sechs wird nicht gerissen, kein anderer Tipp müsste nachgeben.*

---

### 6. FC Augsburg – 1. FC Köln
**Samstag, 05.12.2026, 15:30 Uhr, WWK Arena**

**Tipp: 2:1**
***unverändert***

**Modell: Augsburg 2,00 × (1,83 ÷ 2,1111) = 1,74 → 2; Köln 0,83 × (1,33 ÷ 1,3535) = 0,82 → 1.** *Abstand zur Rundungsgrenze:* ***Augsburg 0,24 über 1,5***, *Köln 0,32 über 0,5 — unverändert.*

**Begründung.** Augsburg ist Achter nach einem 4:0 am 11. Spieltag, zu Hause 12:8 in sechs Spielen (2,00 / 1,33); Köln ist Zehnter, auswärts 5:11 in sechs Spielen (0,83 / 1,83). **Nach Lehre 1 wiegt Kölns Auswärtstorflaute von 0,83 je Spiel schwerer als die Tabellennähe beider Mannschaften.**

***Die offene Frage des Vortagsstands ist beantwortet, und sie beantwortet sich gegen eine Änderung.*** **Augsburg hat am Mittwoch in Bochum 1:2 gewonnen — `Miyoshi` (14.) für Bochum, `Michael Gregoritsch` (54.) per Kopf, `Fabian Rieder` (88.) per Foulelfmeter.** ***Das Spiel endete nach 90 Minuten; es gab keine Verlängerung.*** **Damit ist Schwelle P6n erledigt, ohne ausgelöst zu haben, und Augsburg bekommt keinen Abschlag** — *bei 67 Stunden Abstand, aber eben 90 Minuten.* *Ein Bericht nennt den Elfmeter umstritten (Schiedsrichter `Sven Jablonski` wertete die Szene als Foul gegen `Hennes Behrens`); das ist für den Ausgang ohne Belang und für meinen Tipp ohne jeden.*

***Zur Personallage, und sie hat sich auf beiden Seiten verändert.*** **Bei Köln ist die Liste heute länger als gestern:** `Timo Hübers` (*Knie*), `Ellyes Skhiri` (*Syndesmoseriss*), `Thijs Dallinga` (*Kreuzbandriss*), `Imad Rondić` (*Muskel*), `Rav van den Berg` (*Muskel*) **und neu `Alessio Castro-Montes`** (*Wade*)**; dazu setzt Torwart `Marvin Schwäbe` mit Rückenproblemen aus, sodass `Zieler` im Tor erwartet wird, und `Krauß` ist mit Oberschenkelproblemen angeschlagen, wird aber in der Startelf erwartet.** **Bei Augsburg nennt eine Vorschau heute `Noahkai Banks` (Knie) und `Mounie` (Aufbautraining) als Ausfälle; die erwartete Startelf lautet `Dahmen`; `Bah`, `Keitel`, `Brackelmann`; `Wolf`, `Fellhauer`, `Rieder`, `Behrens`; `Kade`, `Claude-Maurice`; `Gregoritsch` und soll „unverändert bleiben".**

***Eine Schwelle rückt damit näher, und ich löse sie bewusst nicht aus.*** **Schwelle P6 verlangt `Gouweleeuw` *und* einen zweiten Innenverteidiger als Ausfall.** *`Gouweleeuw` steht in keiner heutigen Startelf und wurde gestern als Ausfall geführt;* **`Banks` ist heute neu als Ausfall genannt.** ***Ob `Banks` Innenverteidiger ist, ist in meinen Quellen nicht belegt*** — *die erwartete Dreierkette besteht aus `Bah`, `Keitel`, `Brackelmann`, was nichts über `Banks`' Position sagt.* **Nach Lehre 11 ist eine Positionszuordnung, die ich nicht belegen kann, eine offene Frage und keine erfüllte Bedingung.** *Hinzu kommt:* **auch mit einem zweiten fehlenden Innenverteidiger steht Kölns Wert bei 0,82 und damit auf einer Mannschaft mit fünf Auswärtstoren in sechs Spielen** — **nach Lehre 2 heben Augsburger Ausfälle Kölns Tore nicht automatisch.**

***Der Abschlagsvorbehalt des Vortags gilt unverändert und kostet heute weniger.*** **Köln war am Dienstag mit unrotierter Elf in Kiel und hat 2:5 verloren, 93 Stunden vor diesem Anpfiff; Augsburg war am Mittwoch 90 Minuten in Bochum, 67 Stunden vorher.** *Mit einem Abschlag für Augsburg lautete diese Partie 1:1.* ***Ich gebe ihn zum vierten Tag in Folge nicht, weil die 90-Minuten-Frage dem Montagslauf gehört*** — **und heute ist der Verzicht billiger als gestern, weil Augsburgs 1,74 mit 0,24 den viertgrößten Abstand dieses Stands hat und ein halber Abschlag ihn auf 1,24 und damit nur knapp unter die Grenze drückte.**

- ***Schwelle P6 bleibt stehen, präzisiert:*** **nennt das amtliche Augsburger Kaderaufgebot `Gouweleeuw` *und* einen zweiten, als Innenverteidiger belegten Spieler als Ausfall → 2:2.** *Wirkung auf die Verteilungsvorgabe:* ***senkt die Zählung von drei auf zwei.***
- ***Schwelle P6n ist erledigt*** (*Bochum – Augsburg endete nach 90 Minuten; die Bedingung kann nicht mehr eintreten*)**.**
- ***H2H: Lücke.*** *Für diese Partie habe ich heute keine Bilanz gefunden.*

---

### 7. Eintracht Frankfurt – SV Werder Bremen
**Samstag, 05.12.2026, 18:30 Uhr, Deutsche Bank Park**

**Tipp: 2:1**
***unverändert***

**Modell: Frankfurt 1,60 × (2,00 ÷ 2,1111) = 1,52 → 2; Werder 1,40 × (1,40 ÷ 1,3535) = 1,45 → 1.** *Abstand zur Rundungsgrenze:* ***Frankfurt 0,02, Werder 0,05*** — **dieselbe Grenze zweimal, mit 0,07 Spielraum zwischen zwei Mannschaften. Das ist der fragilste Tipp des Spieltags, und das ist er seit fünf Tagen.**

**Begründung.** Frankfurt ist Siebter mit 18:22 Toren und zu Hause auffallend schwach in der Offensive (8:7 in fünf Spielen, 1,60 / 1,40); Werder ist Sechster und auswärts 7:10 in fünf Spielen (1,40 / 2,00).

***Die teuerste offene Frage des Vortagsstands ist beantwortet, und auch sie beantwortet sich gegen eine Änderung.*** **Frankfurt – Dortmund endete 5:2 nach 90 Minuten.** *`Burkardt` traf in der 16. per Elfmeter,* **`Younes Ebnoutalib` dreifach (67., 81., 90+4.)**, *`Chaibi` (90+2.); für Dortmund `Fábio Silva` (52.) und `Nmecha` (86.), vor 59.600 Zuschauern.* ***Keine Verlängerung, also kein Abschlag: Schwelle P10 ist erledigt, ohne ausgelöst zu haben.*** **Hätte das Spiel verlängert, stünde hier nach meiner eigenen Trennlinie ein 1:1 — der Tipp hing an diesem Abpfiff, und das war gestern ausdrücklich so notiert.**

***Die neue offene Frage ist `Ritsu Dōan`, und sie ist die wichtigste dieses Laufs.*** **Belegt ist: `Dōan` ist im Bundesligaspiel gegen Stuttgart (2:2, 11. Spieltag) umgeknickt, stand im Pokalkader nicht, `Ayoube Amaimouni` begann für ihn, und wann er wieder eingreifen kann, war „zunächst unklar"** (*`ligainsider`, `tufutbolero`, `headtopics`*)**.** **Eine `bundesliga.com`-Zusammenfassung von heute schreibt, Frankfurt „bange um `Dōan`", wodurch `Can Uzun` wieder starten könnte.** *Dagegen steht eine Aufstellungsprognose, die* **`Dōan` auf dem Flügel neben `Knauff` erwartet**, *mit `Burkardt` und `Ebnoutalib` im Sturm.* ***Nach Lehre 11 ist das eine offene Frage und wird nicht verrechnet.***

***Und hier baue ich bewusst keine Schwelle, obwohl die Zahl es nahelegt — das ist die wichtigste Einzelentscheidung dieses Laufs.*** **Eine Schwelle „fehlt `Dōan`, dann 1:1" wäre bei 0,02 Luft verlockend.** *Sie wäre aber falsch gebaut, und zwar aus einem Grund, den ich heute selbst belegen kann:* ***die einzige Beobachtung, die ich von Frankfurt ohne `Dōan` habe, ist ein 5:2 im eigenen Stadion mit drei Toren von `Ebnoutalib`.*** **Eine Schwelle, die Frankfurts Tore senkt, weil ein Spieler fehlt, dessen Fehlen zuletzt mit fünf Heimtoren zusammenfiel, widerspricht ihrem eigenen Beleg.** *Das ist genau der Fehlertyp, den der Vortagsstand bei Schwelle P8 als Verfahrensfehler benannt hat* (*„ich prüfe Schwellen offenbar erst gegen die Lehren, wenn sie auslösen, und nicht, wenn ich sie aufstelle"*) — ***heute prüfe ich sie beim Aufstellen und stelle sie deshalb nicht auf.*** **Das ist die Umsetzung von Lehrenvorschlag 2 noch vor seiner Entscheidung.**

***Was mich am Hochtippen hindert, ist dieselbe Disziplin in der anderen Richtung.*** **`Ebnoutalibs` drei Tore und Frankfurts fünf Heimtore vom Mittwoch sind Pokaltore, und Pokalergebnisse fließen nach meiner eigenen Regel nicht in das Modell ein.** *Der Weg von 1,52 auf 3 verlangte 2,5, also fast ein ganzes Tor mehr —* ***das trägt eine Pokalnacht nicht.*** **Nach Lehre 9 halte ich aber fest, dass `Ebnoutalib` ab heute auf meiner Liste steht: er ist genau der Spielertyp, den Lehre 9 beschreibt — ein Torschütze, der in den Vorberichten der letzten Tage nicht vorkam.**

**Werders Ausfallliste ist weiter die längste der Liga und heute noch länger:** `Jens Stage` (*Oberschenkel*), `Moussa N'Diaye` (*Leiste*), `Salim Musah` (*Muskel*), `Keke Topp` (*Kreuzbandriss*), `Skelly Alvero` (*Wade*), `Felix Agu` (*Trainingsrückstand*) **und neu `Justin Njinmah`, der laut Trainer `Thioune` „wohl länger" ausfällt.** **`Marco Grüll` steht nach zwei verpassten Spielen vor der Rückkehr** — *eine zweite Vorschau führt ihn dagegen noch als Ausfall;* ***der Widerspruch ist nach Lehre 11 offen und nicht verrechnet.*** *Bei Frankfurt fehlt neben `Dōan` noch* **`Jessic Ngankam`** (*Oberschenkel*)**.**

***Nach Lehre 2 heben Werders sieben Ausfälle meinen Tipp nicht, und das ist hier besonders bitter, weil Werders 1,45 ohnehin schon auf 1 rundet.*** **Der Abschlag hätte gar keinen Platz: 1,45 kann durch Ausfälle nicht unter 1 fallen, ohne auf 0 zu springen, und einen Nullwert trägt eine Mannschaft mit 1,40 Auswärtstoren je Spiel nicht.**

- ***Schwelle P7 bleibt entfallen*** (*`Uzun` ist nach datiertem Bericht fit und wird heute als möglicher Starter genannt*)**.**
- ***Schwelle P10 ist erledigt*** (*Frankfurt – Dortmund endete nach 90 Minuten*)**.**
- ***Keine neue Schwelle zu `Dōan`*** — *Begründung oben; die Entscheidung ist ausdrücklich und soll vom Montagslauf geprüft werden.*
- ***H2H: Lücke.*** *Zwei Treffer betrafen das Rückspiel in Bremen bzw. die Vorsaison und sind nach Lehre 12 verworfen.*

---

### 8. FC Schalke 04 – Borussia Dortmund
**Sonntag, 06.12.2026, 15:30 Uhr, Veltins-Arena**

**Tipp: 0:1**
***unverändert***

**Modell: Schalke 0,17 × (0,80 ÷ 2,1111) = 0,06 → 0; Dortmund 1,40 × (0,83 ÷ 1,3535) = 0,86 → 1.** *Abstand zur Rundungsgrenze:* ***Schalke 0,44 unter 0,5***, *Dortmund 0,64 unter 1,5 — unverändert.*

**Begründung.** **Schalke hat in sechs Heimspielen *ein* Tor erzielt (0,17 je Spiel)** — der extremste Einzelwert dieses Stands; Dortmund ist Tabellenführer und auswärts 7:4 in fünf Spielen (1,40 / 0,80). Nach **Lehre 1** wiegt eine Torflaute schwerer als ein Tabellenplatz, und hier wiegt sie gegen den Gastgeber. Nach **Lehre 8** trägt der Tipp kein höheres „zu null" als die Zahl hergibt: **Dortmund landet bei 0,86 und damit bei 1, nicht bei 2.**

***Die wichtigste Nachricht zu dieser Partie ist Dortmunds Formlage, und sie bewegt den Tipp nicht.*** **Dortmund ist am Mittwoch mit 2:5 in Frankfurt aus dem Pokal geflogen und ist nach mehreren Berichten „drei Spiele ohne Sieg"; eine Schalker Seite titelt über „die Minikrise des BVB".** *Das ist eine Formangabe, und mein Modell rechnet mit Quoten aus elf Spieltagen, nicht mit Form.* ***Nach Lehre 1 müsste ich eine Torflaute höher gewichten als einen Tabellenplatz — aber Dortmund hat keine Torflaute:*** **1,40 Auswärtstore je Spiel und zwei Tore am Mittwoch in Frankfurt.** *Was Dortmund hat, ist eine Ergebniskrise, und die ist nach meinen eigenen Regeln keine verrechenbare Größe.* **Dortmund spielte am Mittwoch 20:45 und tritt Sonntag 15:30 an — 4,8 Tage, der zweitgrößte Abstand des Spieltags; selbst eine Verlängerung hätte hier keinen Abschlag getragen.**

***Die offene Frage zu `Guirassy` hat sich heute in meine Richtung bewegt, ist aber nicht geschlossen.*** **Der Vortagsstand hielt fest, dass `fotmob` ihn als verletzt oder fraglich führte.** **Heute stellt die `kicker`-Aufstellungsprognose `Serhou Guirassy` als einzige Spitze auf.** *Nach Lehre 10 ist eine Prognose kein Kaderaufgebot —* ***die Schwelle bleibt deshalb stehen, auch wenn die Richtung heute klar ist.*** **Unstreitig aus sind `Emre Can`, `Giannis Konstantelias`, `Justin Lerma`, `Mussa Kaba` und `Samuele Inácio`; neu fraglich sind `Sabitzer` und `Karetsas`.** *Die erwartete Elf nennt `Kobel` im Tor, dazu `Ryerson`, `Bellingham`, `Veerman`, `Beier` und `Fábio Silva` als mögliche zweite Spitze.*

***Bei Schalke ist die Lage heute klarer als gestern, und sie bestätigt die 0.*** **Schalke hat erst einen Saisonsieg, ist seit acht Partien sieglos und hat am 11. Spieltag 1:8 in Paderborn verloren** — *letzteres heute unabhängig durch eine Paderborn-Vorschau bestätigt.* **Nach dem `kicker` muss Trainer `Miron Muslic` „fast zwangsläufig" Veränderungen vornehmen: `Sylla`, `Gantenbein`, `Gosens` und `Tanaka` könnten in die Startelf kommen, `Karius` steht im Tor.** *`Gosens` war gestern noch als fraglich geführt —* **nach Lehre 10 ist eine Startelfprognose kein Beleg, aber sie löst den gestrigen Zweifel in die wahrscheinlichere Richtung auf.** **Ausfälle nach `kicker`: `Bryan Lasme`, `Maximilian Wöber` (Oberschenkel), `E. Højlund` (Fersen-OP) und `Dina Ebimbe`.**

***Der Rückzug von Schwelle P8 vom Vortag bleibt gültig, und ich wiederhole die Begründung, weil sie der Grund für meine heutige Entscheidung bei Partie 7 ist.*** **P8 hätte Dortmunds Tore aus Schalker *Offensiv*ausfällen gehoben.** *Dortmunds 0,86 hängt an Schalkes* ***Gegentor***quote *(0,83 je Heimspiel), nicht an Schalkes Angriff.* **Die Schwelle war von Anfang an unvereinbar mit Lehre 2 und ist zurückgezogen.**

- ***Schwelle P8 bleibt zurückgezogen*** (*Widerspruch zu Lehre 2*)**.**
- ***Schwelle P8n bleibt stehen:*** **nennt das amtliche Dortmunder Kaderaufgebot `Serhou Guirassy` als Ausfall → 0:0.** *Heutiger Stand:* **eine Aufstellungsprognose führt ihn als Starter, die Schwelle ist damit unwahrscheinlicher geworden, aber nach Lehre 10 nicht entschieden.** *Wirkung auf die Verteilungsvorgabe:* **keine.**
- ***H2H: nach Lehre 12 nicht verwendet.*** **Zwei Gesamtbilanzen (140 bzw. 160 Spiele) sehen Dortmund vorn, zählen aber unterschiedlich, und das jüngste genannte Duell ist ein 2:2 vom 11.03.2023.** ***Eine Bilanz, deren jüngster Eintrag dreieinhalb Jahre alt ist, ist keine Serie im Sinne von Lehre 8.***

---

### 9. SV 07 Elversberg – VfB Stuttgart
**Sonntag, 06.12.2026, 17:30 Uhr, Ursapharm-Arena an der Kaiserlinde**

**Tipp: 2:2**
***unverändert***

**Modell: Elversberg 2,40 × (1,67 ÷ 2,1111) = 1,89 → 2; Stuttgart 1,33 × (1,80 ÷ 1,3535) = 1,77 → 2.** *Abstand zur Rundungsgrenze:* ***Elversberg 0,39, Stuttgart 0,27*** — *unverändert, und mit 0,12 Abstand zwischen beiden Werten der engste Vergleich dieses Stands.*

**Begründung.** Elversberg ist als Aufsteiger Dreizehnter und zu Hause deutlich besser als auswärts (12:9 in fünf Heimspielen, 2,40 / 1,80, gegen 0,83 auswärts); Stuttgart ist Neunter mit ausgeglichener Tordifferenz und auswärts 8:10 in sechs Spielen (1,33 / 1,67). Nach **Lehre 4** wird der Aufsteiger nach Spielweise und Personallage getippt, nicht nach Tabellenplatz — **und die Personallage ist auf beiden Seiten belastet.**

***`Darvichs` Status hat sich heute verfestigt, und die Schwelle löst trotzdem nicht aus.*** **Der `kicker` führt `Noah Darvich` heute als fehlend mit muskulären Problemen; zwei weitere Quellen nennen ihn verletzt bzw. angeschlagen und fraglich** (*gestern: fraglich*)**.** **Schwelle P9 verlangt `Darvich` *und* `Leo Sauer` als Ausfall.** ***`Leo Sauer` wird heute zum zweiten Tag in Folge von keiner Quelle genannt*** — *er steht auch in keiner der beiden Aufstellungsprognosen,* **aber das Fehlen in einer Prognose ist nach Lehre 10 keine Ausfallmeldung.** *Die Bedingung verlangt beide; sie ist nicht erfüllt und bleibt stehen.* **Elversberg fehlen weiter `Nicholas Mickelson` (Innenband, bis Ende Dezember) und `Luis Seifert` (Syndesmose).** *Die erwartete Elf nennt* **`Kristof` im Tor, `Gyamerah`, `Pinckert`, `Rohr`, `Günther`, dazu `Keidel`, `Poręba`, `Petkov`, `Onyeka`, `Krattenmacher`, `Mokwa`**; *eine zweite Prognose weicht ab (`Sirch` statt `Gyamerah`).*

***Bei Stuttgart ist `Chabot` bestätigt und `Stiller` nach Lehre 10 aufgelöst.*** **`Jeff Chabot` fehlt — der `kicker` nennt eine Oberschenkelverletzung, eine zweite Quelle eine Muskelverletzung; der Kern stimmt überein, und es ist der Abwehrchef.** ***Neu und heute aufgelöst:*** **eine Vorschau führt `Angelo Stiller` als fraglich „nach einem schweren Sturz im Spiel gegen Frankfurt".** *Nach Lehre 10 schlägt eine Startelf jede Prognose:* ***`Stiller` hat am Dienstag im Pokal gegen Dresden in der Startelf gestanden, also nach jenem Spiel*** — **die Fraglich-Meldung ist damit überholt, und beide heutigen Prognosen stellen ihn ins Mittelfeld.** *Die erwartete VfB-Elf nennt* **`Seimen`, `Assignon`, `Jaquez`, `Hendriks`, `Mittelstädt`, `Prömel`, `Stiller`, `Tiago Tomás`, `El Khannouss`, `Leweling`, `Undav`** (*zweite Prognose: `Vagnoman` statt `Assignon`, `Führich` statt `Tiago Tomás`*)**.** **`Finn Jeltsch` bleibt angeschlagen.**

***Nach Lehre 2 hebt `Chabots` Ausfall Elversbergs Tipp nicht, und das gilt heute wie gestern.*** **Elversbergs 1,89 rundet bereits auf 2, und der Weg auf 3 verlangte 1,11 zusätzlich.** *Eine Ersatzlösung ist weiterhin nicht benannt —* **`Jeltsch` als denkbarer Ersatz ist selbst angeschlagen.** ***Belegt, benannt, nicht verrechnet.***

**Stuttgart hat am Dienstag um 18:00 zu Hause 2:1 gegen Dynamo Dresden gewonnen und steht im Viertelfinale.** *90 Minuten, Heimspiel, 5,5 Tage Abstand — der größte des Spieltags, kein Abschlag unter keiner Lesart.* **Eine Vorschau hält Rotation nach dem Pokalspiel für offen; nach Lehre 11 nicht verrechnet.**

> ***Zum Remis-Tipp, weil er eine eigene Begründung braucht und sie unverändert gilt.*** **Elversberg 1,89 und Stuttgart 1,77 liegen 0,12 auseinander — der geringste Abstand zweier Modellwerte in diesem Stand.** *Beide runden auf 2, und das ergibt 2:2 nicht als Kompromiss, sondern als Ergebnis zweier unabhängiger Rechnungen.* **Zwei Remis-Tipps in 36 Versuchen haben die Tendenz nie getroffen; dieser steht auf den Zahlen und nicht auf einem Muster.** *Der stärkste Einwand bleibt der des Vortags —* **Stuttgart sei auswärts zuletzt ohne Tor geblieben** — ***und ich nenne ihn weiter, ohne ihn zu verrechnen, weil „zuletzt ohne Tor" keine Quote ist.***

- ***Schwelle P9 bleibt stehen:*** **nennt Elversbergs amtliches Kaderaufgebot bzw. die Startelf sowohl `Noah Darvich` als auch `Leo Sauer` als Ausfall → 1:2.** ***Wirkung auf die Verteilungsvorgabe: hebt die Zählung von drei auf vier.***
- ***H2H: strukturelle Lücke.*** *Elversberg ist Aufsteiger; ein belastbarer Bundesliga-Direktvergleich existiert nicht.*

---

## Verteilung und Selbstkontrolle

### Übersicht der neun Tipps

| # | Partie | Anstoß | Tipp | Vortag | Status |
|---|---|---|---|---|---|
| 1 | Bayern – Paderborn | Fr 20:30 | **4:0** | 4:0 | ***unverändert*** |
| 2 | Leipzig – Mainz | Sa 15:30 | **4:1** | 4:1 | ***unverändert*** |
| 3 | Leverkusen – Gladbach | Sa 15:30 | **3:1** | 3:1 | ***unverändert*** |
| 4 | Union – HSV | Sa 15:30 | **2:1** | 2:1 | ***unverändert*** |
| 5 | Freiburg – Hoffenheim | Sa 15:30 | **3:1** | 3:1 | ***unverändert*** |
| 6 | Augsburg – Köln | Sa 15:30 | **2:1** | 2:1 | ***unverändert*** |
| 7 | Frankfurt – Werder | Sa 18:30 | **2:1** | 2:1 | ***unverändert*** |
| 8 | Schalke – Dortmund | So 15:30 | **0:1** | 0:1 | ***unverändert*** |
| 9 | Elversberg – Stuttgart | So 17:30 | **2:2** | 2:2 | ***unverändert*** |

**Tendenzen: sieben Heimsiege, ein Auswärtssieg, ein Remis.** *Unverändert gegenüber dem Vortagsstand.*

### Vom Modell zum Tipp — jede Abweichung benannt

| # | Modell | Abschlag | Tipp | Abweichung? |
|---|---|---|---|---|
| 1 | 3,58 / 0,30 | — | 4:0 | **nein** — *reine Rundung* |
| 2 | 4,36 / 0,71 | ***−0,50 → 3,86*** | 4:1 | ***ja, Abschlag gerechnet — ohne Wirkung auf die Rundung*** |
| 3 | 3,98 / 0,98 | ***−0,50 → 3,48*** | 3:1 | ***ja — der Abschlag trägt die gestrige Änderung*** |
| 4 | 1,57 / 0,99 | — | 2:1 | **nein** — *reine Rundung* |
| 5 | 2,53 / 0,86 | — | 3:1 | **nein** — *reine Rundung; Abschlag erwogen und nicht gegeben* |
| 6 | 1,74 / 0,82 | — | 2:1 | **nein** — *reine Rundung; Abschlag erwogen und nicht gegeben; P6n erledigt* |
| 7 | 1,52 / 1,45 | — | 2:1 | **nein** — *reine Rundung, dieselbe Grenze zweimal; P10 erledigt* |
| 8 | 0,06 / 0,86 | — | 0:1 | **nein** — *reine Rundung* |
| 9 | 1,89 / 1,77 | — | 2:2 | **nein** — *reine Rundung* |

***Zwei von neun Tipps tragen eine Abweichung vom Modell, beide dieselbe, und beide stammen aus dem Vortagsstand.*** **Dieser Lauf hat keine neue Abweichung erzeugt** — *er hat zwei mögliche (P6n, P10) geprüft und beide verworfen, weil ihre Bedingung nicht eingetreten ist.*

### Prüfung der Nutzervorgabe zur Ergebnisverteilung

**Geprüft, nachdem alle neun Tipps standen, und vor dem Speichern.** *Die Vorgabe ist keine Lehre und steht deshalb nicht in der nummerierten Regelliste.*

| # | Tipp | 2:1/1:2? |
|---|---|---|
| 1 | 4:0 | nein |
| 2 | 4:1 | nein |
| 3 | 3:1 | nein |
| 4 | **2:1** | ***ja*** |
| 5 | 3:1 | nein |
| 6 | **2:1** | ***ja*** |
| 7 | **2:1** | ***ja*** |
| 8 | 0:1 | nein |
| 9 | 2:2 | nein |

***Zählung: drei von neun. Die Grenze von sechs ist nicht gerissen, und es musste kein Tipp umgeschrieben werden.*** **Kein Tipp dieses Stands ist durch die Vorgabe erzwungen.** *Unterschreiten ist kein Ziel —* **drei ist weit unter sechs, und ich verschiebe deshalb keinen Tipp in die Gegenrichtung.**

***Wie von der Vorgabe ausdrücklich verlangt, hier für jede Schwelle, die einen Tipp auf eine 2:1/1:2-Form heben könnte, die Nennung des nachgebenden Tipps.***

- ***Schwelle P3*** (*Leverkusen auf 2 → 2:1*): ***hebt*** *die Zählung von drei auf* ***vier***. **Grenze nicht gerissen, kein anderer Tipp gibt nach.**
- ***Schwelle P5*** (*Freiburg auf 2 → 2:1*): ***hebt*** *die Zählung von drei auf* ***vier***. **Grenze nicht gerissen, kein anderer Tipp gibt nach.**
- ***Schwelle P9*** (*Elversberg → 1:2*): ***hebt*** *die Zählung von drei auf* ***vier***. **Grenze nicht gerissen, kein anderer Tipp gibt nach.**
- ***Alle drei zusammen:*** *Zählung* ***sechs***. **Das ist genau die erlaubte Höchstzahl — die Grenze ist erreicht, aber nicht gerissen, und auch dann müsste kein Tipp nachgeben.**
- ***Senkend und damit unkritisch:*** **P4** (*Union → 1:1*), **P6** (*Augsburg → 2:2*) — *jede senkt die Zählung auf zwei.*
- ***Ohne Wirkung:*** **P1n** (*→ 3:0*), **P2** (*→ 3:1*), **P8n** (*→ 0:0*).
- ***Erledigt und ohne weitere Wirkung:*** **P6n** und **P10** — *beide hätten auf 1:1 gelautet und die Zählung gesenkt; ihre Bedingung ist nicht eingetreten.*

> ***Der Fall, der die Vorgabe am stärksten bewegen würde, bleibt gerechnet:*** **würde Lehre 3 auf alle Pokalspiele ausgedehnt** (*Lehrenvorschlag 1*)**, bekämen Freiburg, Augsburg, Köln, Frankfurt und Dortmund Abschläge.** *Nachgerechnet:* **Partie 5 würde 2:1** (*2,53 − 0,50 = 2,03*)**, Partie 6 würde 1:1** (*1,74 − 0,50 = 1,24*)**, Partie 7 würde 1:1** (*1,52 − 0,50 = 1,02*)**, Partie 3 bliebe 3:1, Partie 8 bliebe 0:1** (*Dortmunds Abstand trägt*) → ***Zählung zwei statt drei.*** **Die Vorgabe wäre also auch bei voller Ausweitung nicht in Gefahr** — *ich führe das an, weil die Vorgabe diese Gegenrichtung ausdrücklich verlangt, und nicht, weil sie mich von der Ausweitung abhielte.*

### Belegstand der achtzehn Vereine — die Paderborn-Lücke ist geschlossen

| Verein | Stand 02.12. | Stand 03.12. |
|---|---|---|
| **Paderborn** | *„reist ohne Ausfälle" — Negativaussage, Lücke blieb* | ***geschlossen***: **`Timur Gayret` (Kreuzband) als Ausfall, Trainer `Ralf Kettemann` mit Zitat, Tabellenplatz und beide letzten Ergebnisse bestätigt** |
| **Frankfurt / Dortmund** | *1:1 in der 64., offen* | ***aufgelöst***: **5:2 nach 90 Minuten, Torschützen und Minuten belegt, P10 erledigt** |
| **Augsburg / Bochum** | *0:1 zur Pause, offen* | ***aufgelöst***: **1:2 nach 90 Minuten, Torschützen und Minuten belegt, P6n erledigt** |
| **Bayern** | *`Urbig` fraglich, `Ulreich` als Option* | ***aufgelöst und erweitert***: **`Urbig` raus (Trainerzitat), `Ulreich` im Tor; Liste um `Gnabry`, `Davies`, `Saibari` ergänzt — Korrektur am eigenen Stand** |
| **Mainz** | *`Zentner` fraglich, `Mwene` widersprüchlich* | ***aufgelöst***: **beide werden als Starter erwartet** |
| **Gladbach** | *fünf Ausfälle* | ***korrigiert***: **`Sander` ist entgegen einer Vorschau in der Liga spielberechtigt** |
| **Freiburg** | *`Muslija` ohne Grund als Ausfall* | ***präzisiert***: **`Muslija` fehlt gesperrt** |
| **Dortmund** | *`Guirassy` verletzt oder fraglich* | **verbessert, nicht geschlossen**: *wird als Starter erwartet; Kaderaufgebot steht aus* |
| **Stuttgart** | *`Chabot` bis Jahresende* | **bestätigt**; ***`Stiller`-Fraglichmeldung nach Lehre 10 als überholt erkannt*** |
| **Elversberg** | *`Darvich` fraglich* | ***verfestigt***: **`kicker` führt ihn als fehlend** |
| **Köln** | *fünf Ausfälle* | ***erweitert***: **`Castro-Montes` (Wade) neu, Torwart `Schwäbe` mit Rückenproblemen, `Zieler` erwartet** |
| **Werder** | *neun Ausfälle/angeschlagen* | ***präzisiert***: **`Njinmah` „wohl länger" neu, `Grüll` vor Rückkehr (eine Quelle dagegen)** |
| **HSV** | *vier Ausfälle, vier fraglich* | ***verbessert***: **`Vuskovic` im Volltraining, `Vieira` Startelfkandidat, Trainer `Polzin` nach Krankheit verfügbar** |
| **Union** | *drei Ausfälle, drei fraglich* | **unverändert**: *zu `Khedira` und `Juranović` heute gezielt gesucht,* ***keine Quelle gefunden*** |
| **Augsburg** | *`Gouweleeuw` fehlt* | ***erweitert, aber offen***: **`Banks` (Knie) und `Mounie` neu — `Banks`' Position unbelegt** |
| **Schalke** | *acht Namen mit Diagnosen* | **bestätigt und ergänzt**: *`Muslic` als Trainer, erwartete Umstellungen* |
| **Hoffenheim** | *sieben Ausfälle* | ***präzisiert***: **acht Ausfälle; `Kabak` als Rotsperre benannt und als Ligasperre bestätigt** |
| **Leipzig / Leverkusen** | *120 Minuten* | **unverändert**; *Leverkusen zusätzlich mit Europapokaltermin genannt, Datum unaufgelöst* |

***Erstmals seit Beginn dieser Reihe steht in dieser Tabelle keine ungeschlossene Lücke, die einen Tipp berührt.*** **Was offen bleibt, ist offen *belegt*: `Upamecano`, `Guirassy`, `Dōan`, `Grüll`, `Hack`, `Banks`' Position, `Khedira`/`Juranović` — sieben benannte offene Fragen, alle nach Lehre 11 als Schwelle oder als Nichtverrechnung geführt.**

### Welche Lehre wo gewirkt hat

**Die Projektanweisungen verlangen diese Aufstellung ausdrücklich, und zwar auch dort, wo ich bewusst gegen eine Lehre entschieden habe.**

| Lehre | Wirkung heute |
|---|---|
| **1** *(Torflaute > Tabellenplatz)* | **Partie 8**: *Schalkes 1 Heimtor in 6 Spielen trägt die 0 — und in der Gegenrichtung: Dortmunds Ergebniskrise ist keine Torflaute (1,40 auswärts), also kein Grund, die 1 zu senken.* **Partie 4**: *HSVs 4 Auswärtstore in 6 Spielen tragen die 1.* **Partie 6**: *Kölns 0,83 auswärts wiegt schwerer als die Tabellennähe.* |
| **2** *(Gegnerausfälle senken dessen Tore)* | ***heute fünffach bremsend***: **Partie 5** (*acht Hoffenheimer Ausfälle, Freiburg bleibt bei 3 — vierter Tag*), **Partie 7** (*sieben Werder-Ausfälle, Frankfurt bleibt bei 2*), **Partie 3** (*Gladbachs Ausfälle*), **Partie 9** (*`Chabot` hebt Elversberg nicht*), **Partie 6** (*Augsburger Ausfälle heben Kölns Wert nicht*)**.** ***Gegenrichtung***: **Partie 4** (*HSVs Rückkehrer senken Unions Wert nicht*)**.** |
| **3** *(Abschlag nach Europa-Auswärtsspiel)* | ***heute erstmals auf die Probe gestellt und gehalten***: **Partie 3 und 2** (*120 Minuten, Abschlag gegeben*)**;** ***bewusst nicht gegeben*** *bei* **Partie 5, 6, 7, 8** (*90-Minuten-Pokalspiele*)**.** ***Die beiden Schwellen, die eine Verlängerung verlangten (P6n, P10), sind durch den tatsächlichen Spielverlauf erledigt — die Linie hat heute zwei Tipps vor einer Änderung bewahrt, die sie nicht verdient hätten.*** |
| **4** *(Aufsteiger und Letzter nach Spielweise)* | **Partie 9** (*Elversberg nach Heimquote und Personallage, nicht nach Rang 13*), **Partie 3** (*Gladbach bleibt bei 1, obwohl Leverkusen zu Hause nur 1,00 kassiert*)**.** |
| **5** *(Heimtabellenplatz begründet keinen Auswärtstipp)* | **Partie 4** (*Unions Rang 17 trägt keinen HSV-Sieg*), **Partie 8** (*Schalkes Rang 16 ist nicht der Grund für 0:1 — die Heimtorquote ist es*)**.** |
| **6** *(wenige, grobe Schwellen)* | ***acht Schwellen, davon zwei heute erledigt*** (*P6n, P10*)**,** ***keine neue aufgestellt***. **Bestand: P1n, P2, P3, P4, P5, P6, P8n, P9.** *Alle Zweige schließen einander aus.* ***Zum ersten Mal seit Einführung der Schwellen sinkt ihre Zahl.*** |
| **7** *(Sturmnot verhindert keinen Heimsieg)* | **Partie 8**: *Grund, warum Schwelle P8n auf 0:0 lautet und nicht auf einen Schalker Treffer.* |
| **8** *(H2H belastbarer als Formvermutung, kein Schutz)* | ***heute erstmals systematisch angewandt — fünf von neun Partien statt einer***: **Partie 1** (*Bayern 6:6 Siege — stützt die Tendenz, trägt die 0 nicht*), **Partie 3** (*13 Duelle unbesiegt — stützt die Tendenz*), **Partie 5** (*15–13–8 — stützt die Tendenz*)**.** ***Nicht verwendet***: **Partie 2 und 4** (*Zahlen in sich widersprüchlich*), **Partie 8** (*jüngster Eintrag von 2023*)**.** ***Lücken***: **Partien 6, 7, 9.** |
| **9** *(Torschützen stehen nicht auf meinen Listen)* | **Partie 2** (*Mainz auf 1 statt 0*), **Partie 4** (*HSV auf 1*), **Partie 3** (*Gladbach auf 1*)**.** ***Belegfall des Tages***: **`Younes Ebnoutalib`, drei Tore gegen Dortmund, stand in keinem meiner Vorberichte** — *Partie 7.* |
| **10** *(Kaderaufgebot/Startelf schlägt alles)* | ***heute fünffach entscheidend***: **Partie 9** (*`Stillers` Fraglichmeldung durch seine Dienstags-Startelf widerlegt*), **Partie 4** (*`kicker`-Prognose ohne `Khedira`/`Juranović` ist* ***keine*** *Ausfallmeldung — P4 löst nicht aus*), **Partie 8** (*`Guirassy` als Starter erwartet, aber kein Kaderaufgebot — P8n bleibt*), **Partie 2** (*`Zentner`/`Mwene` als Starter erwartet*), **Partie 1** (*Kompanys Aussage zu `Ulreich` ist das Stärkste, was es einen Tag vor dem Spiel gibt*)**.** |
| **11** *(kein Tipp auf einer offenen Frage)* | ***heute siebenfach bremsend***: **`Upamecano`** (*P1n löst nicht aus*), **`Guirassy`** (*P8n*), **`Dōan`** (*Partie 7*), **`Grüll`** (*Partie 7*), **`Hack`** (*Partie 3*), **`Banks`' Position** (*P6 löst nicht aus*), **`Khedira`/`Juranović`** (*P4*)**.** |
| **12** *(jede Angabe gegen den Spielplan prüfen)* | ***heute sechsfach***: **„17:30" für Partie 7 verworfen; „14:30" und „16:30" aus `bundesliga.com`-URLs verworfen; `Kwasniok` als Paderborner Trainer verworfen; `Hütter` als Frankfurter Trainer verworfen; `Hjulmand` als Leverkusener Trainer verworfen; ein `headtopics`-Bericht zum 2:5 mit „Commerzbank-Arena", `Kovac` und `Klopp` sowie eine `fotmob`-Meldung „1:1 n.V., 4:2 i.E. für Dortmund" als Spiele anderer Jahre verworfen.** ***Und der teuerste Fund: die Sander-Sperre.*** |
| **13** *(undatiert = nachprüfen, nicht verwerfen)* | **Partie 8**: *die Schalker Ausfallliste ist weiter nirgends datiert, wird aber vom `kicker` und einer zweiten Quelle übereinstimmend getragen —* ***verwendet und als gegenbestätigt gekennzeichnet.*** **Partie 3**: *Gladbachs Ausfallliste ebenso.* ***Gegenprobe***: *eine `ligainsider`-Schalkeseite ist mit „95 Tage alt" ausgewiesen und deshalb* ***nicht*** *verwendet — undatiert ist etwas anderes als veraltet.* |

### Selbstkontrolle — Befunde über meine eigene Arbeit

1. ***Der wichtigste Befund ist diesmal ein guter, und ich schreibe ihn trotzdem nüchtern hin:*** **die gestrige Trennlinie „120 Minuten ja, 90 Minuten nein" ist heute zum ersten Mal auf die Probe gestellt worden, und sie hat zwei Tipps vor einer Änderung bewahrt.** *Hätte ich gestern „Pokal ja/nein" gewählt, stünden heute Partie 6 und Partie 7 auf 1:1 — und die beiden Spiele, die diese Änderung begründet hätten, endeten beide regulär.* ***Das ist kein Beweis, dass die Linie richtig ist; es ist ein Beleg, dass sie unterscheidet.*** **Der Montagslauf entscheidet sie, nicht ich.**
2. ***Der schwerste Befund gegen mich: meine Bayern-Ausfallliste war gestern unvollständig, und ich habe es nur bemerkt, weil heute eine Pressekonferenz stattfand.*** **Drei Namen — `Gnabry`, `Davies`, `Saibari` — fehlten, und zwar nicht, weil sie neu sind, sondern weil ich gestern nach Pokalausgängen und nicht nach Kadern gesucht habe.** *Bei einer Mannschaft, deren Modellwert 0,08 Luft hat, ist eine unvollständige Ausfallliste ein ernster Mangel —* ***dass der Tipp am Ende trotzdem hält, ist das Ergebnis einer Rechnung und nicht meiner Sorgfalt.***
3. ***Drittens, und das ist der Befund, auf den ich am meisten achte:*** **ich habe heute bei Partie 7 eine Schwelle *nicht* gebaut, die ich bei 0,02 Luft gern gebaut hätte.** *Der Grund ist, dass ihre eigene Beleglage gegen sie spricht: Frankfurt hat ohne `Dōan` fünf Heimtore erzielt.* ***Gestern lautete der schwerste Selbstbefund, ich prüfe Schwellen erst beim Auslösen gegen die Lehren und nicht beim Aufstellen. Heute habe ich beim Aufstellen geprüft und deshalb nicht aufgestellt.*** **Das ist die Umsetzung von Lehrenvorschlag 2, bevor er entschieden ist.**
4. **Viertens, zur Lehre 8, die ich gestern als Lücke in meiner eigenen Anwendung benannt habe:** *H2H liegt heute für fünf von neun Partien vor statt für eine.* ***Der Ertrag ist allerdings mager und ich beschönige ihn nicht:*** **drei brauchbare Befunde, alle in Richtung des Modells, keiner bewegt einen Tipp; zwei Befunde sind in sich widersprüchlich, einer ist dreieinhalb Jahre alt, drei Partien bleiben Lücken.** *Lehre 8 hat heute nichts entschieden — sie hat nur nichts widerlegt.* **Ob der Aufwand sich lohnt, soll der Montagslauf an den Ergebnissen beurteilen.**
5. **Fünftens, zur Quellenlage, und diesmal mit einer benennbaren Ursache statt eines Achselzuckens:** ***`WebFetch` scheitert an `www.bundesliga.com` und `profis.eintracht.de` mit `getaddrinfo ENOTFOUND`.*** **Das ist eine Netzwerkeinstellung dieser Sitzung und vom Nutzer behebbar.** *Genau diese beiden Seiten hätten die zwei teuersten offenen Fragen dieses Laufs beantwortet:* **die amtliche Ausfallübersicht aller achtzehn Vereine und Eintrachts eigene Vorschau zu `Dōan`.** ***Ich habe fünfundfünfzig Tage lang „WebFetch nicht verfügbar" geschrieben; heute kann ich zum ersten Mal sagen, woran es liegt und was dagegen hilft.***
6. **Sechstens, zum Laufzeitpunkt:** *der Hinweis des Vortags hat sich heute von selbst erledigt —* **an einem Donnerstag ohne Abendspiele kostet 22:05 MEZ nichts.** ***Er kostet an Pokalabenden, und der nächste ist nicht vor der Auslosung am 13.12. terminiert.*** *Der Vorschlag an den Nutzer bleibt dennoch stehen, weil er für die nächste Pokalwoche wieder gilt.*
7. **Siebtens, was ich heute nicht geprüft habe:** *Pressekonferenzen habe ich nur für Bayern, Union und Frankfurt gefunden; für die übrigen zwölf Vereine habe ich keine Zitate.* **Für Augsburg konnte ich nicht einmal den Trainer gegenbestätigen** — *drei Quellen nennen drei verschiedene Namen, und ich habe den Vortagsstand stehen lassen, statt die Frage zu entscheiden.* ***Das ist eine Lücke, die ich benenne und heute nicht schließen konnte.***

### Lehrenvorschläge für den Montagslauf

***Der Abendlauf ändert `lernen.md` nicht. Diese Vorschläge stehen hier, damit der Montagslauf sie übernehmen oder verwerfen kann. Sie stauen sich inzwischen über sieben ausgefallene Montage.***

1. ***Lehre 3 braucht eine Regel für Pflichtspiele außerhalb Europas, und die Messgröße ist nicht der Wettbewerb, sondern Minuten und Stunden.*** **Vorschlag unverändert: halber Tor-Abschlag, wenn zwischen Abpfiff und Anpfiff weniger als 72 Stunden liegen *und* das vorige Spiel über 90 Minuten hinausging; zusätzlicher halber Abschlag bei weiter Auswärtsreise.** ***Neuer Belegstand von heute:*** **die beiden Spiele, die gestern offen waren, endeten beide nach 90 Minuten — die Linie hat also zwei Fälle korrekt *nicht* erfasst.** *Belegfälle insgesamt: Leverkusen und Leipzig (120 min, 64,5 h), Augsburg (90 min, 67 h), Freiburg (90 min, 69,5 h), Frankfurt (90 min, 70 h), Köln (90 min, 93 h, unrotiert).* ***Vorrangig zu entscheiden, weil ein Tipp dieses Stands darauf steht.***
2. ***Jede Schwelle ist beim Aufstellen gegen alle aktiven Lehren zu prüfen, nicht erst beim Auslösen.*** *Belegfall vom Vortag: Schwelle P8 stand vier Tage und widersprach Lehre 2 von Anfang an.* ***Belegfall von heute, in die andere Richtung: bei Partie 7 wurde eine naheliegende Schwelle beim Aufstellen geprüft und deshalb nicht aufgestellt.*** **Vorschlag für die Form: eine Schwelle, die eigene Tore aus Ausfällen des Gegners hebt, ist unzulässig; und eine Schwelle, deren eigener Beleg gegen sie spricht, wird nicht aufgestellt.**
3. ***Eine Sperre des DFB-Sportgerichts gilt nicht wettbewerbsübergreifend.*** ***Dieser Vorschlag hat heute seinen zweiten unabhängigen Belegfall bekommen und ist damit nach der Methodik von `lernen.md` („zwei Belege oder ein eindeutiger Einzelfall") reif:*** *gestern* **`Medina`/`Gruda`** *(Rot im Pokal, in der Liga spielberechtigt) und* **`Kimmich`** *(Pokaleinsatz, in der Liga gesperrt);* **heute `Philipp Sander` — zwei Pokalspiele gesperrt, in der Bundesliga spielberechtigt, Urteil rechtskräftig.** ***Ohne die Gegenprüfung hätte ich heute einen spielberechtigten Spieler gestrichen.***
4. ***Eine Negativaussage („reist ohne Ausfälle") ist kein Beleg und soll als Lücke geführt werden, nicht als Meldung.*** ***Heute bestätigt:*** **die gestrige Paderborn-Negativaussage ist durch eine einzige gezielte Suche widerlegt worden — `Timur Gayret` fehlt mit Kreuzbandverletzung.** *Der Vorschlag sollte um eine Handlungsanweisung ergänzt werden:* **eine Negativaussage ist Anlass für eine gezielte Gegensuche, nicht für einen Eintrag.**
5. ***Der Laufzeitpunkt 22:05 MEZ trifft an Pokalabenden die laufenden 20:45-Spiele.*** *Vorschlag an den Nutzer, nicht an die Lehren: an Pokalabenden ein späterer Lauf oder ein Nachtrag am Folgemorgen.* **Heute ohne Kosten, weil keine Spiele liefen.**
6. ***Neu: H2H soll nur verwendet werden, wenn die Serie datierbar und aktuell ist.*** *Belegfall heute:* **die Schalke-Dortmund-Bilanz wird von zwei Quellen unterschiedlich gezählt (140 bzw. 160 Spiele) und endet in beiden Fällen 2023; die Leipzig-Mainz-Bilanz widerspricht der des Vortags.** **Vorschlag: eine H2H-Angabe ohne Datum des jüngsten Duells ist wie eine undatierte Ausfallmeldung zu behandeln — nachprüfen, und bei Widerspruch verwerfen.** *Das präzisiert Lehre 8 um das, was Lehre 12 für Ergebnisangaben längst verlangt.*

---

## Heute geprüft und verworfen

- **„1:1 n.V., 4:2 im Elfmeterschießen für Dortmund" als Ausgang von Frankfurt – Dortmund** (*`fotmob`*) — ***ein Spiel einer anderen Saison;*** *fünf Quellen nennen übereinstimmend 5:2 nach 90 Minuten.* **Lehre 12.**
- **Ein `headtopics`-Bericht zum 2:5, der „Commerzbank-Arena", `Niko Kovac` und `Klopp` nennt** — ***passt nicht zum Spiel von 2026;*** *Ergebnis zufällig gleich, Bericht verworfen.* **Lehre 12.**
- **„`Philipp Sander` gesperrt" für Leverkusen – Gladbach** — ***für die Bundesliga falsch:*** **zwei Pokalspiele Sperre aus der zweiten Runde gegen den KSC, „für die Bundesliga gilt die Sperre nicht", Urteil rechtskräftig.** *Vier Quellen.* ***Der teuerste Fund des Tages.***
- **„17:30 Uhr" für Frankfurt – Werder** — *drei Quellen, darunter Eintrachts eigene Vorschau, nennen 18:30.* **Lehre 12.**
- **„14:30" für Schalke – Dortmund und „16:30" für Elversberg – Stuttgart** (*beide aus `bundesliga.com`-URLs*) — *je eine Stunde zu früh gegenüber den primären Quellen, erkennbar eine Zeitzonenangabe.* **Lehre 12.**
- **`Lukas Kwasniok` als Paderborner Trainer** — *Vorschau von 2023; seine Paderborner Zeit endete 2025.* **Lehre 12.**
- **`Adolf Hütter` als Frankfurter Trainer** — *Eintrachts eigener Kanal führt `Dino Toppmöller`.* **Lehre 12.**
- **`Kasper Hjulmand` als Leverkusener Trainer** (*`fotmob`*) — *veraltet, vierter Tag in Folge erkannt und verworfen.*
- **Eine `ligainsider`-Schalkeseite** — *nach eigener Angabe 95 Tage alt; die darin genannte Ausfallliste nicht verwendet.* **Lehre 13 in der Gegenrichtung: undatiert ist nachprüfbar, veraltet ist es nicht.**
- **Eine alte `kicker.ch`-Aufstellung zu Frankfurt – Bremen** — *nach eigener Angabe rund 322 Tage alt; die darin genannte `Uzun`-Aufstellung nicht verwendet.*
- **„Leipzig Fünfter"** (*`yahoo`*) — *Punktzahl 22 stimmt, der Platz ist nach Tordifferenz der vierte;* ***Punktzahl übernommen, Platzangabe nicht.***
- **„Mainz führt im Direktvergleich 5:3 bei 2 Remis"** (*Vortagsstand*) **gegen „20 Pflichtspiele, Leipzig 9–4–7 vorn"** (*heute*) — ***nicht aufgelöst, beide nicht verwendet.***
- **„5 Siege Union, 2 Remis, 2 HSV" neben einem Torverhältnis „8:6 für die Hamburger"** — ***in sich widersprüchlich, Zahlen nicht verwendet.***
- **Widerspruch Freiburg – Kaiserslautern „1:2" gegen „2:1 für Freiburg"** — ***weiterhin nicht aufgelöst; der Sieg ist belegt, die Höhe nicht, und ich nenne deshalb keine.*** *Für keinen Tipp relevant.*
- **`Uwe Rösler` bzw. `Kwasniok` als Augsburger Trainer** — ***nicht aufgelöst;*** *der Vortagsstand (`Manuel Baum`, Quelle `fcaugsburg.de`) bleibt stehen, weil er die bessere Belegklasse hat.*

---

## Quellen dieses Laufs

***Alle Angaben stehen auf `WebSearch`-Zusammenfassungen; `WebFetch` ist zum vierundfünfzigsten Tag nicht nutzbar — heute nachweislich wegen DNS-Auflösung bei `www.bundesliga.com` und `profis.eintracht.de`.***

**Pokalausgänge:** `zdf.de`, `profis.eintracht.de` (*Spielbericht, über Suchzusammenfassung*), `sportschau.de` (*WDR*), `eurosport.de`, `ad-hoc-news.de`, `sport.de` (*Liveticker beider Spiele*), `radiofrankfurt.de`, `fussballnationalmannschaft.net`, `flashscore.de` (*Bochum – Augsburg*).

**Bayern-Pressekonferenz und Personalien:** `sport1.de`, `ran.joyn.de`, `fussballnationalmannschaft.net`, `nordbayern.de`, `ad-hoc-news.de`, `fussballdaten.de`, `fcbinside.de`, `thehardtackle.com`, `fcbayern.com` (*eigener Vorbericht*), `bavarianfootballworks.com`.

**Sander-Sperre:** `aachener-zeitung.de`, `gladbachlive.de`, `90min.de`, `gladbachtotal.de`, `ligaportal.at`.

**Vorschauen und Ausfalllisten:** `kicker.de` (*Aufstellungsseiten zu allen Sonntagsspielen*), `magazin.comunio.de`, `ligainsider.de`, `tipsterio.de`, `wetttippsheute.net`, `theplayoffs.news`, `statz.ai`, `yahoo.com`, `mightytips.com`, `sportsmole.co.uk`, `onefootball.com`, `news.de`, `sport-finden.de`, `schalketotal.de`, `particle.news`, `tufutbolero.com`, `headtopics.com`.

**Trainer und Debüts:** `sportschau.de` (*rbb, Thorup*), `sport1.de`, `ligaportal.at`, `feverpitch.de`, `tv.eintracht.de` (*Toppmöller*), `bundesliga.com` (*über Suchzusammenfassung*).

**Direkte Vergleiche:** `dazn.com`, `wettfreunde.net`, `tipsterio.de`, `theplayoffs.news`, `fussballdaten.de`, `myfootballfacts.com`, `bundesliga.com` (*Revierderby-Rekorde, über Suchzusammenfassung*).

**Anstoßzeiten:** `anstosszeiten.de`, `sport.de`, `wetttippsheute.net`, `flashscore.de`, `news.de`, `fussballnationalmannschaft.net`.

**Nicht erreichbar:** ***`www.bundesliga.com` und `profis.eintracht.de` (DNS — Freigabe in den Netzwerkeinstellungen nötig)***, `www.kicker.de` (*Volltext*), `datencenter.dfb.de`, `www.transfermarkt.de`, `www.weltfussball.de`, alle Vereinsseiten.
