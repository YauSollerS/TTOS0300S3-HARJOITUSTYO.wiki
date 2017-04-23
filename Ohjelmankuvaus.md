
# SHOP MASTER EXTREME EDITION

## Yleiskuvaus

Sovelluksemme idea on myyntityökalu pääasiassa yrityksille. Sovelluksel-la voi myydä tuotteita, sinne voi lisätä uusia tuotteita, päivittää niitä, os-tetut tuotteet tallentuvat historiaan ja muutamia muita ominaisuuksia (lue kohta ”Listaus ominaisuuksista”)

## Käytetyt teknologiat

* C#
* WPF
* MVVM
* JSON

## Listaus ominaisuuksista (suunnitelma)

* tuotteiden lisäys ja poisto
* tuotteiden tietojen lisäys
* tuotteiden muokkaaminen
* tapahtuma historia
* tuotteiden myynti (kassa)
* kysyy ostajalta toimitustiedot
* ostoskori
* tuotteen tuottajan lisäys ja poisto
* tietojen lisäys tiedostoihin

## Rakennekaavio

Haluamme tehdä meidän ohjelman mvvm (model view viewmodel) tek-niikkaa käyttäen. 

4 Model luokkaa: asiakas, liiketoimi, tuote ja tuottajat. Nämä luokat sisäl-tävät eri ominaisuuksia, jotka näkyvät tarkemmin alla olevassa kuvassa.
![](https://github.com/YauSollerS/TTOS0300S3-HARJOITUSTYO/blob/master/Models.PNG?raw=true)


6 Viewmodel luokkaa: tuotteet, tuottajat, myynti, ostoskori, kassa ja his-toria.

5 View luokkaa: historia, tuotteet, tuottajat, myynti ja kassa.

JSON- luokka, joka ohjaa meidän tallennusta ja lukemista tiedostosta. 
![](https://github.com/YauSollerS/TTOS0300S3-HARJOITUSTYO/blob/master/JSON.PNG?raw=true)

## Aikataulu ja työnjako

* Yauheni Baikou (interface, koodi)
* Roope Melasniemi (interface, koodi)

![](https://github.com/YauSollerS/TTOS0300S3-HARJOITUSTYO/blob/master/Tyojako.PNG?raw=true)


## MockUp 

![](https://github.com/YauSollerS/TTOS0300S3-HARJOITUSTYO/blob/master/MockUp1.jpg?raw=true)

![](https://github.com/YauSollerS/TTOS0300S3-HARJOITUSTYO/blob/master/MockUp2.jpg?raw=true)

![](https://github.com/YauSollerS/TTOS0300S3-HARJOITUSTYO/blob/master/MockUp3.jpg?raw=true)

![](https://github.com/YauSollerS/TTOS0300S3-HARJOITUSTYO/blob/master/MockUp4.jpg?raw=true)

![](https://github.com/YauSollerS/TTOS0300S3-HARJOITUSTYO/blob/master/MockUp5.jpg?raw=true)