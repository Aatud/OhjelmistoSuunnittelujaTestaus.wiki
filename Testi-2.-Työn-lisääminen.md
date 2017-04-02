### Testitapaus ID  : TREQ001

  * Testitapauksen suunnittelija: Aatu Muukka
  * Testitapauksen hyväksyjä: Aatu Muukka
  * Luontipvm : 02.04.2017

### Päivityshistoria

* Versio 0.1 - 02.04.2017 - Aatu Muukka - testitapaus luotu

### Testin kuvaus

Tarkistetaan, että ohjaajien lisäys ja työn lisääminen järjestelmään onnistuu

### Testin tavoite

Käyttäjä onnistuu lisäämään molemmat ohjaajat työhönsä, ja että ohjaajat saavat viestin saapuneesta työstä. Työ on myös oikeaa tiedostomuotoa.

### Lähde
Tämä testi on suunniteltu [ominaisuus 1. Työn lähettäminen](Ominaisuus-1.-Työn-Lähettäminen) perustuen ja sitä koskevista vaatimuksista ja käyttötapauksista.

### Alkutilanne (Pre-state): 

* Käyttäjän tulee olla kirjautuneena palveluun
* Käyttäjän tulee valita ohjaajat ja työ.

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Siirtyy palvelussa sivulle lähetä työ. |Palvelun lähetä työ sivu aukeaa kohdasta, jossa lisätään ohjaajat.|
| 2. Ohjaajat valitaan tietokannasta| Ohjaajat löytyvät tietokannasta hakemalla heidän etu ja/tai sukunimiä. |
| 3. Klikataan seuraava | Aukeaa sivu jossa valitaan tiedosto |
| 4. valitaan .pdf tai .doc tiedosto | File picker aukeaa ja voidaan valita työkoneelta tiedosto.|
| 5. Painetaan seuraava | Aukeaa kooste sivu, jossa näkyy valitut ohjaajat ja valittu työ |
| 6. Klikataan hyväksy ja lähetä | Ilmoitusikkuna aukeaa, jossa kysytään viimeinen varmistus |
| 7. Klikataan kyllä | Työ ladataan palveluun ja ilmoitukset lähetetään ohjaajille uudestä työsä. Siirrytään käyttäjän etusivulle. |

### Huomioitava testin aikana

* *Huomioi 1:* Ohjaajan tulee löytyä tietokannasta
* *Huomioi 2:* Tiedosto ei saa olla muu kuin .pdf tai .doc muotoa
* *Huomioi 3:* Ohjaajien tulee saada ilmoitus työn lisäämisestä

### Testin lopputilanne (End-State)

Ohjaajat lisätty ja he saavat ilmoituksen. Työ on myös onnistuneesti ladattu palveluun.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* *PASS :* Työ palvelussa ja ohjaajat saaneet ilmoituksen

* *FAIL :* -