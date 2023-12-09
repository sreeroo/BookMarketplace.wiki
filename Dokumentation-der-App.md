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

# RESTful Notes API Guide

**Version:** 0.0.1-SNAPSHOT\
**Last updated:** 2023-12-09 12:29:39 +0100

## Table of Contents

- [Benutzerfunktion](#benutzerfunktion)
  - [Benutzerinformationen anzeigen](#benutzerinformationen-anzeigen)
- [Login](#login)
- [Neuen Benutzer anlegen](#neuen-benutzer-anlegen)
- [Benutzer löschen](#benutzer-l%C3%B6schen)
- [Accessing the crud PUT](#accessing-the-crud-put)

## Benutzerfunktion

### Benutzerinformationen anzeigen

Es gibt zwei Möglichkeiten, um Informationen eines Benutzers zu erhalten:

- `public`: Profilbild, Username und Id werden gesendet
- `private`: Zusätzlich wird die Liste der von einem Benutzer geliketen Listings mitgeschickt

#### Response codes

- `200 OK`
- `401 Unauthorized`: Token ist falsch
- `404 Not Found`: Benutzer-ID wurde nicht gefunden

#### Request structure

- **public**

```http
GET /users/5/public HTTP/1.1
Accept: application/json
Host: localhost:8080
```

- **private**

```http
GET /users/8 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 44
Host: localhost:8080

wDi6qH6dZ1XPzy6uqUIrA8ULSKoLcVgZ9yhK0XIO8eY=
```

#### Example response

- **public**

```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 96

{
  "profile_picture": "",
  "id": "8",
  "liked_listings": "[]",
  "username": "Tom"
}
```

- **private**

```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 68

{
  "profile_picture": "",
  "id": "5",
  "username": "Tom"
}
```

#### CURL request

- **public**

```bash
curl 'http://localhost:8080/users/8' -i -X GET \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d 'wDi6qH6dZ1XPzy6uqUIrA8ULSKoLcVgZ9yhK0XIO8eY='
```

- **private**

```bash
curl 'http://localhost:8080/users/5/public' -i -X GET \
    -H 'Accept: application/json'
```

## Login

Der Login erfolgt über eine POST-Request.

#### Response codes

- `200 OK`
- `401 Unauthorized`: Token ist falsch
- `404 Not Found`: Benutzer-ID wurde nicht gefunden

#### Request structure

```http
POST /login HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 53
Host: localhost:8080

{
  "username": "Tom",
  "password": "test123"
}
```

#### Example response

```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 79

{
  "id": "4",
  "token": "FEhx58FrDk4PrmtDofvLEyqOYnttBX1W6yNyOW8MLic="
}
```

#### CURL request

```bash
curl 'http://localhost:8080/login' -i -X POST \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "username": "Tom",
  "password": "test123"
}'
```

## Neuen Benutzer anlegen

Ein neuer Benutzer wird über eine POST-Request erstellt.

#### Response codes

- `200 OK`
- `409 Conflict`: Benutzername existiert bereits

#### Request structure

```http
POST /users/create HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 53
Host: localhost:8080

{
  "username": "Bob",
  "password": "test123"
}
```

#### Example response

```json
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 80

{
  "id": "11",
  "token": "P4boeIVdZO3_ED5GOyhmjhcHyLxyZQoeQayoVEwDZ-E="
}
```

#### CURL request

```bash
curl 'http://localhost:8080/users/create' -i -X POST \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "username": "Bob",
  "password": "test123"
}'
```

## Benutzer löschen

#### Response codes

- `200 OK`
- `401 Unauthorized`: Token und/oder Passwort ist falsch
- `404 Not Found`: Benutzer-ID wurde nicht gefunden

#### Request structure

```http
DELETE /users/delete/14 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 91
Host: localhost:8080

{
  "password": "test123",
  "token": "eu2GYoVeVazyKj9AdEgB_9cKeYOp4ooJ566e4VN73bU="
}
```

#### Example response

```json
HTTP/1.1 200 OK
```

#### CURL request

```bash
curl 'http://localhost:8080/users/delete/14' -i -X DELETE \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "password": "test123",
  "token": "eu2GYoVeVazyKj9AdEgB_9cKeYOp4ooJ566e4VN73bU="
}'
```

## Accessing the crud PUT

**Request structure**

```plaintext
(Unresolved directive: includes from the original text are not supported here)
```

**Example response**

```plaintext
(Unresolved directive: includes from the original text are not supported here)
```

**CURL request**

```plaintext
(Unresolved directive: includes from the original text are not supported here)
```

Zur Kommunikation zwischen Front- und Backend ist eine API notwendig. Diese ist folgendermaßen aufgebaut:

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

![dom_nemodell](uploads/92618dc7563d593b2482cbd2653ebc61/dom_nemodell.png)

## Allgemeiner Aufbau

Allgemeiner Grundaufbau: https://go.gliffy.com/go/share/sqtj3cc974w86a8qws38

![grundaufbau](uploads/01a5decaf0cf45d0008c8fa995b2ccd7/grundaufbau.jpg)

## Aktivitätsdiagramm

Grafik zum bearbeiten: https://go.gliffy.com/go/share/swfl5ccqbs8oobklxdtc

![aktivit_tsdiagramm](uploads/9582a0bd34c6b6c2c14564e57ddaadff/aktivit_tsdiagramm.jpg)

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