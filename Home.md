### Tervetuloa TilausDB-webapp wikiin!

TilausDB Webapp on koulun harjoitustyönä toteutettu yksinkertainen tietokantasovellus CRUD-toiminnoilla. Tietokanta on suunniteltu pääosin kurssin järjestäneen oppilaitoksen kautta.

Projekti sisältää seuraavat perusosat ja toiminnallisuudet:
* TilausDB tietokantamalli
* Etusivu, yritystietosivu, yhteystietosivu ja karttasivu
* Kirjautumissivu
* Tietokannan hallintasivut kaikille tauluille (paitsi Henkilot-taulu), vaatii kirjautumisen
* Admin-oikeuksilla mahdollisuus hallita sovelluksen käyttäjätilejä

Websovellus on julkaistu azureen osoitteeseen [https://webapptilausdb20200607182528.azurewebsites.net/](https://webapptilausdb20200607182528.azurewebsites.net/)

### Sovelluksen käyttöönotto

Lataa sovelluksen tiedostot tietokoneelle. Avaa sln-tiedosto Visual Studiossa tmv. kehitysympäristössä ja aja sovellus.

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

App_Start kansion BundleConfig.cs tiedostossa voi määritellä projektissa käytettävät tyyli-, script yms. tiedostot. Projektin Bootstrap teemana on käytetty [Bootswatchin Materia teemaa](https://bootswatch.com/materia/). BundleConfigissa määritelty Site.css yliajaa tässä projektissa käytössä olevan bootstrapMateria.css tiedoston tyylit, joten Site.css määrityksiä muuttamalla voidaan projektiin tuoda teemasta poikkeavia tyylejä. Css-tiedostot sijaitsevat projektin Content kansiossa. Javascript tiedostot sijaitsevat projektin Scripts-kansiossa.

Projektin juurikansiossa sijaitsevassa Web.config tiedostossa määritellään projektin riippuvuudet ja lisäksi yhteydet tietokantaan kohdassa <connectionStrings> (Katso kohta "yhdistäminen tietokantaan").

Views-kansiossa sijaitsevassa _ViewStart.cshtml -tiedostossa määritellään sovelluksen käynnistyksen yhteydessä avattava näkymä. Oletuksena aloitukseen on määritelty Views/Shared kansiossa sijaitseva _Layout.cshtml tiedosto. _Layout.cshtml -tiedosto sisältää sovelluksen toistuvat päämuotoilut kuten esim. navigointipalkki ja footer. Navigointipalkkissa olevaan tietokannan hallintatyökalut listaavaan alasvetovalikkoon on lisätty tarkistus, jossa varmistetaan, onko sisään kirjautunut käyttäjä admin-tunnuksella. Jos on, alasvetovalikkoon lisätään vielä linkki käyttäjätilien hallintaan. Tarkistus on kovakoodattu seuraavasti:

`@if (Session["Kayttajatunnus"] != null && Session["Kayttajatunnus"].ToString() == "admin")
                        {
                            <div class="dropdown-divider"></div>
                            <a class="dropdown-item" href="/Kayttajat/Index">Käyttäjätilit</a>
                        }` 

### Tietokannan rakenne

Projektissa käytetty tilausDB tietokanta on rakennettu seuraavasti:
* Asiakkaat FK_Asiakkaat_Postitoimipaikat
* Kayttajat 
* Postitoimipaikat
* Tilaukset FK_Tilaukset_Asiakkaat, FK_Tilaukset_Postitoimipaikat
* Tilausrivit FK_Tilausrivit_Tilaukset, FK_Tilausrivit_Tuotteet
* Tuotteet

Tietokanta sisältää myös Henkilot-taulun, joka ei kuitenkaan ole käytössä tässä projektissa.

### Kontrollerit

Kontrollerit sijaitsevat projektin Controllers-kansiossa. Projektiin on luotu erillinen kontrolleri kaikille muille tietokantatauluille paitsi Henkilot-taululle.

**HomeController**

Toimii projektin oletuskontrollerina, joka käynnistyy sovelluksen käynnistyksen yhteydessä ja ohjaa sovelluksen etusivulle. HomeController on vastuussa Etusivun lisäksi yritys-, yhteystieto- ja karttasivunäkymän toiminnoista. Lisäksi HomeControllerissa on määritelty sisään- ja uloskirjautumisen tarkistukset.

Autentikaatio / autorisointi on toteutettu metodissa Authorize

`[HttpPost]
        public ActionResult Authorize(Kayttajat LoginModel)
        {
            TilausDBEntities db = new TilausDBEntities();

            //Haetaan käyttäjän / Loginin tiedot annetuilla tunnustiedoilla tietokannasta LINQ-kyselyllä
            var LoggedUser = db.Kayttajat.SingleOrDefault(x => x.Kayttajatunnus == LoginModel.Kayttajatunnus && x.Salasana     == LoginModel.Salasana);

            if(LoggedUser != null)
            {
                ViewBag.LoginMessage = "Sisäänkirjautuminen onnistui";
                ViewBag.LoggedStatus = "In";
                Session["Kayttajatunnus"] = LoggedUser.Kayttajatunnus;

                return RedirectToAction("Index", "Home"); // Tässä määritellään, mihin onnistunut kirjautuminen johtaa --> Home/Index
            }
            else
            {
                ViewBag.LoginMessage = "Sisäänkirjautuminen epäonnistui";
                ViewBag.LoggedStatus = "Out";
                LoginModel.LoginErrorMessage = "Tuntematon käyttäjätunnus tai salasana";

                return View("Login", LoginModel);
            }
        }`

Uloskirjautuminen on toteutettu logout() metodilla.

`public ActionResult LogOut()
        {
            Session.Abandon();
            ViewBag.LoggedStatus = "Out";

            return RedirectToAction("Index", "Home"); // Uloskirjautuminen ohjaa pääsivulle
        }
    }`

**KayttajatController**

KayttajatController on vastuussa käyttäjätilien hallintanäkymästä. KäyttäjätControllerin kutsuminen ohjaa KayttajatControllerin etusivulle, jossa on listattuna tietokannassa olevat käyttäjätilien tiedot sekä painikkeet uusien käyttäjätilien luomiseksi, olemassa olevien muokkaamiseksi ja poistamiseksi. KayttajatControllerin kaikkiin toimintoihin on lisätty kovakoodattu tarkistus, että kirjautunut käyttäjä on admin. Mikäli sovellukseen on kirjautunut jokin muu, kuin admin-tunnus, ohjaa Controller takaisin kirjautumissivulle, jotta käyttäjätilien hallintaan ei pääse käsiksi kirjoittamalla manuaalisesti osoittepalkkiin käyttäjätilien hallintasivun.

Esimerkkikkoodi KayttajatControllerin käyttäjätilien muokkaukseen käytettävästä Edit() metodista:

`[HttpGet]
        public ActionResult Edit(int? id)
        {
            if (Session["Kayttajatunnus"] == null || Session["Kayttajatunnus"].ToString() != "admin") return RedirectToAction("login", "home");

            if (id == null) return new HttpStatusCodeResult(HttpStatusCode.BadRequest);

            Kayttajat kayttajat = db.Kayttajat.Find(id);

            if (kayttajat == null) return HttpNotFound();

            return View(kayttajat);
        }

        [HttpPost]
        [ValidateAntiForgeryToken]
        public ActionResult Edit([Bind(Include = "KayttajaId, Kayttajatunnus, Salasana")] Kayttajat kayttajat)
        {
            if (Session["Kayttajatunnus"] == null || Session["Kayttajatunnus"].ToString() != "admin") return RedirectToAction("login", "home");

            if (ModelState.IsValid)
            {
                db.Entry(kayttajat).State = EntityState.Modified;
                db.SaveChanges();
                return RedirectToAction("Index");
            }

            return View(kayttajat);
        }`

**Muut Kontrollerit**

Muita kontrollereita ovat AsikkaatController, PostitoimipaikatController, TilauksetController, TilausrivitController ja TuotteetController, joista jokainen on vastuussa vastuualueensa taulujen näkymistä ja CRUD-toiminnoista. Muuten kontrollerien sisältö ja toiminnot vastaavat KayttajatControllerin sisältöä lukuun ottamatta admin-käyttäjän tarkistusta.

### Mallit

Projektin Models-kansio sisältää kaikkien projektin tietokantataulujen mallit sekä tietokantataulujen suhteita ja sisältöjä esittävän diagrammitiedoston. Mallit sisältävät projektissa tarvittavat getterit ja setterit. Lisäksi Kayttajat.cs tiedosto sisältää tietojen muokkaukseen vaadittavien kohtien määrittelyt.

Esimerkki Kayttajat.cs mallista:
`public partial class Kayttajat
    {
        public int KayttajaId { get; set; }
        [Required(ErrorMessage = "Anna käyttäjätunnus!")]
        public string Kayttajatunnus { get; set; }
        [DataType(DataType.Password)]
        [Required(ErrorMessage = "Anna salasana!")]
        public string Salasana { get; set; }
        public string LoginErrorMessage { get; set; }
    }`

### Näkymät

Kaikkien kontrollerien näkymät löytyvät projektin Views kansion sisältä. Kaikkien CRUD-toimintojen näkymät (Index.cshtml, Create.cshtml, Edit.cshtml, Delete.cshtml) ovat ulkoasultaan pääosin samanlaisia pois lukien Tuotteet-taulun etusivu, jossa tiedot on esitetty taulukon sijaan tuotekortteina. HomeController sisältää näkymät Index.cshtml, Contact.cshtml, Map.cshtml, About.cshtml sekä Login.cshtml.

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
* C#, Javascript, HTML + CSS 
* ASP.NET Razor v3.2.7
* Bootstrap v4.5.0
* EntityFramework 6.2.0
* Microsoft Azure
* Microsoft SQL

### Testaaminen

Käyttäjätilien autorisoinnin testaaminen suoritettu mm. kokeilemalla kirjautumista ja tarkistamalla, että oikeat toiminnot on saatavilla oikeille tileille (käyttäjätilien hallinta näkyy pelkästään admin-tilille) sekä tulostamalla konsoliin kulloinkin voimassa oleva autorisointi/käyttäjä. Jokaisen taulun osalta tarkistettu sovellukselle tuotujen tietojen vastaavuus tietokannan tietoihin. Tarkistettu myös jokaisen toiminnon osalta (uuden luonti, muokkaus ja poistaminen), että muutos tapahtuu todellisuudessa myös tietokannassa. Tarkastettu erilaisten syötteiden antaminen CRUD-toimintoihin liittyviin tietokenttiin. Uloskirjautumisen yhteydessä tarkastettu, että hallintatyökalut eivät ole enää saatavilla. Svoelluksen toimintaa testattu myös mobiililaitteilla.

### TODOS & BUGS

Toiminnallisia virheitä ja puutteita:
* Asiakasta poistettaessa täytyy ensin poistaa asiakkaaseen liitoksissa olevat muissa tauluissa olevat rivit
* Tilauksia luodessa ja muokattaessa syötteen validointi päivämäärätiedoille ja virheenkäsittely puuttuu. Väärässä muodossa annettu päivämäärä tuottaa virheen.
* Käyttäjätilit taulusta on mahdollista poistaa myös kaikki admin tilit, jolloin uutta ei voi luoda sovelluksen kautta suoraan.
* Eri käyttäjätileille ei ole erikseen määritelty rooleja. Käyttäjän autorisointi on kovakoodattu siten, että ainoastaan käyttäjätunnuksella "admin" saadaan tietyt toiminnot käyttöön. Tämän vuoksi ei ole mahdollista luoda toista admin-tasoista käyttäjätunnusta ilman, että muokkaa myös tarvittavien toimintojen autorisaatiotarkistusta. Tulisi lisätä roolit käyttäjille ja lisätä autorisointeja sen perusteella.
* Kommenttien lisääminen koodiin
* Automaattisten testien lisääminen projektiin