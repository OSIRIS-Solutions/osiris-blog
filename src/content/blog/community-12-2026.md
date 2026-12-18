---
title: "Community Meeting am 16.12.2026"
description: "OSIRIS 3.0 geht in die Beta: Wir haben neue Module, zwölf Sprachen und viele Verbesserungen vorgestellt. Hier findet ihr die Zusammenfassung, die Folien und Hinweise zum Testen."
pubDate: 2026-12-18
language: "de"
category: "Community"
authors:
    - jkoblitz
tags: [Release, Community]
heroImage: "../../assets/community-12-2026.png"
---

Vielen Dank an alle, die bei unserem letzten Community Meeting des Jahres dabei waren! Statt des angekündigten Jahresrückblicks stand diesmal die Beta von OSIRIS 3.0 im Mittelpunkt. Es gibt so viele Neuerungen, dass wir den Rückblick auf die Community Days im Januar verschoben haben. Neben neuen Modulen und der erweiterten Mehrsprachigkeit haben wir viele kleinere Verbesserungen gezeigt und eure Fragen aufgenommen.

Hier findet ihr [die gezeigte Präsentation als PDF-Datei](/docs/OSIRIS%20Community%202026-12.pdf). Im Folgenden habe ich die wichtigsten Themen und Neuerungen zusammengefasst, die wir im Meeting besprochen haben.

## OSIRIS 3.0 ist als Beta da!

Neue Module, Änderungen an der Datenstruktur, einheitlichere Seiten und zahlreiche Fehlerbehebungen: Die Liste der Änderungen passte nur mit Schriftgröße 2,5 auf eine Folie. Ein großer Teil davon geht auf Funktionen zurück, die Einrichtungen gesponsert haben. Vielen Dank dafür – von diesen Entwicklungen profitiert die gesamte Community!

**Version 3.0 bleibt vorerst eine Beta.** Für einen großen Release brauchen wir noch mehr Tests, insbesondere mit bestehenden Datenbeständen und individuellen Konfigurationen. Wir rechnen damit, dass die Beta-Phase bis Ende Januar dauert, und freuen uns über eure Unterstützung beim Testen.

### Zwölf Sprachen und übersichtlichere Eingabefelder

OSIRIS unterstützt jetzt **zwölf Sprachen**. Seit dem letzten Community Meeting dazugekommen sind Ukrainisch, Portugiesisch, Dänisch und Rumänisch. Die Übersetzungen haben wir mit DeepL und einem eigenen Glossar erstellt. Wenn ihr eine der Sprachen nutzt und euch unpassende Begriffe auffallen, freuen wir uns über Hinweise und Unterstützung.

Die bisherigen Eingabemasken mit Deutsch und Englisch in zwei Spalten wurden systematisch durch umschaltbare mehrsprachige Felder ersetzt. Dort könnt ihr leichter erkennen, welche Sprachfassungen bereits Inhalte enthalten. Welche Sprachen verfügbar sind, legt ihr im Adminbereich fest. Englisch ist standardmäßig hinterlegt; eine andere Standardsprache muss auf dem Server eingerichtet werden. Bei gehosteten Installationen könnt ihr euch dafür bei uns melden.

In einem neuen Admin-Tab könnt ihr außerdem **Sprachtexte überschreiben**. Wer etwa „Infrastrukturen“ lieber „Services“ oder „Forschungsbereiche“ lieber „Programmbereiche“ nennen möchte, kann das dort einstellen. Bisherige Umbenennungen aus der Feature-Tabelle sollen bei der Migration übernommen werden. Ihr könnt nach dem angezeigten Text oder nach einem internen Sprachschlüssel suchen. Die Schlüssel lassen sich im Adminbereich einblenden, damit ihr das gewünschte Label gezielt findet.

Auch benutzerdefinierte Textfelder können mehrsprachig sein. Ein bestehendes Feld lässt sich entsprechend umwandeln; **diese Umstellung kann allerdings nicht rückgängig gemacht werden**. Ein Schloss-Symbol macht die festgelegte Einstellung sichtbar. Lokalisierte Felder stehen außerdem für Dropdowns und Zahlenfelder zur Verfügung.

### Bedingte Formularfelder

Custom Fields können jetzt eine vorgeschaltete Ja-Nein-Frage bekommen. Erst bei „Ja“ erscheint das eigentliche Feld. Die Antwort auf die Frage und der Feldinhalt werden getrennt gespeichert, sodass ihr beide Angaben in der erweiterten Suche filtern könnt.

## Initiativen und Objectives

Mit dem neuen Modul könnt ihr abbilden, welche Ziele eure Einrichtung verfolgt und wer daran mitarbeitet. Es ist bewusst flexibel: Neben strategischen Programmen und Missionen kommen zum Beispiel Arbeitsgruppen, Netzwerke, Verbünde, Service-Teams, Gremien oder Querschnittsinitiativen infrage.

Bei einer Initiative ist nur der Name verpflichtend. Weitere Felder könnt ihr konfigurieren und umbenennen. Wenn ihr einzelne Unterziele erfassen möchtet, ergänzt ihr **Objectives**; ansonsten könnt ihr die Initiative auch ohne sie nutzen.

Mitglieder und ihre Rollen lassen sich zuordnen, und die Zugehörigkeit erscheint im Personenprofil. Auch Förderorganisationen, Aktivitäten, Publikationen und Projekte können verknüpft werden. Über die Formulare entscheidet ihr selbst, wo eine Zuordnung zu Initiativen oder Objectives angeboten wird – etwa nur bei Projekten oder bei ausgewählten Aktivitätstypen.

> Welche **Anwendungsfälle habt ihr für Initiativen und Objectives**? Ich würde eure Beispiele gerne im Wiki ergänzen, damit wir dort neben den bisherigen Beispielszenarien auch Erfahrungen aus der Praxis zeigen können.

## Kooperationen an einer Stelle

Neben Projektpartnern und Verbünden bei Infrastrukturen gibt es nun **eigenständige Kooperationen**. Der neue Tab „Kooperation“ führt diese Informationen zusammen. Zusätzliche Vereinbarungen könnt ihr als eigene Kooperation erfassen und bei Bedarf Dokumente wie Verträge hinterlegen. Für das direkte Anlegen und das Hochladen von Dokumenten gibt es eigene Rechte.

Mit derselben Institution lassen sich mehrere aufeinanderfolgende Kooperationen abbilden. Eine bestehende Kooperation könnt ihr über eine Verknüpfung verlängern oder durch eine Folgekooperation ergänzen. Die einzelnen Einträge bleiben sichtbar und fließen zugleich in die gemeinsamen Auswertungen ein. So lassen sich Partnerorganisationen und Kooperationen unterscheiden und beispielsweise nach Ländern auswerten.

Die verschiedenen Kooperationsformen werden auch an die Portfolio-API übergeben und in der Karte berücksichtigt.

## Der Formular-Builder in weiteren Modulen

Den Formular-Builder kennt ihr bereits von den Aktivitäten. Jetzt steht er auch für **Projekte und Anträge, Events und Deadlines, Infrastrukturen, Initiativen und Kooperationen** zur Verfügung. Damit könnt ihr die Formulare dort auf die gleiche Weise konfigurieren und beispielsweise Pflichtfelder einfacher festlegen.

Bestehende Formularkonfigurationen sollen bei der Migration übernommen werden. Bitte prüft nach einem Beta-Upgrade besonders eure selbst angepassten Formulare.

Die Entwurfsphase für Projektanträge ist bereits vorbereitet und konfigurierbar, aber noch nicht vollständig implementiert. Ob sie schon mit dem fertigen Release 3.0 verfügbar sein wird, ist noch offen.

## Patente: zusätzliche Felder und neue Auswertungen

Für Patente gibt es vier neue Datenfelder und ein neues Analysemodul. Damit könnt ihr Patente nach ihrem Status auswerten und sehen, welche bald auslaufen. Voraussetzung sind eine passende Formularkonfiguration und die Aktivierung in den Funktionen. Ein Wiki-Beitrag zur Einrichtung und Nutzung soll folgen.

Weitergehende Erweiterungen haben wir wegen des hohen Entwicklungsaufwands zunächst zurückgestellt. Eine Schnittstelle zum Europäischen Patentamt bleibt für die Zukunft geplant.

## Ressourcenhub und Dokumentenbibliothek

Der Ressourcenhub bietet einen zentralen Einstieg zu Informationen, Materialien und Links und kann auch als alternative Startseite genutzt werden. Ihr könnt zwischen einer Kartenansicht und einem interaktiven Bild wechseln; eure Auswahl wird gespeichert. Der Bereich ist durchsuchbar, über die Command Palette erreichbar und lässt sich umbenennen.

Im Meeting haben wir auch darüber gesprochen, wie ein Netzwerk den Hub nutzen möchte: Die Geschäftsstelle braucht einen gemeinsamen Anlaufpunkt für Informationen, die bisher an unterschiedlichen Stellen lagen. Dazu gehören Kontaktinformationen, Links zur Nextcloud und Verweise auf Dokumente, Ordner oder Trainings. Der Hub dient dabei als Referenz- und Linksammlung. Wie gut er im Alltag angenommen wird, soll sich nun in der Nutzung zeigen.

Dazu passt die neue **allgemeine Dokumentenbibliothek**. Hier könnt ihr Dateien wie Corporate-Design-Materialien oder Guidelines ablegen, ohne sie einer bestimmten OSIRIS-Entität zuordnen zu müssen. Über einen stabilen Link lassen sie sich anschließend beispielsweise im Ressourcenhub einbinden.

## News mit redaktionellem Workflow

Die News-Funktion bekommt einen optionalen Redaktionsprozess. Autor:innen können einen Artikel vorschlagen, aus dem die Redaktion eigene Fassungen für verschiedene Kanäle erstellt – etwa für Website, Newsletter und soziale Medien. Die Kanäle konfiguriert ihr im Adminbereich.

Die Fassungen können anschließend noch einmal von den Autor:innen geprüft und freigegeben werden. Alternativ übernimmt die Redaktion die Freigabe selbst. Über die API lassen sich die Inhalte weitergeben und zum Beispiel automatisiert auf einer Website anzeigen.

## Anmeldung und Personenprofile

Ein OSIRIS-Konto lässt sich nun mit **Single Sign-on** verknüpfen. Damit ist eine Anmeldung über das OSIRIS-Konto oder über Single Sign-on möglich. Die im letzten Meeting angesprochene Kombination aus LDAP-Synchronisierung und Single Sign-on konnten wir noch nicht untersuchen; sie bleibt auf unserer Liste.

Auch in den Personenprofilen hat sich einiges getan:

- **Akademische Titel** könnt ihr jetzt im Vokabular anpassen.
- **Funktionsaccounts**, etwa für Administration oder Gruppen, lassen sich gesondert markieren. Sie erscheinen nicht mehr in Autor:innenlisten und sind in der Personenübersicht standardmäßig ausgeblendet. Dort könnt ihr sie bei Bedarf einblenden.
- Über das Drei-Punkte-Menü könnt ihr eine **Profilvorschau** öffnen und sehen, wie andere euer Profil sehen.
- Ein optionaler **Kontaktbutton** bietet selbst gewählte Kontaktwege an, zum Beispiel Microsoft Teams oder Matrix. Sichtbar ist er für andere beziehungsweise in der Profilvorschau.
- Ein neuer Tab zeigt **Zugehörigkeiten zu Initiativen und Forschungsbereichen**. Für Organisationseinheiten gibt es außerdem eine Timeline.

## Viele kleine Verbesserungen

Neben den neuen Modulen gibt es Änderungen, die euch im Alltag Arbeit sparen sollen. Bestehende **Aktivitätstypen lassen sich kopieren**, wenn ihr für einen neuen Typ nur wenige Formularfelder ändern möchtet. Kolleg:innen könnt ihr direkt über die OSIRIS-Inbox zu Events einladen. Bei Projektanträgen lassen sich frühere Phasen korrigieren, ohne den aktuellen Status zu ändern.

Die Tabellen für Aktivitäten und Personen wurden beschleunigt und **merken sich Filter und Einstellungen**, wenn ihr zwischendurch auf eine andere Seite wechselt. Ein sichtbarer Button setzt die Filter wieder zurück.

Über **API-Clients** könnt ihr externe Anwendungen registrieren und ihnen gezielt begrenzte Rechte geben. Eine Anwendung, die Publikationen lesen soll, kann so auf diesen Zugriff beschränkt werden.

### Welche Funktionen entfallen?

Der automatische **Google-Scholar-Import** wurde abgeschaltet. Er funktionierte bereits in Version 2.1 nicht mehr zuverlässig, da Google Scholar automatisierte Abfragen durch externe Dienste nicht zulässt.

Außerdem haben wir die **Visualisierung der Abteilungsübersicht** entfernt. Mehrfachzählungen führten zu schwer nachvollziehbaren Verschiebungen, und die Darstellung wurde häufig als Personen- oder Gruppenranking verstanden. Andere Visualisierungen und die Darstellung der Zusammenarbeit zwischen Gruppen bleiben erhalten. Falls ihr die entfernte Übersicht besonders hilfreich fandet, meldet euch gerne mit eurem Anwendungsfall.

## Änderungen an den APIs

Mit der neuen Speicherung mehrsprachiger Inhalte ändern sich auch Datenformate. **Wenn ihr eigene Anwendungen oder Berichte an die OSIRIS-API angebunden habt, testet diese bitte frühzeitig mit Version 3.0.** Eine Biografie wird beispielsweise als Objekt mit Sprachfassungen gespeichert statt als einzelner Text.

Das Feld „Funding Organization“ ist nun auch bei Aktivitäten und Initiativen verfügbar und kann mehrere Einträge enthalten. Die reguläre OSIRIS-API gibt es deshalb als Liste aus; in der Portfolio-API bleibt es ein kommaseparierter String.

Die **Portfolio-API liefert die ausgewählte Sprache** zurück. Über den Parameter `lang` legt ihr fest, welche Sprachfassung ihr abfragen möchtet. Das betrifft insbesondere Felder, die bisher als Sprachobjekt ausgegeben wurden und nun als einfacher Text zurückkommen. Eine Übersicht der Breaking Changes findet ihr im API-Bereich des Wikis.

Bei der Frage nach der Ausgabe mehrsprachiger Aktivitäten waren noch Details offen. Wir haben dazu geprüft und können bestätigen, dass in der Ausgabe einzelner Aktivitäten in der Portfolio-API die ausgewählte Sprache bei allen Feldern korrekt zurückgegeben wird. Allerdings trifft dies nicht auf Bulk-Abfragen oder Listen von Aktivitäten zu, da hier ein neu-rechnen der Templates zu lange dauern würde. Wir überlegen, ob wir dafür eine Lösung finden können.

## Die Beta testen: Worauf ihr achten solltet

Wenn möglich, führt das Upgrade zunächst auf einem **Testserver** durch. Für gehostete Installationen steht ebenfalls eine Testumgebung zur Verfügung. Vor dem Upgrade solltet ihr eure Daten sichern und die neue PHP-Abhängigkeit für Single Sign-on aktualisieren.

Nach der Migration erstellt OSIRIS einen ausführlichen Bericht. Ihr könnt ihn am Ende der Seite herunterladen und später erneut ansehen. Bitte prüft insbesondere:

- eure individuell angepassten Formulare und Pflichtfelder,
- Personenprofile und mehrsprachige Inhalte,
- Berichte und Berichtsvorlagen,
- eigene API-Anbindungen und Filter (z.B. in Berichten) auf bisherige Sprachfelder wie `name_de`.

Gerade Rückmeldungen von Einrichtungen mit länger gewachsenen Datenbeständen helfen uns sehr. Meldet Fehler und unerwartetes Verhalten gerne, damit wir sie vor dem großen Release beheben können.

## Fragen aus der Community

### Organisationen und Berichte

Beim direkten Anlegen von Organisationen fehlte bislang die Suche, die ihr bereits aus anderen Formularen kennt. Im Meeting habe ich angekündigt, diese mit einem kleinen Update freizuschalten. Mit den neuen Kooperationen werden Organisationen häufiger auch ohne einen solchen Formularkontext angelegt.

Außerdem ging es um mehrsprachige Synonyme und alternative Organisationsnamen sowie zusätzliche Kennungen für Organisationen ohne ROR-ID, zum Beispiel Wikidata. Hierfür haben wir schon eine erste Test-Implementierung vorbereitet und werden vermutlich Wikidata und ein paar weitere Identifier, die wir über ROR beziehen können, in den nächsten Tagen ergänzen.

Gemeldet wurden auch Probleme beim Speichern bestehender Berichtsvorlagen sowie umfangreiche Berichte, deren Ausgabe vorzeitig endet. Diese Fälle schauen wir uns an. Falls ihr ähnliche Probleme beobachtet, meldet sie bitte über GitHub oder direkt an unser Team. 

### Autor:innenrollen und die Bestätigung von Aktivitäten

Eine Frage aus der Community betraf die Rollen von Autor:innen und deren Auswirkungen auf Berichte und Auswertungen.
Die Rollen First, Last oder Middle Author haben grundsätzlich keine weiteren Auswirkungen auf Berichte oder Auswertungen. Eine Ausnahme sind die Coins, wenn eure Einrichtung diese nutzt, da "Middle"-Autor:innen nur die Hälfte der Coins erhalten. Mehrere First- oder Last-Author-Angaben und die Corresponding-Rolle werden entsprechend gekennzeichnet. Für Version 3 ist außerdem ein weiteres Personenfeld „Persons“ angekündigt, das sich um eine Rolle ergänzen lässt.

Nach einem Import müssen Nutzer:innen ihre Aktivitäten nicht zwingend einzeln bestätigen. Zum Start können sie alle Aktivitäten auf einmal bestätigen. Setzt der Import `approved` bereits auf `true`, ist eine zusätzliche Bestätigung je nach Importkonfiguration nicht nötig.

Auch eine **gesperrte Aktivität kann noch bestätigt werden**. Dabei lässt sich eine fehlende Zugehörigkeit ergänzen; bearbeiten können Nutzer:innen den gesperrten Eintrag aber nicht. Für Hinweise auf Tippfehler oder Rückfragen an die Redaktion gibt es derzeit keinen direkten Kommunikationsweg innerhalb von OSIRIS. Eine solche Möglichkeit wurde bereits diskutiert, hat aktuell aber keine hohe Priorität.

### Weitere Journalverzeichnisse

Aus der Runde kam der Wunsch, neben OpenAlex auch nationale Journalverzeichnisse wie **EZB und ZDB** zu berücksichtigen. Das ist bislang nicht eingeplant. Ein entsprechender Feature-Request auf GitHub soll den Bedarf festhalten.

## Community Days im Januar

Das **Programm unserer Community Days im Januar 2027 steht fest**! Zum Zeitpunkt des Meetings waren rund 30 Personen angemeldet. Auch wenn eure Einrichtung OSIRIS noch nicht nutzt und ihr eine Einführung erst prüft, seid ihr herzlich willkommen. 

Am ersten Tag sind ein Rückblick auf die Entwicklung von OSIRIS, eine kompakte Vorstellung von Version 3.0 sowie Impulse der KFiD und aus der Community geplant. Dazu kommen ein World Café zu Metadaten und Integration, eine Live-Demo zum Reporting und ein gemeinsames Abendessen.

Am zweiten Tag geht es unter anderem um **Genehmigungsworkflows in der Praxis**. Parallel sind Angebote zu Transferleistungen und zum Austausch für IT-Interessierte vorgesehen. Ein weiteres World Café widmet sich den **OSIRIS Commons**. Zum Abschluss gleichen wir unsere bisherigen Prioritäten mit den Ergebnissen der beiden Tage ab und diskutieren die Roadmap.

Die Anmeldung ist noch bis Mitte Januar möglich. Das vollständige Programm und weitere Informationen findet ihr auf der [Seite zu den Community Days](https://osiris-app.de/community-days). Für die Vorstellungsrunde ist eine Folie und eine Minute pro Person vorgesehen; nähere Informationen dazu folgen für die Teilnehmenden.

## Zum Jahresende

Eure Rückmeldungen aus der Community-Umfrage sind bereits in die Entwicklung von OSIRIS 3.0 eingeflossen. Die Geschenkbox ist bei der Gewinnerin angekommen – vielen Dank an alle, die mitgemacht haben! Die [Umfrage bleibt weiterhin offen](https://forms.cloud.microsoft/e/15Thq73N1G), auch wenn die Verlosung abgeschlossen ist.

Im Blog findet ihr außerdem einen Beitrag zu [Open Science und der Barcelona Declaration](/blog/26-11-21-barcelona-declaration-praxis/). Und falls eure Einrichtung OSIRIS einsetzt, aber noch nicht in der [Liste aktiver Installationen](https://wiki.osiris-app.de/topics/implementations/) im Wiki steht, gebt uns gerne Bescheid. Wir kennen nicht alle Installationen und freuen uns, wenn wir die Übersicht gemeinsam vervollständigen können.

Vielen Dank für eure Fragen, eure Ideen und eure Unterstützung in diesem Jahr. Ich freue mich darauf, euch bei den Community Days wiederzusehen. Bis dahin wünschen wir euch schöne Feiertage und einen guten Start ins neue Jahr!
