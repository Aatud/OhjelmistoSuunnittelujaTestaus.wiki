# Kirjautuminen palveluun
Asiakas kirjautuu palveluun omilla JAMKin tunnuksillaan. Poikkeuksena työn tilaaja, jolla ei oletettavasti ole tunnuksia JAMKissa ja täten hänet kutsutaan lähettämälle hänelle linkki.
## Kuva
![](https://github.com/Aatud/OhjelmistoSuunnittelujaTestaus/blob/master/Kirjautuminen.png?raw=true)
## Prototyyppi
[Etusivu](https://ninjamock.com/s/Z6NVL)

## Tiedot

* **Laatija:** Aatu Muukka
* **Päiväys:** 1.4.2017
* **Prosessi:** Kirjautuminen
* **Versio:** 1.0.0

## Käyttäjäroolit

* Opiskelija: Oikeus kirjautua järjestelmään JAMKin tunnuksilla.
* Ohjaaja 1: Oikeus kirjautua järjestelmään JAMKin tunnuksilla.
* Ohjaaja 2: Oikeus kirjautua järjestelmään JAMKin tunnuksilla.
* Tilaaja: Oikeus kirjautua järjestelmään JAMKin tunnuksilla jos on. Oikeus kirjautua kutsulinkin kautta.
* Vertainen: Oikeus kirjautua järjestelmään JAMKin tunnuksilla.

## Esitiedot/Ehdot

* Palvelun käyttäjällä tulee olla vaaditut tunnukset kirjautuakseen palveluun tai hänet on täytynyt kutsua pääasiakas kutsulinkin avulla.

## Poikkeukset
* P1: Järjestelmä ilmoittaa käyttäjälle vääristä kirjautumistiedoista.
* P2: Palvelun järjestelmä on huollossa.
* P3: Palvelu on alhaalla.

## Lopputulos
Käyttäjä on kirjautunut onnistuneesti palveluun tunnuksilla tai kutsulinkin avulla.

## Käyttötiheys
Päivittäin.

## Muuta
...