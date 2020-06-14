### Tervetuloa TilausDB-webapp wikiin!

TilausDB Webapp on koulun harjoitustyönä toteutettu yksinkertainen tietokantasovellus CRUD-toiminnoilla. Tietokanta on suunniteltu pääosin kurssin järjestäneen oppilaitoksen kautta.

Projekti sisältää seuraavat perusosat ja toiminnallisuudet:
* TilausDB tietokantamalli
* Etusivu, yritystietosivu, yhteystietosivu ja karttasivu
* Kirjautumissivu
* Tietokannan hallintasivut kaikille tauluille (paitsi Henkilot-taulu), vaatii kirjautumisen
* Admin-oikeuksilla mahdollisuus hallita sovelluksen käyttäjätilejä

Websovellus on julkaistu azureen osoitteeseen [https://webapptilausdb20200607182528.azurewebsites.net/](https://webapptilausdb20200607182528.azurewebsites.net/)

### Sovelluksen käynnistäminen

Sovellus ohjaa avattaessa etusivulle. Linkkien kautta käyttäjän on kirjautumatta mahdollista tarkastella etusivua, yhteystiedot-sivua, yrityssivua sekä karttasivua, jotka eivät sisällä erityistä toiminnallisuutta. Hallintatyökaluihin pääsee käsiksi ainoastaan kirjautumalla sovellukseen. Hallintatyökalun valinta ohjaa automaattisesti kirjautumissivulle. Vaihtoehtoisesti voi kirjautua valitsemalla navigointipalkista toiminnon "Kirjaudu sisään".

### Kirjautuminen

Kirjautumiseen on olemassa oletuksena kaksi tunnusta, admin-tunnus sekä tavallinen käyttäjätunnus. Tavallisella käyttäjätunnuksella pääsee käsiksi Asiakkaat, Postitoimipaikat, Tuotteet, Tilaukset ja Tilausrivit -taulujen CRUD-toimintoihin. Admin-tunnuksilla hallintatyökaluihin ilmestyy lisäksi käyttäjätilien hallinta -toiminto. 

Admin-tilin kirjautumistiedot:
* Käyttäjätunnus: admin
* Salasana: admin

Tavallisen käyttäjätilin kirjautumistiedot:
* Käyttäjätunnus: Teppo
* Salasana: Testaaja

### Hallintatyökalujen käyttö

Hallintatyökalun valinta ohjaa kyseisen toiminnon etusivulle, johon listataan kyseisen taulun kaikki tiedot. Uusien tietojen lisääminen tapahtuu "Luo uusi" -painikkeesta, joka ohjaa luontilomakkeeseen. Olemassa olevien tietojen muokkaaminen tapahtuu vastaavasti "Muokkaa"-painikkeesta ja poistaminen "Poista"-painikkeesta.

### Uloskirjautuminen

Käyttäjän uloskirjautuminen onnistuu navigointipalkin oikeassa reunassa olevasta kirjautuneen käyttäjän nimestä painamalla ja valitsemalla alasvetovalikosta toiminnon "Kirjaudu ulos", jolloin sovellus ohjaa takaisin etusivulle.


### Ohjelman rakenne
Layout, css, alkuasetukset

### Tietokannan rakenne
Taulut, asetukset, suhteet

### Controllerit
HomeController, AsiakkaatController, TuotteetController, TilauksetController, TilausrivitController, Postitoimipaikat Controller, KayttajatController ja niiden sisältö

### Mallit
Asiakkaat, Henkilot, Kayttajat, Postitoimipaikat, Tilaukset, TilausDBModel ja diagrammi, Tilausrivit ja Tuotteet (Tärkeimmät sisällöt esim. required fields, error messages)

### Näkymät
Kaikkien sisällöt ja tärkeimmät toiminnot (autentikaatio/autorisaatio)


### Yhdistäminen tietokantaan

Tietokantaan yhdistäminen toteutetaan Web.config tiedoston kautta kohdassa
`<connectionStrings>
    <add name="TilausDBEntities" connectionString="metadata=res://*/Models.TilausDBModel.csdl|res://*/Models.TilausDBModel.ssdl|res://*/Models.TilausDBModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=sqlserver;initial catalog=TilausDB;persist security info=True;user id=userid;password=password;MultipleActiveResultSets=True;App=EntityFramework&quot;" providerName="System.Data.EntityClient" />
  </connectionStrings>`

Ottaaksesi yhteyden omaan tietokantaasi, muuta seuraavat kohdat vastaamaan tietokannan tietoja:
`data source=sqlserver;`
`user id=userid;`
`password=password;`

### Teknologiat

Tehtävässä käytetyt teknologiat jne.:
* ASP.NET MVC
* C#, Javascript, HTML + CSS (ASP.NET Razor v3.2.7)
* Bootstrap v4.5.0
* EntityFramework 6.2.0
* Microsoft Azure
* Microsoft SQL

### Testaaminen

Suoritetut testit

### TODOS & BUGS

Toiminnallisia virheitä ja puutteita:
* Asiakasta poistettaessa täytyy ensin poistaa asiakkaaseen liitoksissa olevat muissa tauluissa olevat rivit
* Tilauksia luodessa ja muokattaessa syötteen validointi päivämäärätiedoille ja virheenkäsittely puuttuu. Väärässä muodossa annettu päivämäärä tuottaa virheen.
* Käyttäjätilit taulusta on mahdollista poistaa myös kaikki admin tilit, jolloin uutta ei voi luoda sovelluksen kautta suoraan
* Eri käyttäjätileille ei ole erikseen määritelty rooleja. Käyttäjän autorisointi on kovakoodattu siten, että ainoastaan käyttäjätunnuksella "admin" saadaan tietyt toiminnot käyttöön. Tämän vuoksi ei ole mahdollista luoda toista admin-tasoista käyttäjätunnusta ilman, että muokkaa myös tarvittavien toimintojen autorisaatiotarkistusta. Tämä on syytä muuttaa.