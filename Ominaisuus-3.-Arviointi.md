# Arviointi

* Ominaisuuden vastuuhenkilö: Henkilö z
* Status (Ehdotus)

### Kuvaus

Opiskelija pääsee arvioimaan oman työnsä, kun työ on lähetetty, hyväksytty ja hän on kutsunut kaikki arvioitsijat. Muut ryhmät pääsevät arvioimaan työn kun he ovat saaneet kutsun työn arvioimiseen. Ohjaajat saavat kutsun arviointiin työn lähetyksen yhteydessä jos he hyväksyvät työn, ja pääsevät näin aloittamaan arvioinnin ennen muita ryhmiä.
Arviointi tapahtuu kysymys kerrallaan ja arvioitava työ on nähtävissä kysymysten vierellä. Arviointi asteikko on kaikille arvioitsijoille sama. Kysymysten läpi käynnin ja arvioinnin päättämisen jälkeen tiedot lähetetään järjestelmään, joka muodostaa kaikista arvioista yhteisen arvosanan.


### Tärkeimmät ominaisuusten liittyvät käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

* [Käyttötapaus 4. Arviointi](Käyttötapaus-4.-Arviointi)

### Mahdolliset käyttäjätarinat (User Storys)

* Vaatimusmäärittelyn yleinen asiakastarina: Palvelun pääasiakas on opiskelija Matti. Hän on saanut opinnäytetyön aiheen tilaajalta Jyri. Matti on mielestään saanut työnsä sellaiseen vaiheeseen, että se on valmis arvioitavaksi. Tällöin Matti kirjautuu palveluun ja syöttää opinnäytetyönsä palveluun ja jää odottamaan arvosanaa. 1. Ohjaaja Vesa ja 2. Ohjaaja Esa saavat ilmoituksen sähköpostiinsa saapuneesta työstä, joka on vailla arviota. Ennen kuin kyseinen työ nostetaan viralliseen arviointitilaan ohjaajat Vesa ja Esa toteavat että työssä on vielä hieman puutteita ja lähettävät sen korjattavaksi Matille. Matti saakin ilmoituksen sähköpostiinsa että työssä on vielä kohtia joita pitää hieman korjata. Matti kirjautuu uudestaan palveluun, josta hän näkee mitkä kohdat ovat korjausta vailla. Kun korjaukset on tehty Matti lähettää palvelun kautta uuden version arvioitavaksi. Opinnnäytetyö menee tälläkertaa läpi ja se nostetaan arvioitavaksi. Matti voi nyt tehdä työstään itsearvion sekä muut arvioitsijat kuten ohjaajat Vesa ja Esa, sekä vertaisarvioija Suvi ja työn tilaaja Jyri arvioivat työn. Kun työ on arvioitu Matti saa siitä ilmoituksen sähköpostiinsa, sekä näkee opinnäytetyönsä arvosanan palvelun kautta.
* Tilaaja Jyri saa sähköpostiinsa linkin Matin opinnäytetyön arviointiin. Jyri arvioi työn kohta kohdalta huolellisesti ja on erittäin tyytyväinen lopputulokseen. Lopuksi Jyri lähettää arvioinnin ja on valmis arvioinnin kanssa.
* Suvi saa sähköpostiin ilmoituksen saapuneesta avoimesta arvioinnista. Suvi seuraa linkkiä arviointipalvelun etusivulle ja kirjautuu sisään JAMK tunnuksillaan. Suvi selailee kysymysten läpi vastaillen parhaansa mukaan ja lopuksi lähettää arviontinsa eteenpäin.
* Vesa on tehnyt arviointinsa jo työn hyväksymisen jälkeen ja on käynyt läpi samat asiat kuin muutkin arvioijat.
* Esa oli joutunut jättämään arviointinsa kesken yllättävän menon takia ja pääsee viimein jatkamaan sitä. Esa avaa tallennetun version arviostaan ja täyttelee sen loppuun ja lähettää arvion eteenpäin.

### Ominaisuuteen liittyvät käyttöliittymänäkymät tai mockup

[Linkki prototyyppiin](https://ninjamock.com/s/Z6NVL) - Katso sivu 13 "Arviointi"


### Ominaisuuteen liittyvät toiminnalliset vaatimukset
|Id|Vaatimuksen kuvaus|Kategoria|
|:-:|:-:|:-:|
|REQ001|Arviointityökalun käyttö tulee olla ohjeistettu selvästi.|Toiminnallinen|
|REQ004|Opinnäytetyötä ei voi nähdä muut kuin arvioijat, kun se on arviointi vaiheessa|Toiminnallinen|
|REQ007|Arvostelukysymykset tulee esittää yksitellen ja selvästi.|Toiminnallinen|
|REQ008|Arvosteluasteikko on esitetty kysymyksen alapuolella asteikolla 0-5|Toiminnallinen|
|REQ009|Arvosteluasteikosta täytyy olla valittuna yksi vaihtoehto.|Toiminnallinen|
|REQ010|Arvosteluasteikosta ei voi valita kuin yhden vaihtoehdon.|Toiminnallinen|

### Ominaisuuteen liittyvät ei-toiminnalliset vaatimukset
|Id|Vaatimuksen kuvaus|Kategoria|
|:-:|:-:|:-:|
|REQE001|Arviointityökalu on miellyttävän näköinen|Ei-toiminnallinen|
|REQE002|Arviointikriteerit on selvästi nähtävissä ja luettavissa|Ei-Toiminnallinen|
|REQE003|Arviointityökalun käyttö pitää olla helppoa|Ei-toiminnallinen|
|REQE004|Arvoasanan valitseminen on helppoa|Ei-toiminnallinen|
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
