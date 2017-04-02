### Testitapaus ID  : TREQ005

  * Testitapauksen suunnittelija: Aatu Muukka
  * Testitapauksen hyväksyjä: Aatu Muukka
  * Luontipvm : 02.04.2017

### Päivityshistoria

* Versio 0.1 - 02.04.2017 - Aatu Muukka - testitapaus luotu

### Testin kuvaus

Testataan, että opiskelija näkee väin oman arviointinsa.

### Testin tavoite

Opinnäytetyön tekijä ei näe muita arviointeja, eikä arvosanaa ennen kuin kaikki arvioinnit on suoritettu.

### Lähde

Tämä testi on suunniteltu [vaatimuksen REQ003](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements) perustuen.

### Alkutilanne (Pre-state): 

* Käyttäjä on kirjautuneena palveluun
* Käyttäjä on tehnyt arvion.
* Kaikki arvioinnit eivät ole saapuneet

### Testiaskeleet (Test Steps)


| Testiaskel | Odotettu tulos |
| ---------- | -------------- |
| 1. Palvelussa käyttäjän etusivulla |Arviointien ollessa käynnissä etusivulla ei näy "Katso arvosana" painiketta|



### Huomioitava testin aikana

* *Huomioi 1:* Arvosana sivulle ei pääse myöskään osoitekentän kautta.

### Testin lopputilanne (End-State)

Opiskelija ei näe Arvosanaa tai muitakaan arvioita enenkuin kaikki arviot ovat tehty.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* *PASS :* Opiskelija ei näe arvosanaa tai arvioita

* *FAIL :* -