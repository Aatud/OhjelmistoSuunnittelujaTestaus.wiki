# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Touchpoint](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#touchpoint)
* [Yleiset toiminnalliset vaatimukset](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [Palvelu MockUp](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testaus ja laadunvarmistus](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#testauksen-vaatimukset-testing-requirements)
* [Lähteet](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/wiki/Vaatimusmaarittely#l%C3%A4hteet)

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

[Pääasiakas: Matti Vänskä](Asiakasprofiilit#matti-vänskä)     
[Ohjaaja: Vesa Koivu](Asiakasprofiilit#vesa-koivu)     
[Ohjaaja: Esa Kujanen](Asiakasprofiilit#esa-kujanen)   
[Tilaaja: Jyri Gates](Asiakasprofiilit#jyri-gates)     
[Vertainen: Suvi Mannel](Asiakasprofiilit#suvi-mannel)    
[Uhka: Pekka Musta](Asiakasprofiilit#pekka-musta)    

## Sidosryhmäkuva (Stakeholder map)

[Sidosryhmäkuva](Sidosryhmäkuva)



## Asiakaspolku (Customer Journey)

[Linkki Asiakaspolkuun](Asiakaspolku)

## Yleiset käyttötapaukset (General Use Cases)

[Käyttötapaus 1. Kirjautuminen palveluun](Käyttötapaus-1.-Kirjautuminen-palveluun)    
[Käyttötapaus 2. Työn lisäys palveluun](Käyttötapaus-2.-Työn-lisäys-palveluun)      
[Käyttötapaus 3. Arvioitsijoiden kutsuminen](Käyttötapaus-3.-Arvioitsijoiden-kutsuminen)     
[Käyttötapaus 4. Arvioiminen](Käyttötapaus-4.-Arvioiminen)         
![Yleinen käyttötapaus](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/blob/master/K%C3%A4ytt%C3%B6tapaus.png?raw=true)

## Touchpoint

![touchpoint](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/blob/master/Touchpoint.png?raw=true)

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
| REQ008 |Arvosteluasteikko on esitetty kysymyksen alapuolella asteikolla 0-5. | Toiminnallinen |
| REQ009 |Arvosteluasteikosta täytyy olla valittuna yksi vaihtoehto. | Toiminnallinen |
| REQ010 |Arvosteluasteikosta ei voi valita kuin yhden vaihtoehdon. | Toiminnallinen |
| REQ011 |Ohjaajat voivat hyväksyä työn tai palauttaa sen korjattavaksi | Toiminnallinen |


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus |Kategoria|
|:-:|:-:|:-:|
| REQE001 | Arviointityökalu on miellyttävän näköinen |Ei-toiminnallinen|
| REQE002 | Arviointikriteerit on selvästi nähtävissä ja luettavissa |Ei-toiminnallinen|
| REQE003 | Arviointityökalun käyttö pitää olla helppoa |Ei-toiminnallinen|
| REQE004 | Arvoasanan valitseminen on helppoa |Ei-toiminnallinen|
| REQE005 | Arviointityökalun tulee olla myös englanniksi |Ei-toiminnallinen|

### Tietoturva (Security)

| Id | Vaatimuksen kuvaus |Kategoria|
|:-:|:-:|:-:|
| REQS001 | Verkkoliikenteen tulee olla salattua. | Tietoturva|
| REQS002 | Opiskelija ja arvioijat kirjautuvat palveluun JAMKin tunnusten kautta tai kutsulinkin avulla. | Tietoturva|


### Suorituskyky (Performance)

| Id | Vaatimuksen kuvaus |Kategoria|
|:-:|:-:|:-:|
| REQP001 | Sivu latautuu alle 4 sekuntiin |Suorituskyky|
| REQP002 | Arviointityökalu toimii jouhevasti alle 500 käyttäjän samanaikaisella käytöllä |Suorituskyky|

 
## Palvelu MockUp-prototyyppi

[Linkki Prototyyppiin](https://ninjamock.com/s/Z6NVL)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti |
| :-: | :-: |
| [Työn lähettäminen](Ominaisuus-1.-Työn-Lähettäminen) |1 | 
| [Arvioitsijoiden kutsuminen](Ominaisuus-2.-Arvioitsijoiden-kutsuminen) |1| 
| [Arviointi](Ominaisuus-3.-Arviointi) |1 | 

# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| [TREQ001](Testi-1.-Kirjautuminen) | Kirjautuminen |
| [TREQ002](Testi-2.-Työn-lisääminen) | Työn lisääminen |
| [TREQ003](Testi-3.-Kutsut) | Arvioitsijoiden kutsuminen |
| [TREQ004](Testi-4.-Arvio) | Arviointi |
| [TREQ005](Testi-5.-REQ003) | REQ003: Opiskelija näkee ainoastaan oman itsearvionsa, jos arviointi on kesken |

# Lähteet

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely|