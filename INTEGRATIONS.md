# Panga harukontori API liideste dokumentatsioon

## 1. Eesmärk

See dokument kirjeldab panga harukontori API liidestusi teiste süsteemidega.
Rakendus võimaldab registreerida kasutajaid, luua pangakontosid, teha pangasiseseid ja pankadevahelisi ülekandeid ning suhelda Keskpanga API-ga.

Rakendus on loodud Java Spring Bootiga ning kasutab PostgreSQL andmebaasi.
API endpointe saab testida Swagger UI kaudu.

---

## 2. Liidestatud süsteemid

Harukontori API suhtleb järgmiste süsteemidega:

| Süsteem              | Kirjeldus                                                                                                |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| API klient           | Kasutajarakendus, Postman, curl või Swagger UI, mille kaudu tehakse päringuid harukontori API vastu.     |
| Harukontori API      | Minu loodud Spring Boot REST API, mis töötleb kasutajaid, kontosid ja ülekandeid.                        |
| PostgreSQL andmebaas | Rakenduse andmebaas, kus hoitakse kasutajaid, pangakontosid ja ülekandeid.                               |
| Keskpanga API        | Väline API, mille kaudu pank registreeritakse, saadetakse heartbeate ja küsitakse teiste pankade infot. |
| Teised harukontorid  | Teiste õpilaste või süsteemide loodud pangad, kellega tehakse pankadevahelisi ülekandeid.                |
| Swagger UI           | Veebipõhine API dokumentatsiooni ja testimise liides.                                                    |

---

## 3. Integratsioonipunktid

### 3.1 Kasutajate ja kontode endpointid

| Endpoint                    | Meetod | Eesmärk                          | Autentimine                |
| --------------------------- | -----: | -------------------------------- | -------------------------- |
| `/users`                    |   POST | Uue kasutaja registreerimine     | Puudub või avalik endpoint |
| `/users`                    |    GET | Kasutajate nimekirja küsimine    | Bearer token               |
| `/users/{userId}`           |    GET | Ühe kasutaja andmete küsimine    | Bearer token               |
| `/users/{userId}/accounts`  |   POST | Kasutajale pangakonto loomine    | Bearer token               |
| `/accounts/{accountNumber}` |    GET | Konto andmete või saldo küsimine | Bearer token               |

Kasutaja registreerimisel luuakse kasutaja kirje andmebaasi.
Konto loomisel seotakse konto konkreetse kasutajaga ning kontonumber genereeritakse harukontori panga prefiksiga.

---

### 3.2 Ülekannete endpoint’id

| Endpoint                  | Meetod | Eesmärk                                                | Autentimine                     |
| ------------------------- | -----: | ------------------------------------------------------ | ------------------------------- |
| `/transfers/internal`     |   POST | Pangasisese ülekande tegemine sama panga kontode vahel | Bearer token                    |
| `/transfers/external`     |   POST | Pankadevahelise ülekande alustamine teise panka        | Bearer token                    |
| `/transfers/incoming`     |   POST | Teisest pangast saabuva ülekande vastuvõtmine          | JWT ES256 või panga autentimine |
| `/transfers/{transferId}` |    GET | Ülekande staatuse küsimine                             | Bearer token                    |

Pangasisese ülekande puhul kontrollib rakendus kas lähtekontol on piisavalt raha ja kas mõlemad kontod kuuluvad samasse panka.
Kui kontrollid õnnestuvad vähendatakse lähtekonto saldot ja suurendatakse sihtkonto saldot.

Pankadevahelise ülekande puhul tuvastatakse sihtkonto prefiksi põhjal, millisesse panka raha liigub.
Seejärel suheldakse Keskpanga või teise harukontori API-ga.

---

### 3.3 Keskpanga API endpoint’id

| Integratsioon                    | Meetod | Eesmärk                                                                |
| -------------------------------- | -----: | ---------------------------------------------------------------------- |
| Panga registreerimine Keskpangas |   POST | Harukontori registreerimine Keskpanga süsteemis                        |
| Heartbeat Keskpangale            |   POST | Keskpangale teada andmine, et harukontor töötab                        |
| Pankade nimekirja küsimine       |    GET | Teiste registreeritud pankade andmete küsimine                         |
| Valuutakursside küsimine         |    GET | Valuutakursside küsimine, kui ülekanded kasutavad erinevaid valuutasid |

Keskpanga API-ga suhtlemine toimub REST API kaudu.
Päringud ja vastused edastatakse JSON kujul.

---

### 3.4 Swagger UI

| Endpoint                 | Eesmärk                                      |
| ------------------------ | -------------------------------------------- |
| `/swagger-ui/index.html` | Swagger UI avamine brauseris                 |
| `/v3/api-docs`           | OpenAPI dokumentatsiooni JSON kujul kuvamine |

Swagger UI kaudu saab testida kõiki rakenduse endpointe.
Kaitstud endpointide testimisel tuleb lisada autoriseerimise päisesse Bearer token.

---

## 4. Integratsioonimeetodid

Rakenduses kasutatakse järgmisi integratsioonimeetodeid:

| Meetod             | Kirjeldus                                                                                               |
| ------------------ | ------------------------------------------------------------------------------------------------------- |
| REST API           | Süsteemid suhtlevad HTTP päringute kaudu.                                                               |
| JSON               | Päringu ja vastuse andmed edastatakse JSON formaadis.                                                   |
| HTTP meetodid      | Kasutatakse peamiselt GET ja POST meetodeid. Vajadusel saab kasutada ka PUT, PATCH ja DELETE meetodeid. |
| Bearer token       | API kliendi autentimiseks kasutatakse `Authorization` päist.                                            |
| JWT ES256          | Pankadevaheliste ülekannete allkirjastamiseks kasutatakse JWT allkirja.                                 |
| Swagger UI         | API dokumentatsiooni vaatamiseks ja endpoint’ide testimiseks.                                           |
| PostgreSQL ühendus | Spring Data JPA ja Hibernate suhtlevad andmebaasiga JDBC ühenduse kaudu.                                |
| Heartbeat          | Harukontor saadab Keskpangale perioodiliselt teate, et teenus on aktiivne.                              |

Näide Bearer tokeniga päringust:

```http
Authorization: Bearer <api_key_or_token>
Content-Type: application/json
```

Näide JSON päringust pangasisese ülekande jaoks:

```json
{
  "fromAccount": "KEN00000001",
  "toAccount": "KEN00000002",
  "amount": 100.00,
  "currency": "EUR",
  "description": "Testülekanne"
}
```

---

## 5. Turvalisuse reeglid

### 5.1 Bearer tokeni kasutamine

Bearer tokenit kasutatakse kaitstud endpointide puhul.
Token tuleb lisada HTTP päisesse:

```http
Authorization: Bearer <token>
```

Bearer tokenit kasutatakse näiteks järgmistes tegevustes:

* kasutaja andmete küsimine;
* konto loomine;
* konto saldo küsimine;
* pangasisese ülekande tegemine;
* pankadevahelise ülekande alustamine;
* ülekande staatuse küsimine.

Avalikuks endpointiks võib jääda näiteks kasutaja registreerimine, sest uut kasutajat ei saa enne registreerimist autentida.

---

### 5.2 Kasutaja kontoga seotud endpointide kaitsmine

Kasutaja kontoga seotud endpointid peavad olema kaitstud, sest need sisaldavad rahalisi andmeid ja isikuandmeid.

Rakendus peab kontrollima:

* kas päringus on korrektne Bearer token;
* kas kasutaja või API klient tohib küsitud toimingut teha;
* kas konto on olemas;
* kas konto kuulub õigele kasutajale;
* kas ülekande tegemiseks on kontol piisav saldo;
* kas valuuta sobib ülekande tingimustega.

Kui kontroll ebaõnnestub, ei tohi toimingut lõpuni teha.

---

### 5.3 Pankadevaheliste ülekannete allkirjastamine

Pankadevaheliste ülekannete puhul on oluline tõendada, et päring pärineb õigelt pangalt ja seda ei ole muudetud.

Selleks kasutatakse JWT ES256 allkirjastamist:

1. Harukontori API koostab ülekande andmetest JWT.
2. JWT allkirjastatakse panga privaatvõtmega.
3. Teine harukontor või Keskpank saab allkirja kontrollida panga avaliku võtmega.
4. Kui allkiri ei kehti, lükatakse päring tagasi.

JWT sisse ei tohiks panna liigseid isikuandmeid.
Allkirjastada tuleb ainult ülekande kontrollimiseks vajalik info, näiteks:

* ülekande ID;
* lähtepanga tunnus;
* sihtpanga tunnus;
* lähtekonto;
* sihtkonto;
* summa;
* valuuta;
* ajatempel.

---

### 5.4 Privaatvõtme hoidmine

Privaatvõtit ei tohi hoida avalikus GitHubi repositooriumis.

Arenduskeskkonnas võib privaatvõti olla lokaalses konfiguratsioonis, mida ei lisata GitHubi. Selleks tuleb kasutada näiteks:

* `.env` faili;
* keskkonnamuutujaid;
* `application-local.properties` faili;
* serveri turvalist konfiguratsiooni.

Failid, mis sisaldavad võtmeid või paroole, peavad olema lisatud `.gitignore` faili.

---

### 5.5 Andmed, mida ei tohi logida

Logidesse ei tohi kirjutada tundlikke andmeid.

Logida ei tohiks:

* Bearer tokeneid;
* API võtmeid;
* privaatvõtit;
* paroole;
* täielikke isikukoode, kui neid kasutatakse;
* täielikke pangakonto andmeid koos kasutaja isikuandmetega;
* JWT täielikku sisu;
* andmebaasi parooli.

Lubatud on logida tehnilist infot, näiteks:

* päringu aeg;
* endpoint;
* HTTP staatuskood;
* ülekande ID;
* vea üldine kirjeldus;
* sihtpanga tunnus.

---

### 5.6 Topeltülekannete vältimine

Topeltülekannete vältimiseks peab igal ülekandel olema unikaalne identifikaator.

Rakendus peab kontrollima:

* kas sama `transferId` või `externalTransferId` on juba töödeldud;
* kas sama ülekannet ei töödelda mitu korda;
* kas ülekande staatus on `PENDING`, `COMPLETED` või `FAILED`;
* kas ebaõnnestunud ülekannet ei märgita ekslikult õnnestunuks.

Kui sama ülekande päring tuleb teist korda, peab süsteem tagastama olemasoleva ülekande staatuse või keelduma korduvast töötlemisest.

---

### 5.7 HTTP staatuskoodid

Rakendus kasutab vigade ja õnnestumiste kirjeldamiseks HTTP staatuskoode.

|               Staatuskood | Tähendus                             | Kasutus                                       |
| ------------------------: | ------------------------------------ | --------------------------------------------- |
|                    200 OK | Päring õnnestus                      | Andmete küsimine või edukas toiming           |
|               201 Created | Ressurss loodi                       | Kasutaja või konto loomine                    |
|           400 Bad Request | Vigane päring                        | Puuduvad või valed väljad                     |
|          401 Unauthorized | Autentimine puudub või token on vale | Bearer token puudub või ei kehti              |
|             403 Forbidden | Õigused puuduvad                     | Kasutaja ei tohi antud toimingut teha         |
|             404 Not Found | Ressurssi ei leitud                  | Kasutajat, kontot või ülekannet ei ole olemas |
|              409 Conflict | Konflikt                             | Topeltülekanne või juba olemasolev ressurss   |
|  422 Unprocessable Entity | Ärireegli viga                       | Ebapiisav saldo või vale valuuta              |
| 500 Internal Server Error | Serveri viga                         | Ootamatu tehniline viga                       |
|   503 Service Unavailable | Väline teenus pole saadaval          | Keskpank või teine harukontor ei vasta        |

---

## 6. Liideste ülevaatlik tabel

| Liides                      | Teine süsteem            | Meetod    | Autentimine                          | Eesmärk                                          |
| --------------------------- | ------------------------ | --------- | ------------------------------------ | ------------------------------------------------ |
| `/users`                    | API klient               | REST/JSON | Puudub või Bearer token              | Kasutaja registreerimine või kasutajate küsimine |
| `/users/{userId}/accounts`  | API klient               | REST/JSON | Bearer token                         | Pangakonto loomine kasutajale                    |
| `/accounts/{accountNumber}` | API klient               | REST/JSON | Bearer token                         | Konto andmete ja saldo küsimine                  |
| `/transfers/internal`       | API klient               | REST/JSON | Bearer token                         | Pangasisese ülekande tegemine                    |
| `/transfers/external`       | API klient ja teine pank | REST/JSON | Bearer token + JWT ES256             | Pankadevahelise ülekande alustamine              |
| `/transfers/incoming`       | Teine harukontor         | REST/JSON | JWT ES256                            | Laekumise vastuvõtmine teisest pangast           |
| Keskpanga registreerimine   | Keskpanga API            | REST/JSON | API võti või token                   | Harukontori registreerimine Keskpangas           |
| Keskpanga heartbeat         | Keskpanga API            | REST/JSON | API võti või token                   | Panga aktiivsuse kinnitamine                     |
| Pankade nimekirja küsimine  | Keskpanga API            | REST/JSON | API võti või token                   | Teiste pankade andmete küsimine                  |
| Valuutakursside küsimine    | Keskpanga API            | REST/JSON | API võti või token                   | Valuutakursside küsimine                         |
| `/swagger-ui/index.html`    | Swagger UI               | OpenAPI   | Bearer token kaitstud endpoint’idele | API testimine ja dokumentatsiooni vaatamine      |
| PostgreSQL ühendus          | Andmebaas                | JDBC/JPA  | Andmebaasi kasutajanimi ja parool    | Kasutajate, kontode ja ülekannete salvestamine   |

---

## 7. Liikumise skeem

```text
API klient / Swagger UI / Postman
        |
        | REST + JSON
        | Bearer token
        v
Harukontori API
        |
        | Spring Data JPA / Hibernate
        v
PostgreSQL andmebaas

Harukontori API
        |
        | REST + JSON
        | API võti või token
        v
Keskpanga API

Harukontori API
        |
        | REST + JSON
        | JWT ES256 allkiri
        v
Teise harukontori API
```

---

## 8. Kokkuvõte

Panga harukontori API kasutab REST arhitektuuri ja JSON andmevahetust.
API klient suhtleb rakendusega HTTP päringute kaudu ning kaitstud endpointid kasutavad Bearer token autentimist.

Rakendus salvestab kasutajad, kontod ja ülekanded PostgreSQL andmebaasi.
Keskpanga API-ga suhtlemist kasutatakse panga registreerimiseks, heartbeati saatmiseks, teiste pankade nimekirja küsimiseks ja vajadusel valuutakursside pärimiseks.

Pankadevaheliste ülekannete puhul kasutatakse turvalisuse tagamiseks JWT ES256 allkirjastamist. Privaatvõtit ei tohi hoida GitHubis ega logides.
Topeltülekannete vältimiseks kasutatakse unikaalseid ülekande identifikaatoreid ja ülekande staatuseid.
