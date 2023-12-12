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

## MVP

Das Minimum Viable Project besteht in diesem Fall aus der Möglichkeit, Anzeigen zu erstellen, zu bearbeiten und zu löschen. Außerdem muss eine (Freitext-)Suchfunktion implementiert werden, mit der potenzielle Käufer nach einem Buch suchen können.

Dieses MVP kann um folgende Funktionalitäten erweitert werden (festgelegt am [07.11.2023](https://gitlab.lrz.de/swe1_ws_2324/projects/project_14/-/wikis/Dokumentation-der-w%C3%B6chentlichen-Teamgespr%C3%A4che#anchor-07112023)):

* **Benutzerkonten**: Bessere Verwaltung und Übersicht der Anzeigen und Kontaktanfragen
  * _Bewerten von Benutzern_: Kann Betrug vorbeugen
  * _Chatfunktion_: Erleichtert Kommunikation
  * _Statistik über alle veröffentlichen Anzeigen_
* **Suchfunktion**:
  * _Standortbasierte Suche_
  * _Erweiterung um Kategorien_
  * _Möglichkeit, Artikel zu reservieren_
  * _Automatische Moderation der Anzeigen_
* **Benachrichtigungen**
* **Tutorial beim ersten Öffnen der App**

---

---

# Figma Design

https://www.figma.com/file/CnnrUW4qxvZRPAeWlvhY4w/App?type=design&node-id=0%3A1&mode=design&t=dmkWvecUC6NNNPJd-1

---

---

# CRUD-Funktionalität

Als Mindestanforderung ist die Implementierung der CRUD-Funktionalität in irgend einer Form gegeben. CRUD steht hierbei für:

* Create - Erstellen von Anzeigen durch den Benutzer
* Read - Aufrufen der Anzeigen durch andere Benutzer
* Update - Bearbeiten der Anzeige durch den Benutzer
* Delete - Löschen der Anzeige durch den Benutzer

Das Frontend soll diese Funktionalitäten auf dem Backend ausführen können und so dessen Datenbank bearbeiten können.

## Grobkonzept API

Zur Kommunikation zwischen Front- und Backend ist eine (Rest-)API notwendig. Diese ist folgendermaßen aufgebaut:

```plaintext
/listings:
MediaType für alle API Request bezüglich listings ist form-data, bei Request mit Bildern, multipart/form-data
- POST: Erstellt eine Anzeige: 
	POST-Mapping: / (Ersterstellung)
	Argumente: title, price, offersDelivery (boolean), category, description, isReserved (boolean), user_id, location, images (Liste), token
	Return: article-Objekt; Code 200
		Fehlermessage; Code 401 Unauthorized (falls nicht eingeloggt)
	
- PUT:
	PUT-Mapping: /{article_id} (edit)
	Argumente: title, price, offersDelivery (boolean), category, description, isReserved (boolean), user_id (nicht veränderbar), location, images, token (nicht veränderbar)
	Return: article-Objekt; Code 200
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found

- PATCH:
	PATCH-Mapping: /{article_id} (edit) (alle Parameter bis auf user_id & token sind optional)
	Argumente: title, price, offersDelivery (boolean), category, description, isReserved (boolean), user_id (nicht veränderbar), location, images, token (nicht veränderbar)
	Return: article-Objekt; Code 200
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found
	
- DELETE: 
	Mapping: /{article_id} (delete)
	Argumente: aktuelle Benutzer-ID, token
	Return: None; Code 200
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found
		
- GET: 
	GET-Mapping: / um alle Anzeigen zu erhalten
	Argumente: None
	Return: Liste aus Article-Objekten; Code 200
		
/listings/search: Suchfunktion
- GET: 
	GET-Mapping: /
	Argumente, alle optional: minPrice, maxPrice, category, offersDelivery, searchString (Freitextsuche), isReserved, location, user_id
	Return: Liste aus Article-Objekten; Code 200

/users: Benutzerfunktion
- GET: 
	GET-Mapping: /users/{user_id} (zum Anzeigen des eigenen Profils)
	Argumente: 
		Body: token (json Format)
		Request-Parameter: None
		
	Return: {id, username, profile_picture, liked_insertions}; Code 200
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found
			
	GET-Mapping: /users/{user_id}/public (zum Anzeigen eines fremden Profils innerhalb einer Anzeige)
	Argumente: None
	Return: {id, username, profile_picture}; Code 200
		Fehlermessage; Code 404 Not Found
	
- POST: 
	POST-Mapping: /users/create
	Argumente: 
		Request-Parameter: None
		Body: "username", "password"
	Return: {id, token}; Code 200
		Fehlermessage; Code 409 Conflict (wenn username schon vergeben)

	POST-Mapping: /login 
	Argumente: 
		Request-Parameter: None
		Body: "username", "password"
	Return: {id, token}; Code 200
		Fehlermessage; Code 401 Unauthorized

- PUT: 
    PUT-Mapping: /users/edit_likes/{user_id}
	Argumente: 
		Body: {token, List<int> id's_of_liked_articles}
	Return: None; Code 200
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found

	PUT-Mapping: /users/edit_auth/{user_id}
	Argumente: 
		Request-Parameter: None
		Body: "old_password", "new_password", "token"
	Return: {token} (neuer Token) ; Code 200 
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found
	
	PUT-Mapping: /users/edit_alias/{user_id}
	Argumente: 
		Request-Parameter: None
		Body: "new_alias", "token"
	Return: None; Code 200
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found
	
	
	PUT-Mapping: /users/edit_pic/{user_id}
	Argumente: 
		Request-Parameter: None
		Body: "token", "new_picture"
	Return: None; Code 200
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found
	
- DELETE:
	Mapping: /users/delete/{user_id}
	Argumente: 
		Request-Parameter: None
		Body: "token", "password"
	Return: None; Code 200
		Fehlermessage; Code 401 Unauthorized
		Fehlermessage; Code 404 Not Found
			

Chatfunktion: Implementationsmethode TBD: Entweder REST-API oder XMPP/Matrix
```

---

---

# UML

## Stateübergreifend

Es wird von diesem Datenmodell ausgegangen. Implementationen im Backend und im Frontend mögen sich unterscheiden, folgend dennoch diesen Grundzügen

![dom_nemodell](uploads/8719b8eb28b51488ce1423549352bcf5/dom_nemodell.png)

## Allgemeiner Aufbau

Grafik zum bearbeiten: https://go.gliffy.com/go/share/sqtj3cc974w86a8qws38

![grundaufbau](uploads/d0e42421e684493a1d551abc904c29d7/grundaufbau.png)

## Aktivitätsdiagramm

Grafik zum bearbeiten: https://go.gliffy.com/go/share/swfl5ccqbs8oobklxdtc

![aktivit_tsdiagramm](uploads/dc797ce5317c82103fb4608278c1241d/aktivit_tsdiagramm.png)

## Frontend

TODO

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

---

---

# Dokumentation der Tests

## Frontend

TODO

## Backend

**Äquivalenzklassen und Grenzfalltests für die Benutzerfunktion:**

![Äquivalenzklassen_und_Tests_Benutzer](uploads/2d809571a17e7710daaa606ecd246dc3/%C3%84quivalenzklassen_und_Tests_Benutzer.png)