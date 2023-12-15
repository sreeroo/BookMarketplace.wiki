# Dokumentation der Api

Table of Contents

[[_TOC_]]

## [Benutzerfunktion](#\_benutzerfunktion)

### [Benutzerinformationen anzeigen](#userinfo)

Es gibt zwei Möglichkeiten, um Informationen eines Benutzers zu erhalten:

* public: Profilbild, Username, ID und total_listings werden gesendet
* private: Zusätzlich wird die Liste der von einem Benutzer geliketen Listings mitgeschickt

#### [Response codes](#\_response_codes)

* 200 OK
* 401 Unauthorized: Token ist falsch
* 404 Not Found: Benutzer-ID wurde nicht gefunden

#### [Request structure](#\_request_structure)

`GET /users/+{Benutzer-ID}+`

##### [public](#\_public)

```plaintext
GET /users/7/public HTTP/1.1
Accept: application/json
Host: localhost:8080
```

##### [private](#\_private)

```plaintext
GET /users/10 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 64
Host: localhost:8080

{
  "token" : "LbA-gqaLvsIaOPmR_5JhV8ZMRHbcvCLMA4a29hfo7Fc="
}
```

#### [Example response](#\_example_response)

##### [public](#\_public_2)

```plaintext
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 124

{
  "profile_picture" : "",
  "id" : "10",
  "liked_listings" : "[]",
  "username" : "Tom",
  "total_listings" : "0"
}
```

##### [private](#\_private_2)

```plaintext
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 95

{
  "profile_picture" : "",
  "id" : "7",
  "username" : "Tom",
  "total_listings" : "0"
}
```

#### [CURL request](#\_curl_request)

##### [public](#\_public_3)

```plaintext
$ curl 'http://localhost:8080/users/10' -i -X GET \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "token" : "LbA-gqaLvsIaOPmR_5JhV8ZMRHbcvCLMA4a29hfo7Fc="
}'
```

##### [private](#\_private_3)

```plaintext
$ curl 'http://localhost:8080/users/7/public' -i -X GET \
    -H 'Accept: application/json'
```

### [Login](#login)

Der Login erfolgt über eine `POST`-Request.

#### [Response codes](#\_response_codes_2)

* 200 OK
* 401 Unauthorized: Token ist falsch
* 404 Not Found: Benutzer-ID wurde nicht gefunden

#### [Request structure](#\_request_structure_2)

```plaintext
POST /login HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 53
Host: localhost:8080

{
  "username" : "Tom",
  "password" : "test123"
}
```

#### [Example response](#\_example_response_2)

```plaintext
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 79

{
  "id" : "6",
  "token" : "5dziVoMd21jXRFYUJnGuerR65VQGgM6hpHeTps-8voA="
}
```

#### [CURL request](#\_curl_request_2)

```plaintext
$ curl 'http://localhost:8080/login' -i -X POST \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "username" : "Tom",
  "password" : "test123"
}'
```

### [Neuen Benutzer anlegen](#newUser)

Ein neuer Benutzer wird über eine `POST`-Request erstellt.

#### [Response codes](#\_response_codes_3)

* 201 Created
* 409 Conflict: Benutzername existiert bereits

#### [Request structure](#\_request_structure_3)

```plaintext
POST /users/create HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 53
Host: localhost:8080

{
  "username" : "Bob",
  "password" : "test123"
}
```

#### [Example response](#\_example_response_3)

```plaintext
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 80

{
  "id" : "13",
  "token" : "-nqlO7BxKnh2UtWm2ipjyAyvXG0llaUOQHECNhrhRis="
}
```

#### [CURL request](#\_curl_request_3)

```plaintext
$ curl 'http://localhost:8080/users/create' -i -X POST \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "username" : "Bob",
  "password" : "test123"
}'
```

### [Benutzer löschen](#deleteUser)

#### [Response codes](#\_response_codes_4)

* 204 No Content
* 401 Unauthorized: Token und/oder Passwort ist falsch
* 404 Not Found: Benutzer-ID wurde nicht gefunden

#### [Request structure](#\_request_structure_4)

`DELETE /users/{Benutzer-ID}`

```plaintext
DELETE /users/delete/16 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 91
Host: localhost:8080

{
  "password" : "test123",
  "token" : "VN-XYxXIlGkK5sg-TOWgQwpWTLHRQmQjT_VLRt0RZBE="
}
```

#### [Example response](#\_example_response_4)

```plaintext
HTTP/1.1 204 No Content
```

#### [CURL request](#\_curl_request_4)

```plaintext
$ curl 'http://localhost:8080/users/delete/16' -i -X DELETE \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "password" : "test123",
  "token" : "VN-XYxXIlGkK5sg-TOWgQwpWTLHRQmQjT_VLRt0RZBE="
}'
```

### [Passwort ändern](#user-editAuth)

#### [Response codes](#\_response_codes_5)

* 200 OK
* 401 Unauthorized: Token und/oder Passwort ist falsch
* 404 Not Found: Benutzer-ID wurde nicht gefunden

#### [Request structure](#\_request_structure_5)

`PATCH /users/edit_auth/{Benutzer-ID}`

```plaintext
PATCH /users/edit_auth/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 129
Host: localhost:8080

{
  "old_password" : "test123",
  "new_password" : "newTest123",
  "token" : "YnHDIpUsjBeO5rsCp2FJRxG0XkB-3mVfKBXNtt1FDUE="
}
```

#### [Example response](#\_example_response_5)

```plaintext
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 64

{
  "token" : "nQ2I_HfDQheBHNoW4lGjgTRZJQ4ySbdMZU0PJIb9BdI="
}
```

#### [CURL request](#\_curl_request_5)

```plaintext
$ curl 'http://localhost:8080/users/edit_auth/1' -i -X PATCH \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "old_password" : "test123",
  "new_password" : "newTest123",
  "token" : "YnHDIpUsjBeO5rsCp2FJRxG0XkB-3mVfKBXNtt1FDUE="
}'
```

### [Benutzernamen ändern](#user-editalias)

#### [Response codes](#\_response_codes_6)

* 204 No Content
* 401 Unauthorized: Token und/oder Passwort ist falsch
* 404 Not Found: Benutzer-ID wurde nicht gefunden

#### [Request structure](#\_request_structure_6)

`PATCH /users/edit_alias/{Benutzer-ID}`

```plaintext
PATCH /users/edit_alias/4 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 91
Host: localhost:8080

{
  "new_alias" : "NewTom",
  "token" : "NVUxFeLeHZYMyPxQz2iLTEPz8NdNwVqPIAL8nZTiw1k="
}
```

#### [Example response](#\_example_response_6)

```plaintext
HTTP/1.1 204 No Content
```

#### [CURL request](#\_curl_request_6)

```plaintext
$ curl 'http://localhost:8080/users/edit_alias/4' -i -X PATCH \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "new_alias" : "NewTom",
  "token" : "NVUxFeLeHZYMyPxQz2iLTEPz8NdNwVqPIAL8nZTiw1k="
}'
```

### [Profilbild ändern](#user-editpic)

#### [Response codes](#\_response_codes_7)

* 204 No Content
* 401 Unauthorized: Token und/oder Passwort ist falsch
* 404 Not Found: Benutzer-ID wurde nicht gefunden

#### [Request structure](#\_request_structure_7)

`PATCH /users/edit_pic/{Benutzer-ID}`

```plaintext
PATCH /users/edit_pic/12 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 110
Host: localhost:8080

{
  "new_picture" : "newProfilePicBaseString",
  "token" : "CtQBF_7gp2stU9QjCTu8CRtxoIkuad3Cn1ahKadbgmk="
}
```

#### [Example response](#\_example_response_7)

```plaintext
HTTP/1.1 204 No Content
```

#### [CURL request](#\_curl_request_7)

```plaintext
$ curl 'http://localhost:8080/users/edit_pic/12' -i -X PATCH \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "new_picture" : "newProfilePicBaseString",
  "token" : "CtQBF_7gp2stU9QjCTu8CRtxoIkuad3Cn1ahKadbgmk="
}'
```

### [Favoritenliste ändern](#user-editlikes)

#### [Response codes](#\_response_codes_8)

* 204 No Content
* 401 Unauthorized: Token und/oder Passwort ist falsch
* 404 Not Found: Benutzer-ID wurde nicht gefunden

#### [Request structure](#\_request_structure_8)

`PATCH /users/edit_likes/{Benutzer-ID}`

```plaintext
PATCH /users/edit_likes/5 HTTP/1.1
Content-Type: application/json
Accept: application/json
Content-Length: 100
Host: localhost:8080

{
  "liked_listings" : "[2, 3, 24]",
  "token" : "HlZbhNG375sHYweLi-kRdyin1mf4eB8OlYQ03Snie_Y="
}
```

#### [Example response](#\_example_response_8)

```plaintext
HTTP/1.1 204 No Content
```

#### [CURL request](#\_curl_request_8)

```plaintext
$ curl 'http://localhost:8080/users/edit_likes/5' -i -X PATCH \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -d '{
  "liked_listings" : "[2, 3, 24]",
  "token" : "HlZbhNG375sHYweLi-kRdyin1mf4eB8OlYQ03Snie_Y="
}'
```

## [Anzeigenfunktion](#\_anzeigenfunktion)

### [Neue Anzeige erstellen](#listing-create)

Zum Erstellen einer neuen Anzeige wird die `POST`-Methode verwendet.

Will man mit `PUT` auf eine Anzeige zugreifen, die noch nicht existiert, erstellt `PUT` eine neue Anzeige mit der angegebenen ID.

#### [Response codes](#\_response_codes_9)

* 201 Created
* 204 No Content: Bei `PUT` wenn Anzeige-ID bereits existiert
* 401 Unauthorized: User existiert nicht oder Token und/oder Passwort ist falsch

#### [Request structure](#\_request_structure_9)

`POST /listings` oder `PUT /listings/+{listing-id}+`

##### [POST](#\_post)

```plaintext
POST /listings HTTP/1.1
Content-Type: multipart/form-data; boundary=6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Host: localhost:8080

--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=images

)]
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm--
```

##### [PUT](#\_put)

```plaintext
PUT /listings/2 HTTP/1.1
Content-Type: multipart/form-data; boundary=6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Host: localhost:8080

--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm
Content-Disposition: form-data; name=images

)]
--6o2knFse3p53ty9dmcQvWAIx1zInP11uCfbm--
```

#### [Example response](#\_example_response_9)

##### [POST](#\_post_2)

```plaintext
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 279

{
  "id" : 1,
  "title" : "Titel",
  "price" : 29.99,
  "category" : "INFORMATIK",
  "offersDelivery" : true,
  "description" : "Beschreibung",
  "userID" : 1,
  "location" : "München",
  "contact" : "gregor@samsa.pl",
  "images" : [ "Bild" ],
  "reserved" : false
}
```

##### [PUT](#\_put_2)

```plaintext
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 286

{
  "id" : 2,
  "title" : "UpdatedTitle",
  "price" : 29.99,
  "category" : "INFORMATIK",
  "offersDelivery" : true,
  "description" : "Beschreibung",
  "userID" : 1,
  "location" : "München",
  "contact" : "gregor@samsa.pl",
  "images" : [ "Bild" ],
  "reserved" : false
}
```

#### [CURL request](#\_curl_request_9)

##### [POST](#\_post_3)

```plaintext
$ curl 'http://localhost:8080/listings' -i -X POST \
    -H 'Content-Type: multipart/form-data' \
    -F 'images=)]'
```

##### [POST](#\_post_4)

```plaintext
$ curl 'http://localhost:8080/listings/2' -i -X PUT \
    -H 'Content-Type: multipart/form-data' \
    -F 'images=)]'
```

### [Suchfunktion](#suchfunktion)

Anzeigen können mithilfe dieser Funktion gefiltert bzw. es kann nach einer gesucht werden.

Das kann mit mehreren Parametern getan werden:

* minPrice
* maxPrice
* category
* offersDelivery
* searchString
* isReserved
* location
* user_id

Geantwortet wird mit einer Liste aus Anzeigen.

#### [Response codes](#\_response_codes_10)

* 200 OK

#### [Request structure](#\_request_structure_10)

`GET /listings/search?+{queries}+`

```plaintext
GET /listings/search?location=M%C3%BCnchen&searchString=Beschreibung HTTP/1.1
Accept: application/json
Host: localhost:8080
```

#### [Example response](#\_example_response_10)

```plaintext
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 283

[ {
  "id" : 1,
  "title" : "Titel",
  "price" : 29.99,
  "category" : "INFORMATIK",
  "offersDelivery" : true,
  "description" : "Beschreibung",
  "userID" : 1,
  "location" : "München",
  "contact" : "gregor@samsa.pl",
  "images" : [ "Bild" ],
  "reserved" : false
} ]
```

#### [CURL request](#\_curl_request_10)

```plaintext
$ curl 'http://localhost:8080/listings/search?location=M%C3%BCnchen&searchString=Beschreibung' -i -X GET \
    -H 'Accept: application/json'
```

### [Anzeige bearbeiten](#editlisting)

Anzeigen können entweder mit `PUT` oder mit `PATCH` verändert werden.

Wird `PUT` verwendet, so müssen die gesamten Daten einer Anzeige mitgeschickt werden.

Wird `PATCH` verwendet, kann auch nur ein einziger Parameter gesendet werden.

Für `PUT` wird die selbe Syntax verwendet wie oben unter "Anzeige bearbeiten".

#### [Response codes](#\_response_codes_11)

* 201 Created: Bei `PUT` wenn Anzeige-ID noch nicht existiert
* 204 No Content
* 401 Unauthorized: Token und/oder Passwort ist falsch
* 404 Not Found: Anzeige wurde nicht gefunden

#### [Request structure](#\_request_structure_11)

`PATCH /listings/+{listing_id}+`

```plaintext
PATCH /listings/1 HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Host: localhost:8080
Content-Length: 79

user_id=1&token=Fxb9JoPwo9RA7iq7YuVmJwnJgXlDR_Iqau4tThN6EPA%3D&title=PatchTitel
```

#### [Example response](#\_example_response_11)

```plaintext
HTTP/1.1 204 No Content
```

#### [CURL request](#\_curl_request_11)

```plaintext
$ curl 'http://localhost:8080/listings/1' -i -X PATCH \
    -d 'user_id=1&token=Fxb9JoPwo9RA7iq7YuVmJwnJgXlDR_Iqau4tThN6EPA%3D&title=PatchTitel'
```

`GET /listings/search?+{queries}+`

```plaintext
GET /listings/search?location=M%C3%BCnchen&searchString=Beschreibung HTTP/1.1
Accept: application/json
Host: localhost:8080
```

#### [Example response](#\_example_response_12)

```plaintext
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 283

[ {
  "id" : 1,
  "title" : "Titel",
  "price" : 29.99,
  "category" : "INFORMATIK",
  "offersDelivery" : true,
  "description" : "Beschreibung",
  "userID" : 1,
  "location" : "München",
  "contact" : "gregor@samsa.pl",
  "images" : [ "Bild" ],
  "reserved" : false
} ]
```

#### [CURL request](#\_curl_request_12)

```plaintext
$ curl 'http://localhost:8080/listings/search?location=M%C3%BCnchen&searchString=Beschreibung' -i -X GET \
    -H 'Accept: application/json'
```

### [Kategorien](#category)

Funktion wird verwendet zum Auflisten aller im Backend verfügbaren Kategorien, in die eine Anzeige sortiert werden kann.

#### [Response codes](#\_response_codes_12)

* 200 OK

#### [Request structure](#\_request_structure_12)

`GET /categories`

```plaintext
GET /categories HTTP/1.1
Host: localhost:8080
```

#### [Example response](#\_example_response_13)

```plaintext
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 32

[ "INFORMATIK", "MASCHINENBAU" ]
```

#### [CURL request](#\_curl_request_13)

```plaintext
$ curl 'http://localhost:8080/categories' -i -X GET
```

### [Alle Anzeigen auflisten](#alleAnzeigen)

Gibt Liste aller im Backend verfügbaren Anzeigen zurück.

#### [Response codes](#\_response_codes_13)

* 200 OK

#### [Request structure](#\_request_structure_13)

`GET /listings`

```plaintext
GET /listings HTTP/1.1
Accept: application/json
Host: localhost:8080
```

#### [Example response](#\_example_response_14)

```plaintext
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 283

[ {
  "id" : 1,
  "title" : "Titel",
  "price" : 29.99,
  "category" : "INFORMATIK",
  "offersDelivery" : true,
  "description" : "Beschreibung",
  "userID" : 1,
  "location" : "München",
  "contact" : "gregor@samsa.pl",
  "images" : [ "Bild" ],
  "reserved" : false
} ]
```

#### [CURL request](#\_curl_request_14)

```plaintext
$ curl 'http://localhost:8080/listings' -i -X GET \
    -H 'Accept: application/json'
```

### [Anzeige löschen](#delete-listing)

#### [Response codes](#\_response_codes_14)

* 204 No Content
* 401 Unauthorized: Token und/oder Passwort ist falsch
* 404 Not Found: Anzeige wurde nicht gefunden

#### [Request structure](#\_request_structure_14)

`DELETE /listings/+{listing_id}+`

```plaintext
DELETE /listings/1 HTTP/1.1
Content-Type: application/x-www-form-urlencoded
Host: localhost:8080
Content-Length: 62

user_id=1&token=IuRjv54SkaQS_0Uq57nTAwOzSJxKamJwORaDVvxT4jw%3D
```

#### [Example response](#\_example_response_15)

```plaintext
HTTP/1.1 204 No Content
```

#### [CURL request](#\_curl_request_15)

```plaintext
$ curl 'http://localhost:8080/listings/1' -i -X DELETE \
    -d 'user_id=1&token=IuRjv54SkaQS_0Uq57nTAwOzSJxKamJwORaDVvxT4jw%3D'
```