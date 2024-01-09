[[_TOC_]]

# Einführung

Es soll mithilfe der Technologien Springboot mit REST und H2 sowie Flutter eine App für die Hochschule München entwickelt werden, welche die Aufgabe hat, entweder

* das Studentenleben an der Hochschule zu erleichtern oder
* das Thema Nachhaltigkeit besser im Alltag zu verankern und zu leben.

Dabei sollen außerdem folgende **Rahmenbedingungen** gelten:

* Es sollte sich um eine verteilte Anwendung mit potentiell vielen Nutzern handeln.
* Die App sollte prinzipiell sinnvoll und anwendbar sein, sowie fachlich vollständig.
* Die CRUD Funktionalität sollte in irgendeiner Form Verwendung finden.
* Es sollte keine Finanztransaktionen unterstützt werden (z.B. Zahlen von Diensten mit Paypal oder Kreditkarte).
* Registrierung, Login und Security dürfen (ausnahmsweise) weggelassen werden.

---

Unter Berücksichtigung dessen haben wir uns nach dem Teamgespräch vom [24.10.2023](https://gitlab.lrz.de/swe1_ws_2324/projects/project_14/-/wikis/Dokumentation-der-w%C3%B6chentlichen-Teamgespr%C3%A4che#anchor-24102023) und vom [31.10.2023](https://gitlab.lrz.de/swe1_ws_2324/projects/project_14/-/wikis/Dokumentation-der-w%C3%B6chentlichen-Teamgespr%C3%A4che#anchor-31102023) auf eine _Bücherkreisel-App_ geeinigt.

## Beschreibung des Produkts

Die App soll hierbei ein Mittel dazu sein, dass Studenten unkompliziert Lernmaterialien oder sonstige Bücher anbieten und kostengünstig kaufen können. Da sich die Zielgruppe der App auf Studenten der HM beschränkt, können die Bücher weiter in fachliche Themengebiete und bestimmte Veranstaltungen kategorisiert werden. Die Literatur kann so besonders einfach an niedrigere Semester weitergegeben werden, da sich diese zwischen Semestern meist kaum verändert.

Die Nutzer können Anzeigen erstellen, welche einen Preis, Bilder und eine Beschreibung des Artikels sowie Kontaktmöglichkeiten zum Verkäufer beinhalten. Nachdem eine Anzeige erstellt wurde kann sie gelöscht und bearbeitet werden.

Andere Nutzer können nun entweder per Zufall am Startbildschirm oder mithilfe der Suchfunktion, welche sowohl mit Freitext, als auch mit den hochschulspezifischen Kategorien arbeitet, auf eine Anzeige stoßen und sich diese anzeigen lassen.

Besteht Kaufinteresse, so kann der Nutzer den Verkäufer mit den in der Anzeige stehenden Möglichkeiten kontaktieren. Nachdem eine Kaufvereinbarung getroffen worden, kann der Verkäufer den Artikel als reserviert markieren, um anderen Nutzern zu anzuzeigen, dass es zwar einen Käufer für diesen Artikel gibt, die Übergabe jedoch noch nicht stattfand.

Nachdem der Artikel verkauft wurde, löscht der Verkäufer selbstständig die Anzeige.

Die App soll explizit nicht als Verkaufsportal mit Zahlungsmöglichkeiten, etc. fungieren, sondern lediglich ein Ort sein, über den Verkäufer und Käufer in Kontakt treten können.

Stakeholder für dieses Projekt sind einerseits die Entwickler, die ein möglichst nützliches Produkt liefern wollen, und eventuell die Vertreter der Hochschule, die dieses Projekt fördern, unterstützen und bewerben.

## MVP

Das Minimum Viable Project besteht in diesem Fall aus der Möglichkeit, Anzeigen zu erstellen, zu bearbeiten und zu löschen. Außerdem muss eine (Freitext-)Suchfunktion implementiert werden, mit der potenzielle Käufer nach einem Buch suchen können.

Dieses MVP kann um folgende Funktionalitäten erweitert werden (festgelegt am [07.11.2023](https://gitlab.lrz.de/swe1_ws_2324/projects/project_14/-/wikis/Dokumentation-der-w%C3%B6chentlichen-Teamgespr%C3%A4che#anchor-07112023)):

* **Benutzerkonten**: Bessere Verwaltung und Übersicht der Anzeigen und Kontaktanfragen
  * _Bewerten von Benutzern_: Kann Betrug vorbeugen
  * _Statistik über alle veröffentlichen Anzeigen_
* **Suchfunktion**:
  * _Standortbasierte Suche_
  * _Erweiterung um Kategorien_
  * _Möglichkeit, Artikel zu reservieren_
  * _Automatische Moderation der Anzeigen_
* **Benachrichtigungen**
* **Tutorial beim ersten Öffnen der App**

# Figma Design

Als Grundlage der Entwicklung für das Frontend wurde ein Figma Design erstellt: [Link](https://www.figma.com/file/CnnrUW4qxvZRPAeWlvhY4w/App?type=design&node-id=0%3A1&mode=design&t=dmkWvecUC6NNNPJd-1)

# CRUD-Funktionalität

Als Mindestanforderung ist die Implementierung der CRUD-Funktionalität in irgend einer Form gegeben. CRUD steht hierbei für:

* Create - Erstellen von Anzeigen durch den Benutzer
* Read - Aufrufen der Anzeigen durch andere Benutzer
* Update - Bearbeiten der Anzeige durch den Benutzer
* Delete - Löschen der Anzeige durch den Benutzer

Das Frontend soll diese Funktionalitäten auf dem Backend ausführen können und so dessen Datenbank bearbeiten können.

# Dokumentation der API

Zur Kommunikation zwischen Frontend und Backend wird eine REST-API verwendet.

Diese ist aufgrund des Umfangs auf einer eigenen Seite angesiedelt: [Dokumentation der API](Dokumentation-der-API)

## Kontextdiagramm

![kontextdiagramm.drawio.png](uploads/35598441c68879b2434e8c7f76bb7fe5/kontextdiagramm.drawio.png)

(aufgrund von mermaid sieht dieses Diagramm "missraten" aus)

# UML

## Stateübergreifend

Es wird von diesem Datenmodell ausgegangen. Implementationen im Backend und im Frontend mögen sich unterscheiden, folgend dennoch diesen Grundzügen

![dom_nemodell](uploads/8719b8eb28b51488ce1423549352bcf5/dom_nemodell.png)

## Allgemeiner Aufbau

Grafik zum bearbeiten: https://go.gliffy.com/go/share/sqtj3cc974w86a8qws38

![grundaufbau](uploads/d0e42421e684493a1d551abc904c29d7/grundaufbau.png)

## Aktivitätsdiagramm

Grafik zum bearbeiten: https://go.gliffy.com/go/share/swfl5ccqbs8oobklxdtc

![aktivit_tsdiagramm__1\<span data-escaped-char\>\<span data-escaped-char\>\<span data-escaped-char\>\<span data-escaped-char\>\<span data-escaped-char\>\_\</span\>\</span\>\</span\>\</span\>\</span\>](uploads/7998f0587633ae08cf82e9a9bee57f9e/aktivit_tsdiagramm__1_.png)

## Frontend

**Grundaufbau Frontend:**

* **`Backend`**: Genutzt wird ein HTTPClient, der von abstrahierten Klassen `UserAPI` und `ListingAPI` verwendet wird, um mit dem Backend zu kommunizieren. Klassen `User` und `Listing` bilden zugehörige Backend-Klassen ab.
* **`AppState`**: Der AppState definiert weiter den aktuellen Status der Anwendung. Z.B. ob ein Nutzer eingeloggt ist, welches Listing aktuell betrachtet wird etc.
* **`Darstellung`**: Der restliche Code dient zur Darstellung und Interaktion mit Nutzereingaben.

## Backend

**Grundaufbau Backend:**

- Main-Klasse mit Applikation
- Drei Klassen User, Article, ((Conversation)):
- Dazu jeweils Controller und eigenes Repository
- Static class mit Suchfunktion

User: String alias, String email, String hash(pw), Long user_id, String token hash(pw x user_id)

Article: List pictures, String title, String/enum Category, boolean delivery, String description, Long owner_id, boolean reserved

Conversation: TBD

TODO: UML generieren

# Dokumentation der Tests

## Frontend

Unit Tests

![äquivalenzklassen frontend.png](uploads/6ce2455a18e5e883a3838d9d57e4fb17/%C3%A4quivalenzklassen_frontend.png)Widget Tests

![Screenshot 2024-01-09 153212.png](uploads/92c515406f7733b92ead165a88527516/Screenshot_2024-01-09_153212.png)

## Backend

**Äquivalenzklassen und Grenzfalltests für die Benutzerfunktion:**

![Äquivalenzklassen_und_Tests_Benutzer](uploads/2d809571a17e7710daaa606ecd246dc3/%C3%84quivalenzklassen_und_Tests_Benutzer.png)

**Äquivalenzklassen und Grenzfalltests für die Anzeigenfunktion:**

| Äquivalenzklassen |  |  |  |
|-------------------|--|--|--|
| Szenario | Richtige Eingabe | Flasche Parameter | Funktion nicht implementiert (Automatisch durch Spring implementiert) |
| Result | HTTP Status-Code Success | HTTP Status-Code Error | HTTP-Status 501 – Not Implemented |
|  |  |  |  |
| Testfall | TC02 | TC01 |  |
| Beschreibung | Erfolgreiches Erstellen einer Anzeige | Erstellen einer neuen Anzeigen mit ungültiger Nutzer ID |  |
| Eingabe | Images = Liste von in Base64 formartierte Bilder, Title = Titel, Price = 29.99, Category = INFORMATIK, OffersDelivery = true, Description = Beschreibung, IsReserved = false, user_id = 1, Location = München, Contact = gregor@samsa.pl, Token = Token des Nutzers | Images = Liste von in Base64 formartierte Bilder, Title = Titel, Price = 29.99, Category = INFORMATIK, OffersDelivery = true, Description = Beschreibung, IsReserved = false, user_id = 2, Location = München, Contact = gregor@samsa.pl, Token = Token des Nutzers |  |
| Erwartetes Ergebnis | HTTP Status 201 Anzeige | HTTP Status 401 |  |
|  |  |  |  |
|  | TC03 |  |  |
|  | Rückgabe aller Anzeigen |  |  |
|  | \- |  |  |
|  | HTTP Status 200 Liste aller Anzeige |  |  |
|  |  |  |  |
|  | TC04 |  |  |
|  | Rückgabe aller Anzeigen nach Suchfilter |  |  |
|  | Location = München SearchString = Beschreibung |  |  |
|  | HTTP Status 200 Liste aller Anzeige gemäß Parameter |  |  |
|  |  |  |  |
|  |  | TC05 |  |
|  |  | Löschen einer Anzeige mit nicht existierender ID |  |
|  |  | user_id = ID des Nutzers Token = Token des Nutzers |  |
|  |  | HTTP Status 404 |  |
|  |  |  |  |
|  | TC07 | TC06 |  |
|  | Löschen einer Anzeige | Löschen einer Anzeige mit nicht falscher User ID |  |
|  | user_id = ID des Nutzers Token = Token des Nutzers | user_id = ID des Nutzers + 1 Token = Token des Nutzers |  |
|  | HTTP Status 204 | HTTP Status 401 |  |
|  |  |  |  |
|  | TC09 | TC08 |  |
|  | Post Request mit nicht existenten ID | Post Request mit falscher User ID |  |
|  | ID = 2 Images = Liste von in Base64 formartierte Bilder, Title = Titel, Price = 29.99, Category = INFORMATIK, OffersDelivery = true, Description = Beschreibung, IsReserved = false, user_id = ID des Nutzers, Location = München, Contact = gregor@samsa.pl, Token = Token des Nutzers | ID = 1 Images = Liste von in Base64 formartierte Bilder, Title = Titel, Price = 29.99, Category = INFORMATIK, OffersDelivery = true, Description = Beschreibung, IsReserved = false, user_id = ID des Nutzers + 1, Location = München, Contact = gregor@samsa.pl, Token = Token des Nutzers |  |
|  | HTTP Status 201 | HTTP Status 401 |  |
|  |  |  |  |
|  | TC10 |  |  |
|  | Post Request mit existenten ID |  |  |
|  | ID = 1 Images = Liste von in Base64 formartierte Bilder, Title = Titel, Price = 29.99, Category = INFORMATIK, OffersDelivery = true, Description = Beschreibung, IsReserved = false, user_id = ID des Nutzers, Location = München, Contact = gregor@samsa.pl, Token = Token des Nutzers |  |  |
|  | HTTP Status 204 |  |  |
|  |  |  |  |
|  |  | TC11 |  |
|  |  | Patch Request mit nicht existierenden ID |  |
|  |  | ID = 2 user_id = ID des Nutzers Token = Token des Nutzers Title = PatchTitel |  |
|  |  | HTTP Status 404 |  |
|  |  |  |  |
|  |  | TC12 |  |
|  |  | Patch Request mit nicht ungültiger User ID |  |
|  |  | ID = 1 user_id = ID des Nutzers + 1 Token = Token des Nutzers Title = PatchTitel |  |
|  |  | HTTP Status 401 |  |
|  |  |  |  |
|  | TC13 |  |  |
|  | Patch Request mit existenten ID |  |  |
|  | ID = 1 user_id = ID des Nutzers Token = Token des Nutzers Title = PatchTitel |  |  |
|  | HTTP Status 204 |  |  |
|  |  |  |  |
|  | TC14 |  |  |
|  | Rückabe aller Kategorien |  |  |
|  | \- |  |  |
|  | HTTP Status 200 Liste aller Kategorien |  |  |

