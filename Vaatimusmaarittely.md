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






## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| VM001 | Arviointityökalun käyttö pitää olla helppoa | Mikä osa-alue | Kuka vastaa | 
| VM002 | Arviointikriiterit tulee nähdä | Mikä osa-alue | Kuka vastaa | 
| VM003 |  | Mikä osa-alue | Kuka vastaa | 
| VM004 |  | Mikä osa-alue | Kuka vastaa | 
| VM005 |  | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)






## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa |
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Tietoturva (Security)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Verkkoliikenteen tulee olla salattua | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Opiskelija ja arvioijat kirjautuvat palveluun luotettavan tahon kautta | Mikä osa-alue | Kuka vastaa | 


### Suorituskyky (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Sivu latautuu alle 4 sekuntiin | Mikä osa-alue | Kuka vastaa | 
| REQ002 | arviointityökalu toimii jouhevasti alle 500 käyttäjän samanaikaisella käytöllä | Mikä osa-alue | Kuka vastaa | 


### Muut (Other)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Arviointityökalu on miellyttävän näköinen | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Arviointikriteerit on selvästi nähtävissä ja luettavissa | Mikä osa-alue | Kuka vastaa |
| REQ001 | Arviointityökalun käyttö pitää olla helppoa | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Arvoasanan valitseminen on helppoa | Mikä osa-alue | Kuka vastaa |
| REQ001 | Yhdellä sivulla on näkyvissä vain yksi arvioitava aihe | Mikä osa-alue | Kuka vastaa | 

 
## Palvelu MockUp-prototyyppi




![]()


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



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet



*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

