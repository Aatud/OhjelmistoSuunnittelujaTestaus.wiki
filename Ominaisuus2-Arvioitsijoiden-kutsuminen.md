# Arvioitsijoiden kutsuminen

### Kuvaus

Opinnäytetyön lähettäjä pääsee kutsumaan vertaisarvioijan ja tilaajan arvioimaan työn, kun ohjaaja on hyväksynyt lähetetyn työn. Oppilaan on tarkoitus kutsua vertainen tämän JAMKin tunnuksella ja tilaaja lähettämällä hänelle kutsulinkki tämän sähköpostiin. Ohjaajia ei ole tarkoitus kutsua, sillä he ovat jo saaneet kutsun työn lähetys vaiheessa.

### Tärkeimmät ominaisuuteen liittyvät käyttötapaukset
* [Käyttötapaus 2. - Työn lisäys palveluun](Käyttötapaus-2.-Työn-lisäys-palveluun)
* [Käyttötapaus 3. - Arvioitisjoiden kutsuminen](Käyttötapaus-3.-Arvioitisjoiden-kutsuminen)

### Mahdolliset käyttäjätarinat

* Tilaaja ei halua tehdä uusia tunnuksia mihinkään instituutioon. Toteutus kutsulinkin avulla on hänelle mieluisa.
* Oppilas haluaa että oman työnsä arvioitsijat saadaan kutsuttua helposti ja kätevästi ilman turhia viivästyksiä.

### Ominaisuuteen liittyvät käyttöliittymänäkymät

[Linkki prototyyppiin](https://ninjamock.com/s/Z6NVL) - Katso sivu 9 "Työ hyväksytty" eteenpäin.

### Ominaisuuteen liittyvät toiminnalliset vaatimukset
|Id|Vaatimuksen kuvaus|Kategoria|
|:-:|:-:|:-:|
|REQ001|Arviointityökalun käyttö tulee olla ohjeistettu selvästi.|Toiminnallinen|
|REQ006|Henkilö/arvioija (usein tilaaja) joka on kirjautumisjärjestelmän ulkopuolella voidaan kutsua työn arviointiin henkilökohtaisen linkin kautta.|Toiminnallinen|

### Ominaisuuteen liittyvät ei-toiminnalliset vaatimukset
|Id|Vaatimuksen kuvaus|Kategoria|
|:-:|:-:|:-:|
|REQE001|Arviointityökalu on miellyttävän näköinen|Ei-toiminnallinen|
|REQE003|Arviointityökalun käyttö pitää olla helppoa|Ei-toiminnallinen|
|REQE005|Arviointityökalun tulee olla myös englanniksi|Ei-toiminnallinen|
|REQT001|Verkkoliikenteen tulee olla salattua|Tietoturva|
|REQT002|Opiskelijat ja arvioijat kirjautuvat palveluun JAMKin tunnusten avulla tai kutsulinkin kautta|Tietoturva|

### Ominaisuuuteen liittyävät testitapaukset

| Testi  | Testin lähde  | Kuka vastaa  |
|:-: | :-:|:-:|
| [Testitapaus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 1  |  |
| [Testitapaus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Use Case 2 |  |
| [Testitapaus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  | Vaatimus REQ001 |  |
| [Testitapaus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |
| [Testitapaus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-testitapaus.md)  |  |  |


###  Aikataulu

| Status | |
|:----:|:----:|
| Hyväksytty/ Hylätty | - |