# windsor.ai Erfahrungen: Wie schnell ist das Setup wirklich, warum beschweren sich Nutzer über Abbuchungen, und welcher Tarif ab 19 $ im Monat reicht?

Die Erfahrungen mit Windsor.ai folgen einem klaren Muster: Die Einrichtung ist in Minuten erledigt und spart messbar Zeit, der Ärger beginnt beim Geld. In den G2-Bewertungen zwischen August und Dezember 2026 loben laut der dortigen Zusammenfassung 15 Nutzer das schnelle Setup und 12 die intuitive Oberfläche; 6 nennen verwirrende Abrechnung als Kritikpunkt, 5 instabile Connectoren. Auf Trustpilot ergibt sich über 69 Bewertungen dasselbe Bild: effizientes Tool, wettbewerbsfähiger Preis, dazu wiederkehrende Klagen über Verlängerungen und Rückerstattungen.

Unten stehen alle Tarife mit Preisen, die Zählweise von Datenquellen und Accounts (der Punkt, an dem die meisten zu klein kaufen), die konkreten Beträge aus den Beschwerdefällen und die Situationen, in denen Windsor.ai die falsche Wahl ist.

> **Kurzüberblick:** Eine Marke mit Google Ads, GA4 und einem Social-Account kommt mit **Basic** aus: 3 Datenquellen, 75 Accounts, **19 $/Monat bei jährlicher Zahlung** (23 $ monatlich). Agenturen mit vielen Kundenkonten brauchen Plus oder Professional, weil nicht die Quellen, sondern die Accounts limitieren. Wer Daten alle 15 Minuten braucht, muss zu Professional.
> 👉 [Alle Tarife und die aktuelle Preisliste ansehen](https://windsor.ai/pricing/?fpr=li-353182)

## Die Tarife im Vergleich

| Tarif | Datenquellen / Accounts | Sync-Frequenz | Preis (USD) | Buchung |
| --- | --- | --- | --- | --- |
| Free | 1 Quelle / 1 Account (erste 30 Tage: 10 Quellen, 15 Accounts) | max. 5 Destination-Tasks, täglich, keine Backfills | 0 $ | [ Free-Tarif starten](https://windsor.ai/?fpr=li-353182) |
| Basic | 3 Quellen / 75 Accounts | max. 5 geplante Syncs pro Tag | 19 $/Monat jährlich, 23 $/Monat monatlich | [ Basic wählen](https://windsor.ai/pricing/?fpr=li-353182) |
| Standard | 7 Quellen / 75 Accounts | unbegrenzte Tasks, täglich oder stündlich | 99 $/Monat jährlich, 118 $/Monat monatlich | [ Standard wählen](https://windsor.ai/pricing/?fpr=li-353182) |
| Plus | 10 Quellen / 200 Accounts | unbegrenzte Tasks, stündlich | ab 249 $/Monat | [ Plus wählen](https://windsor.ai/pricing/?fpr=li-353182) |
| Professional | 14 Quellen / 500 Accounts | alle 15 Minuten | ab 499 $/Monat | [ Professional wählen](https://windsor.ai/pricing/?fpr=li-353182) |
| Enterprise | individuell | individuell, 15 Minuten | Angebot nach Demo | [ Enterprise anfragen](https://windsor.ai/pricing/?fpr=li-353182) |

Alle Preise in US-Dollar. Bei jährlicher Zahlung wird der Jahresbetrag einmal abgebucht, zu einem reduzierten Satz gegenüber der monatlichen Variante. Die verlinkte Preisliste ist die verbindliche Quelle; Plus und Professional werden dort als Einstiegspreise geführt, Enterprise individuell. Seat-Limits gibt es nicht, die Zahl der Nutzer ist in jedem Tarif unbegrenzt.

### Warum die Zählweise über den Tarif entscheidet

Windsor.ai zählt zwei Dinge getrennt: eine **Datenquelle** ist eine Plattform, ein **Account** ist eine konkrete ID darin. Google Ads ist eine Quelle, Facebook Ads eine zweite, Facebook Pages eine dritte, Instagram organisch eine vierte. Die Accounts summieren sich über alle Quellen hinweg: jedes Werbekonto, jede GA4-Property, jeder Kunde unter einem Google-Ads-MCC zählt einzeln. Auch ausgewählte Google-Sheets-Tabs gelten als Account.

Ein Beispiel: Eine Agentur mit 20 Kunden unter einer Google-Ads-MCC, dazu je Facebook Ads und GA4, nutzt 3 Datenquellen und 60 Accounts und liegt damit in Basic. Kommen Instagram organisch und Facebook Pages dazu, sind es 5 Quellen bei unverändert 60 Accounts. Basic ist dann zu klein, obwohl sich an der Zahl der Accounts nichts geändert hat.

Ein zweiter Punkt, der regelmäßig übersehen wird: Claude und ChatGPT sind Ziele, keine Datenquellen. Wer die KI-Anbindung nutzt, verbraucht damit kein Tarifkontingent.

## Was Nutzer tatsächlich loben

Die G2-Zusammenfassung für August bis Dezember 2026 nennt als häufigste Pluspunkte: schnelles und einfaches Setup (15 Nennungen), intuitive Oberfläche (12), Zeitersparnis durch automatisierte Extraktion statt manueller Reports (10) sowie unkomplizierte Anbindung von Werbeplattformen und Analytics (10).

Zwei Rückmeldungen zeigen, woher die Zeitersparnis kommt. Edwin E. beschreibt den Aufbau eines eigenen MCP-Servers für die Meta-Ads-API als monatelanges Genehmigungsverfahren und hält dagegen: "5 minutes setting up Windsor.AI, 2 minutes setting up Claude/ChatGPT" – die Zeitersparnis allein habe das Jahresabo gerechtfertigt. Eine andere Nutzerin beziffert den Effekt mit "saves us ten hours a week and removes the need for a part-time analyst".

Auf Trustpilot fällt das Lob ähnlich aus, mit einem anderen Schwerpunkt: Dort geht es häufiger um die Geschwindigkeit des Supports. Ein Nutzer berichtet von einem Verbindungsproblem mit einer MMP-Plattform, das in "15 minutes" gelöst wurde; ein anderer schreibt, echte Probleme würden "in just a single day" an die Entwickler eskaliert.

## Was Nutzer kritisieren

Dieselbe G2-Zusammenfassung listet vier wiederkehrende Beschwerden: unvollständige APIs und Integrationen, insbesondere rein lesender Zugriff auf Social-Plattformen (6 Nennungen), verwirrende Abrechnung mit überraschenden Jahresabbuchungen und unklaren Quellenoptionen (6), eine Lernkurve bei komplexeren Konfigurationen (5) sowie instabile Connectoren mit gelegentlichen Authentifizierungsfehlern (5).

Konkret klingt das so:

- Anni P. (Small Business, 4,0/5, 1. Dezember 2026) nennt als Schwäche: "Most of the time, we have some problems with the connectors to Data Studio and when sending PDF reports."
- Ein Mid-Market-Nutzer (4,5/5) schreibt, Plattform- und Ziel-Verbindungen schlügen "occasionally without reason" fehl, während andere Plattformen dasselbe Problem nicht hätten, und nennt BigQuery als Ziel beispielhaft.
- Jan Sytze H. (4,5/5, 28. November 2026) bemängelt, Social-Daten ließen sich nur lesen: Er würde gern Kommentare hinterlassen und Beiträge veröffentlichen, "right now, it's mostly" lesend.

Auf Trustpilot konzentriert sich die Kritik auf zwei Felder: Support-Qualität in Fehlersituationen und einen als streng empfundenen Umgang mit Verlängerungen und Rückerstattungen. Eine Bewertung mit einem Stern trägt den Titel "Useful Data Connections, but Costly Plans and Weak Reports"; der Volltext war nicht abrufbar, der Titel allein ist aber ein Signal, dass die fertigen Reports nicht jeden überzeugen.

## Der Punkt, an dem es teuer wird: Abrechnung und Verlängerung

Windsor.ai bestätigt in einer öffentlichen Antwort auf Trustpilot die Mechanik: Abos verlängern sich automatisch, bis sie gekündigt werden, und die Kündigung liegt in der Verantwortung des Kontoinhabers. Das ist bei SaaS üblich, erklärt aber nicht alle Beschwerden.

Ein G2-Nutzer (Mid-Market, 0,0/5, 19. Juni 2026) schreibt: "They promote a $19 a month plan and charge you yearly without you noticing." Der beworbene Einstiegspreis gilt für jährliche Zahlung; monatlich sind es 23 $ – ein Unterschied, der auf der Rechnung als Vierzehnfaches auftaucht, wenn man den Schalter nicht bewusst umlegt.

Zwei Trustpilot-Fälle zeigen, wie unterschiedlich Windsor.ai damit umgeht. Ein Nutzer hatte versehentlich ein Jahresabo abgeschlossen, innerhalb von 30 Minuten storniert und nicht genutzt; die erste Antwort war "no refunds" auf eine Abbuchung von 171 $. Nach öffentlicher Beschwerde antwortete das Unternehmen: "an annual plan picked by mistake and cancelled the same day, with no real usage, should not leave you out of pocket" und erstattete die 171 $ vollständig. In einem anderen Fall blieb es bei der Linie, dass automatische Verlängerung den bei der Anmeldung akzeptierten Bedingungen entspricht.

> Windsor.ai hat keine offizielle Frist veröffentlicht, innerhalb derer eine Kündigung oder Rückerstattung möglich ist. In den Allgemeinen Geschäftsbedingungen heißt es, dass Verkäufe grundsätzlich final sind und keine Rückerstattungen erfolgen, auch nicht für vorausbezahlte Monatsgebühren. Kulanz gibt es fallweise, einen Anspruch darauf nicht.

Was stattdessen dokumentiert ist: Wer mitten im Zyklus **downgradet**, bekommt den Restbetrag als Guthaben auf das Konto, nicht als Geld zurück. Wer zwischen monatlicher und jährlicher Zahlung wechselt, startet den neuen Zyklus am Tag des Wechsels, ebenfalls mit Guthabenverrechnung. Bei dieser Mechanik lohnt es sich, die Abrechnungsperiode beim Kauf bewusst zu wählen.

Vier Dinge, die vor dem Kauf auf die Liste gehören:

1. Im Checkout prüfen, ob jährliche oder monatliche Abrechnung aktiv ist. Der Preisunterschied zwischen Basic und Standard ist größer als der zwischen monatlich und jährlich.
2. Notieren, wie und wo gekündigt wird, und eine Erinnerung vor dem Verlängerungsdatum setzen.
3. Klären, ob der gewählte Einstieg ein Testzugang mit hinterlegter Karte ist oder der dauerhafte Free-Tarif. Der Free-Tarif startet mit erweitertem Umfang (10 Quellen, 15 Accounts) und fällt nach 30 Tagen auf 1 Quelle und 1 Account zurück; darüber hinausgehende Verbindungen werden pausiert, nicht gelöscht.
4. Bei Agenturkunden die Karte des Kunden hinterlegen, nicht die eigene. Genau daraus entstand auf Trustpilot ein Fall, in dem eine Abbuchung auf dem falschen Kartenkonto landete.

👉 [Preisliste mit monatlicher und jährlicher Abrechnung prüfen](https://windsor.ai/pricing/?fpr=li-353182)

## Deutsche Stimmen: zwei OMR-Bewertungen, beide über zwölf Monate alt

Auf OMR stehen zwei deutschsprachige Bewertungen, beide als älter als zwölf Monate markiert. Beide loben den Preis und die Anbindung an Google Sheets beziehungsweise Looker Studio; beide kritisieren die Oberfläche. Die eine nennt sie "direkt aus der Hölle, es ist sehr unübersichtlich", die andere schreibt, das Programm wirke "durch ihre Aufmachung unprofessionell". Zusätzlich bemängelt die erste Bewertung, der Google-Ads-Import laufe "nur in vorgegebenen Bahnen", und es gebe keine Templates.

Diese Einschätzungen stehen im Widerspruch zu den aktuellen G2-Rückmeldungen, in denen die Oberfläche zwölfmal als intuitiv gelobt wird. Der Widerspruch lässt sich nicht auflösen, aber zeitlich einordnen: Die OMR-Kritik ist über ein Jahr alt, die G2-Bewertungen stammen aus den letzten vier Monaten. Wer heute kauft, bewertet eine neuere Oberfläche. Ein aktueller Trustpilot-Nutzer schreibt allerdings weiterhin, die Oberfläche könne "modernized and polished" werden.

## Wo Windsor.ai an Grenzen stößt

Die folgenden Einschränkungen stammen aus Nutzerberichten und sind für die Kaufentscheidung relevanter als jede Funktionsliste.

**Live-Alerting.** Ein Nutzer bringt es auf den Punkt: Caching sorge dafür, dass nicht bei jeder Abfrage frische API-Calls anfallen, was gut für Kosten und Stabilität sei, aber "not really great for live alerting". Wer bei Überschreitung eines Budgets eine Minute später eine Meldung braucht, ist hier falsch.

**Organisches Social-Publishing.** Werbeplattformen lassen sich laut Windsor.ai per KI-Anweisung steuern, inklusive Pausieren von Kampagnen, Budgetänderungen und Start neuer Anzeigen; das gilt laut Unternehmen in jedem Tarif. Für organisches Social berichten Nutzer dagegen von rein lesendem Zugriff. Wer Posts über das Tool veröffentlichen will, sollte das vorher testen.

**Nachträgliche Änderungen an bestehenden Streams.** Ein Nutzer beschreibt, es sei "not very intuitive", einer bereits laufenden Power-BI-Verbindung nachträglich eine Spalte hinzuzufügen. Die Struktur steht, Änderungen kosten Zeit.

**Konfigurierbarkeit.** Ein Nutzer mit Fokus auf die Facebook-Ads-API schreibt, die API sei "still lacking some endpoints", und wünscht sich mehr Kontrolle, etwa beim Auflisten aller Accounts. Gelobt wird im selben Atemzug, dass Windsor.ai auf Anfrage Funktionen ergänzt.

**Sehr individuelle Pipelines.** Ein Enterprise-Nutzer (4,5/5) schreibt: "There is a bit of a learning curve when you first configure a destination", und ein weiterer: "Some configurations can take time to fully understand, especially when setting up custom data pipelines or advanced transformations." Wer eigene Transformationen und komplexe Zielstrukturen braucht, sollte den Aufwand einplanen.

Dem gegenüber steht, was das Tool technisch mitbringt: Ziele sind unter anderem Looker Studio, Power BI, Tableau, BigQuery, Snowflake, Databricks, Redshift, Datenbanken und Tabellen; dazu eine native Anbindung an Claude und ChatGPT, die laut Unternehmen in jedem Tarif funktioniert. Zertifiziert ist SOC 2 Type II, gehostet wird in ISO-27001-konformen Rechenzentren, der Speicherort der Daten ist konfigurierbar. Die API erlaubt 600 Requests pro Minute und 10.000 pro Tag.

## Windsor.ai oder Funnel und Supermetrics?

Aus den vorliegenden Bewertungen lässt sich dazu nur eine qualitative Aussage treffen, keine Preisgegenüberstellung. Ein Enterprise-Nutzer betitelt seine G2-Bewertung mit "Cheaper Than Funnel & Supermetrics, comes with more connections and a handy MCP Server"; ein weiterer schreibt, im Vergleich zu beiden Plattformen sei Windsor.ai günstiger und biete mehr Connectoren, und hebt hervor, dass die Connectoren nach Accounts aufgeteilt seien.

Das ist die Einschätzung von Nutzern, keine geprüfte Preistabelle. Wer die Anbieter vergleicht, sollte die jeweiligen Quellen- und Account-Limits nebeneinanderlegen, weil Windsor.ai genau dort begrenzt, während andere Anbieter anders zählen. Für welche Seite man sich entscheidet, hängt weniger am Listenpreis als daran, welches Kontingent zur eigenen Struktur passt.

## Häufige Fragen

**Kann man Windsor.ai kostenlos testen?**
Es gibt einen dauerhaften Free-Tarif mit 1 Datenquelle, 1 Account und 5 Destination-Tasks. In den ersten 30 Tagen läuft er mit größerem Umfang (10 Quellen, 15 Accounts) und fällt danach zurück. Historische Daten reichen im Free-Tarif und in der Testphase 30 Tage zurück.

**Wie oft werden die Daten aktualisiert?**
Basic erlaubt maximal 5 geplante Syncs pro Tag, wobei ein Backfill als ein Sync zählt. Ab Standard sind Destination-Tasks unbegrenzt und laufen täglich oder stündlich, bei Professional und Enterprise alle 15 Minuten. Ein Nutzer berichtet, durch Cache-Kontrolle auch in einer niedrigeren Stufe 15-Minuten-Aktualisierungen erhalten zu haben; das ist eine individuelle Absprache, keine Tarifleistung.

**Was passiert bei der Kündigung?**
Das Abo verlängert sich automatisch, bis es gekündigt wird. Die Kündigung muss vom Kontoinhaber ausgehen. Rückerstattungen sind laut Geschäftsbedingungen grundsätzlich ausgeschlossen; bei einem offensichtlich irrtümlich abgeschlossenen Jahresabo hat Windsor.ai im dokumentierten Fall nach Beschwerde erstattet.

**Zählt die Claude- oder ChatGPT-Anbindung als Datenquelle?**
Nein. KI-Chats sind Ziele, keine Quellen, und verbrauchen weder Quellen- noch Account-Kontingent. Die KI-Anbindung ist laut Windsor.ai in jedem Tarif enthalten.

**Lohnt sich der Sprung von Basic auf Standard?**
Nur bei zwei Bedingungen: mehr als 3 Datenquellen oder mehr als 5 geplante Warehouse-Syncs pro Tag. Beide Tarife enden bei 75 Accounts. Wer die 75 überschreitet, landet bei Plus, selbst wenn er mit 3 Quellen auskäme.

## Welcher Tarif zu welchem Fall passt

Für eine Marke mit einer Handvoll Werbekonten, Google Ads, GA4 und einem Social-Kanal reicht Basic für 19 $ im Monat bei jährlicher Zahlung. Das Setup ist an einem Nachmittag erledigt, die Ziele Google Sheets und Looker Studio sind abgedeckt, und die KI-Anbindung kostet nichts extra.

Sobald mehrere Kunden oder ein MCC mit vielen Unterkonten dazukommen, entscheidet die Account-Zahl, nicht die Quellenzahl: bis 75 Accounts Basic oder Standard, bis 200 Accounts Plus, bis 500 Accounts Professional. Wer 15-Minuten-Frische für Budgetsteuerung braucht, kommt an Professional nicht vorbei.

Nicht kaufen sollte, wer Live-Alerts auf Minutenbasis, organisches Social-Publishing aus dem Tool heraus oder eine frei konfigurierbare API ohne feste Endpunkte braucht. Für diese drei Fälle gibt es bessere Werkzeuge, unabhängig vom Preis.

Zwei Dinge vor dem Abschluss: die Abrechnungsperiode im Checkout bewusst auf monatlich stellen, wenn die jährliche Abbuchung nicht gewollt ist, und die Kündigungsfrist im Kalender notieren, weil die Verlängerung automatisch läuft und eine offizielle Rückerstattungsfrist nicht existiert.

👉 [Zu den Tarifen und Konditionen von Windsor.ai](https://windsor.ai/pricing/?fpr=li-353182)
