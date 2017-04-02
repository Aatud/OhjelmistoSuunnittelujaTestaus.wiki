### Testitapaus ID  : TREQ001

  * Testitapauksen suunnittelija: Aatu Muukka
  * Testitapauksen hyväksyjä: Aatu Muukka
  * Luontipvm : 02.04.2017

### Päivityshistoria

* Versio 0.1 - 02.04.2017 - Aatu Muukka - testitapaus luotu

### Testin kuvaus

Tarkistetaan, että kirjautuminen palveluun onnistuu käyttäen JAMKin kirjautumis tietokantaa

### Testin tavoite

Käyttäjä on onnistuneesti kirjautunut palveluun JAMKin tunnuksilla

### Lähde
Tämä testi on suunniteltu [käyttötapaus 1. Kirjautuminen palveluun](Käyttötapaus-1.-Kitjautuminen-palveluun) perustuen ja sitä koskevista vaatimuksista.
### Alkutilanne (Pre-state): 

* Käyttäjällä tulee olla tunnukset JAMKissa
* Käyttäjän tulee olla palvelun kirjautumis osiossa.

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Siirtyy selaimessa palvelun www-osoitteeseen. |Palvelun etusivu aukeaa.|
| 2. Klikataan kirjaudu -painiketta |Sivu vaihtuu kirjautumisen hoitavaan osaan. |
| 3. Syötetään tunnus ja salasana | Kirjautuminen onnistuu tunnuksilla |
| 4. Klikataan kirjaudu ulos linkkiä | Palvelusta ulos kirjautuminen onnistuu|

### Huomioitava testin aikana

esim
 * *Huomioi 1:* Kirjautuminen ei saa kestää pitempään kuin 5s
 * *Huomioi 2:* Kirjautuneen nimen tulee näkyä tervetuloviestissä, sekä kirjaudu ulos linkin vierellä.

### Testin lopputilanne (End-State)

Jokainen kirjautuminen onnistuu alle 10s ja kirjautuneen nimi välittyy tietokannasta palvelun vaatimiin kenttiin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* *PASS :* Kirjaantumiseen kului aikaa alle 10 sekuntia ja se onnistui JAMK tunnuksilla

* *FAIL :* Kirjaantumiseen kului aikaa enemmin kuin 10 sekuntia, tai JAMK tunnuksella ei päässyt sisään.