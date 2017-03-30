# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](Asiakasprofiilit)
* [Sidosryhmäkuva](Sidosryhmäkuva)
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Tavoitteena on valmistaa opinnäytetyön arviointiin työkalu, joka helpottaa opinnäytetöiden arviointia sekä yhdenmukaistaa prosessia. Lisäksi arviointityökalun tavoitteena on digitalisoida koko opinnäytetyön prosessi, jolloin päästään eroon nykyisistä paperisista lomakkeista ja eriävistä arviointi perusteista.


### Palvelukuvaus

Toteutettava palvelu toimii WEB-selaimella, jolloin palvelun käyttöön ottaminen ei vaadi asiakkailta tai muiltakaan kohderyhmiltä ylimääräisiä ponnisteluja. Palvelu tarjoaa opinnäytetyön ohjaajalle selkeän kuvan opinnäytetyön arvioinnnin etenemisestä ja palvelu myös tarjoaa selkeät arviointi perusteet opinnäytetyön arvijoitsijoille. Käyttäjien autentikointi toteutetaan jo valmiina olevilla JAMK:in sähköposti tunnuksilla ja lisäksi järjestelmän ulkopuolinen arvioitsija voidaan lisätä opinnäytteen arviointiin lähettämällä sähköpostin välityksellä kertakäyttöinen linkki. Täten muita autentikointi tapoja ei tarvita.

### Vaatimusmäärittelytyön tilaaja

Kyberturvallisuuslinjan koulutusvastaava Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Nimi: Aatu Muukka      
Opiskelijatunnus: H9550

## Asiakastarina

Palvelun pääasiakas on opiskelija Matti. Hän on saanut opinnäytetyön aiheen tilaajalta Jyri. Matti on mielestään saanut työnsä sellaiseen vaiheeseen, että se on valmis arvioitavaksi. Tällöin Matti kirjautuu palveluun ja syöttää opinnäytetyönsä palveluun ja jää odottamaan arvosanaa. 1. Ohjaaja Vesa ja 2. Ohjaaja Esa saavat ilmoituksen sähköpostiinsa saapuneesta työstä, joka on vailla arviota. Ennen kuin kyseinen työ nostetaan viralliseen arviointitilaan ohjaajat Vesa ja Esa toteavat että työssä on vielä hieman puutteita ja lähettävät sen korjattavaksi Matille. Matti saakin ilmoituksen sähköpostiinsa että työssä on vielä kohtia joita pitää hieman korjata. Matti kirjautuu uudestaan palveluun, josta hän näkee mitkä kohdat ovat korjausta vailla. Kun korjaukset on tehty Matti lähettää palvelun kautta uuden version arvioitavaksi. Opinnnäytetyö menee tälläkertaa läpi ja se nostetaan arvioitavaksi. Matti voi nyt tehdä työstään itsearvion sekä muut arvioitsijat kuten ohjaajat Vesa ja Esa, sekä vertaisarvioija Suvi ja työn tilaaja Jyri arvioivat työn. Kun työ on arvioitu Matti saa siitä ilmoituksen sähköpostiinsa, sekä näkee opinnäytetyönsä arvosanan palvelun kautta.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Matti Vänskä](Asiakasprofiilit#matti-vänskä)     
[Vesa Koivu](Asiakasprofiilit#vesa-koivu)     
[Esa Kujanen](Asiakasprofiilit#esa-kujanen)   
[Jyri Gates](Asiakasprofiilit#jyri-gates)     
[Suvi Mannel](Asiakasprofiilit#suvi-mannel)    
[Pekka Musta](Asiakasprofiilit#pekka-musta)    

## Sidosryhmäkuva (Stakeholder map)

[Sidosryhmäkuva](Sidosryhmäkuva)



## Asiakaspolku (Customer Journey)

[Linkki Asiakaspolkuun](Asiakaspolku)

## Yleiset käyttötapaukset (General Use Cases)

[Käyttötapaus 1.]()
[Käyttötapaus 2.]()
[Käyttötapaus 3.]()
![Yleinen käyttötapaus](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/blob/master/K%C3%A4ytt%C3%B6tapaus.png?raw=true)

## Touchpoint

![touchoint]()
## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus |Kategoria|
|:-:|:-:|:-:|
| REQ001 |Arviointityökalun käyttö tulee olla ohjeistettu selvästi. | Toiminnallinen |
| REQ002 |Asiakas voi syöttää työnsä palveluun .pdf tai .doc muodossa. | Toiminnallinen |
| REQ003 |Opiskelija näkee ainostaan oman itsearvionsa, jos arviointi on kesken. | Toiminnallinen |
| REQ004 |Opinnäytetyötä ei voi nähdä muut kuin arvioijat, kun se on arviointi vaiheessa. | Toiminnallinen |
| REQ005 |Ohjaavat opettajat näkevät ainostaan kaikkien antamat arviot arviointi vaiheessa. | Toiminnallinen |
| REQ006 |Henkilö/arvioija (usein tilaaja) joka on kirjautumisjärjestelmän ulkopuollella voidaan kutsua työn arviointiin henkilökohtaisen linkin kautta. | Toiminnallinen |
| REQ007 |Arvostelukysymykset tulee esittää yksitellen ja selvästi. | Toiminnallinen |
| REQ008 |Arvosteluasteikko on esitetty kysymyksen alapuolella asteikolla 1-5. | Toiminnallinen |
| REQ009 |Arvosteluasteikosta täytyy olla valittuna yksi vaihtoehto. | Toiminnallinen |
| REQ010 |Arvosteluasteikosta ei voi valita kuin yhden vaihtoehdon. | Toiminnallinen |
| REQ011 |1. Ohjaaja voi nostaa työn arviointiin tai palauttaa sen korjattavaksi | Toiminnallinen |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |Kategoria|
|:-:|:-:|:-:|
| REQ001 | Arviointityökalu on miellyttävän näköinen |Ei-toiminnallinen|
| REQ002 | Arviointikriteerit on selvästi nähtävissä ja luettavissa |Ei-toiminnallinen|
| REQ001 | Arviointityökalun käyttö pitää olla helppoa |Ei-toiminnallinen|
| REQ002 | Arvoasanan valitseminen on helppoa |Ei-toiminnallinen|
| REQ001 | Arviointityökalun tulee olla myös englanniksi |Ei-toiminnallinen|

### Tietoturva (Security)

| Id | Vaatimuksen kuvaus |Kategoria|
|:-:|:-:|:-:|
| REQ001 | Verkkoliikenteen tulee olla salattua, vähintään HTTPS. | Tietoturva|
| REQ002 | Opiskelija ja arvioijat kirjautuvat palveluun JAMKin tunnusten kautta tai kutsulinkin avulla. | Tietoturva|


### Suorituskyky (Performance)

| Id | Vaatimuksen kuvaus |Kategoria|
|:-:|:-:|:-:|
| REQ001 | Sivu latautuu alle 4 sekuntiin |Suorituskyky|
| REQ002 | Arviointityökalu toimii jouhevasti alle 500 käyttäjän samanaikaisella käytöllä |Suorituskyky|

 
## Palvelu MockUp-prototyyppi

[Linkki Prototyyppiin](https://ninjamock.com/s/13RZJ)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 

