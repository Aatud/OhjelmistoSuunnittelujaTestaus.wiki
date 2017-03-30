# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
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

Palvelun pääasiakas on opiskelija Matti. Hän on saanut opinnäytetyön aiheen tilaajalta Jyri. Matti on mielestään saanut työnsä sellaiseen vaiheeseen, että se on valmis arvioitavaksi. Tällöin Matti kirjautuu palveluun ja syöttää opinnäytetyönsä palveluun ja jää odottamaan arvosanaa. Matti saakin ilmoituksen sähköpostiinsa että työssä on vielä kohtia joita pitää hieman korjata. Matti kirjautuu uudestaan palveluun josta hän näkee mitkä kohdat ovat korjausta vailla. Kun korjaukset on tehty Matti lähettää palvelun kautta uuden version arvioitavaksi. Opinnnäytetyö menee tälläkertaa läpi ja Matti saa siitä ilmoituksen sähköpostiinsa, sekä näkee arvosanan palvelun kautta.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

[Profiilikuvaukset](Asiakasprofiilit)

## Sidosryhmäkuva (Stakeholder map)

![Sidosryhmäkuva](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/blob/master/Stakeholder_map.png?raw=true)



## Asiakaspolku (Customer Journey)


## Yleiset käyttötapaukset (General Use Cases)


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus |Kategoria|
|:-:|:-:|:-:|
| REQ001 |Arviointityökalun käyttö tulee olla ohjeistettu selvästi. | Toiminnallinen |
| REQ002 |Asiakas voi syöttää työnsä palveluun .pdf tai .doc muodossa. | Toiminnallinen |
| REQ003 |Opiskelija näkee ainostaan oman itsearvionsa. | Toiminnallinen |
| REQ004 |Opinnäytetyötä ei voi nähdä muut kuin arvioijat, kun se on arviointi vaiheessa. | Toiminnallinen |
| REQ005 |Ohjaavat opettajat näkevät ainostaan kaikkien antamat arviot | Toiminnallinen |
| REQ006 |Henkilö/arvioija joka on kirjautumisjärjestelmän ulkopuolinen voidaan kutsua työn arviointiin henkilökohtaisen linkin kautta. | Toiminnallinen |
| REQ007 |Arvostelukysymykset tulee esittää yksitellen ja selvästi. | Toiminnallinen |
| REQ008 |Arvosteluasteikko on esitetty kysymyksen alapuolella asteikolla 1-5. | Toiminnallinen |
| REQ009 |Arvosteluasteikosta täytyy olla valittuna yksi vaihtoehto, kunnes voi siirtyä seuraavaan kohtaan. | Toiminnallinen |
| REQ010 |Arvosteluasteikosta ei voi valita useampaa vaihtoehtoa. | Toiminnallinen |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Arviointityökalu on miellyttävän näköinen |
| REQ002 | Arviointikriteerit on selvästi nähtävissä ja luettavissa |
| REQ001 | Arviointityökalun käyttö pitää olla helppoa |
| REQ002 | Arvoasanan valitseminen on helppoa |
| REQ001 | Yhdellä sivulla on näkyvissä vain yksi arvioitava aihe |

### Tietoturva (Security)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Verkkoliikenteen tulee olla salattua | 
| REQ002 | Opiskelija ja arvioijat kirjautuvat palveluun luotettavan tahon kautta | 


### Suorituskyky (Performance)

| Id | Vaatimuksen kuvaus |
|:-:|:-:|
| REQ001 | Sivu latautuu alle 4 sekuntiin |
| REQ002 | arviointityökalu toimii jouhevasti alle 500 käyttäjän samanaikaisella käytöllä |

 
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

