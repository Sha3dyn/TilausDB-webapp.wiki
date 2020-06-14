### Tervetuloa TilausDB-webapp wikiin!

TilausDB Webapp on koulun harjoitustyönä toteutettu yksinkertainen tietokantasovellus CRUD-toiminnoilla. Tietokanta on suunniteltu pääosin kurssin järjestäneen oppilaitoksen kautta.

Projekti sisältää seuraavat perusosat ja toiminnallisuudet:
* TilausDB tietokantamalli
* Etusivu, yritystietosivu, yhteystietosivu ja karttasivu
* Kirjautumissivu
* Tietokannan hallintasivut kaikille tauluille (paitsi Henkilot-taulu), vaatii kirjautumisen
* Admin-oikeuksilla mahdollisuus hallita sovelluksen käyttäjätilejä

### Kirjautuminen

Kirjautumiseen on olemassa oletuksena kaksi tunnusta, admin-tunnus sekä tavallinen käyttäjätunnus. 

Admin-tilin kirjautumistiedot:
* Käyttäjätunnus: admin
* Salasana: admin

Tavallisen käyttäjätilin kirjautumistiedot:
* Käyttäjätunnus: Teppo
* Salasana: Testaaja

### Yhdistäminen tietokantaan

Tietokantaan yhdistäminen toteutetaan Web.config tiedoston kautta kohdassa
`<connectionStrings>
    <add name="TilausDBEntities" connectionString="metadata=res://*/Models.TilausDBModel.csdl|res://*/Models.TilausDBModel.ssdl|res://*/Models.TilausDBModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=_sqlserver_;initial catalog=TilausDB;persist security info=True;user id=_userid_;password=_password_;MultipleActiveResultSets=True;App=EntityFramework&quot;" providerName="System.Data.EntityClient" />
  </connectionStrings>`

Muutettavat kohdat näkyvät koodissa kursivoituina.

### Teknologiat

Tehtävässä käytetyt teknologiat jne.:
* ASP.NET MVC
* C#, Javascript, HTML + CSS (ASP.NET Razor v3.2.7)
* Bootstrap v4.5.0
* EntityFramework 6.2.0
* Microsoft Azure
* Microsoft SQL