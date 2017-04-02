### Testitapaus ID  : TREQ003

  * Testitapauksen suunnittelija: Aatu Muukka
  * Testitapauksen hyväksyjä: Aatu Muukka
  * Luontipvm : 02.04.2017

### Päivityshistoria

* Versio 0.1 - 02.04.2017 - Aatu Muukka - testitapaus luotu

### Testin kuvaus

Testataan että kutsujen lähettäminen onnistuu ja kutsulinkki toimii.

### Testin tavoite

Käyttäjä on onnistuneesti kutsunut vertaisen ja tilaajan palveluun arviointia varten.

### Lähde

Tämä testi on suunniteltu [ominaisuus 2. arvioitsijoiden kutsuminen](Ominaisuus-1.-Arvioitsijoiden-kutsuminen) perustuen ja sitä koskevista vaatimuksista sekä käyttötapauksista.

### Alkutilanne (Pre-state): 

* Käyttäjä on kirjautuneena palveluun
* Käyttäjän tulee tietää tilaajan sähköposti ja vertaisen opiskelijatunnus.

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Siirtyy palvelussa kutsu arvioijat sivulle |Kutsu arvioija sivu aukeaa.|
| 2. Syötetään "Tilaaja" osioon @-osoite |--- |
| 3. Syötetään "Vertainen" osioon opiskelijatunnus | Palvelun tulee ehdottaa henkilöä tietokannasta, joka valitaan |
| 4. Klikataan Lähetä | Aukeaa viimeinen varmistus ikkuna.|
| 5. Klikataan kyllä | Kutsut lähetetään ja siirrytään käyttäjän etusivulle.|

### Huomioitava testin aikana

* *Huomioi 1:* Vertainen opiskelija on löydyttävä tietokannasta.
* *Huomioi 2:* Molemmat osapuolet saavat kutsuviestin.
* *Huomioi 3:* Kutsulinkki toimii ja sillä pääsee suorittamaaan arvioinnin.

### Testin lopputilanne (End-State)

Vertainen löytyy tietokannasta ja molemmat vertainen, sekä tilaaja saavat kutsun arviointiin. 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* *PASS :* Vertainen ja tilaaja saavat kutsuviestin ja pääsevät arvioimaan työn.

* *FAIL :* -