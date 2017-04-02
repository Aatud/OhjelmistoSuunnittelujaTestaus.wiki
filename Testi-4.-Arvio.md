### Testitapaus ID  : TREQ004

  * Testitapauksen suunnittelija: Aatu Muukka
  * Testitapauksen hyväksyjä: Aatu Muukka
  * Luontipvm : 02.04.2017

### Päivityshistoria

* Versio 0.1 - 02.04.2017 - Aatu Muukka - testitapaus luotu

### Testin kuvaus

Tarkistetaan, että arvioinnin tekeminen onnistuu ja että se tallentuu palveluun.

### Testin tavoite

Käyttäjä on onnistuneesti tehnyt arvion ja lähettänyt sen palvelulle, joka on onnistuneesti vastaan ottanut tiedot arviosta. Lisäksi keskeneräinen arvio tallentuu ja sitä voi jatkaa myöhemmin.

### Lähde
Tämä testi on suunniteltu [Ominaisuus 3. Arviointi](Ominaisuus-3.-Arviointi) perustuen ja siitä koskevista vaatimuksista ja käyttötapauksista.
### Alkutilanne (Pre-state): 

* Käyttäjän tulee olla kirjautuneena palveluun.
* Käyttäjällä tulee olla oikeus tehdä työstä arviointi.

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Siirtyy palvelussa arviointi sivulle |Arviointi sivu aukeaa.|
| 2. Valitsee arvosanan kysymykselle. |Sivun vasemmalla puolella näkyy kysymys ja arvosana vaihtoehdot kysymykselle, joista valitaan yksi. |
| 3. Klikataan seuraava | Kysymys vaihtuu seuraavaan |
| Toimenpidettä toistetaan X määrä, kunnes kysymykset on loppu | Arvioinnin kooste sivu aukeaa.|
| 4. Klikataan Hyväksy| Tiedot lähetetään palvelulle ja käyttäjän etusivu aukeaa|

### Huomioitava testin aikana

* *Huomioi 1:* "Edellinen" painikkeella tullee päästä aikaisempaan kysymykseen takaisin ja muuttaa arvoa.
* *Huomioi 2:* Arvioitavan työn tulee näkyä kysymysten vieressä oikealla puolella.
* *Huomioi 3:* Arvioinnin kooste sivulla "Muuta" painikkeen avulla tulee pystyä muokkaamaan kysymykseen anettua arvoa
* *Huomioi 4:* "Tallenna ja poistu" painikkeen tulee tallentaa arvio palveluun ja sitä on mahdollista jatkaa myöhemmin.

### Testin lopputilanne (End-State)
Arvio välitetään onnistuneesti palveluun ja se myös tallentuu sinne niin tarvittaessa. 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* *PASS :* Arvion tekeminen onnistuu ja se kirjautuu ylös palveluun.

* *FAIL :* -