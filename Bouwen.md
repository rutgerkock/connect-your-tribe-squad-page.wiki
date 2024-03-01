# Project Board
We hebben deels dingen samen gedaan en deels de taken verdeeld. Om het overzicht te bewaren hebben we gebruik gemaakt van een [project board](https://github.com/users/rutgerkock/projects/3).

# Server.js
We hebben in het server bestand verschillende routes aangemaakt voor de broswer om te volgen. Met de methodes zoals get en post.

``` app.get('/search', function (request, response) { ```

``` app.get('/squad/:id', async function (request, response) { ```

Dit zijn voorbeelden van functies die we hebben gemaakt om bepaalde data te laten zien.
Hieronder onze zoekfunctie, ik zal deze uitleggen.
* We beginnen met de route bepalen, /search in dit geval.
* We halen de zoekopdracht op uit het form en halen hier de spaties uit, ook maken we de gehele opdracht naar kleine letters.
* We roepen de volledige data lijst op om die vervolgens te filteren op de zoekopdracht, dit doen we door te checken of er in de voor of achternaam van een persoon de zoekopdracht zit. Alle namen zetten we ook om oin kleine letters om de juiste resultaten te krijgen.
* Als de zoekdata leeg is krijgt de persoon een foutmelding, mits deze wordt weggeklikt of er wordt verder geklikt gaat de gebruiker terug naar de hoofdpagina.
* Als er geen personen zijn die voldoen aan de zoekdata krijgt de persoon ook een foutmelding, met dezelfde functionaliteit als de andere.
* Als er data beschikbaar is wordt die naar het search.ejs bestand gestuurd en kunnen we die daar gebruiken.

```
/*** Zoekfunctie ***/
app.get('/search', function (request, response) {
  const searchData = request.query.search.toLowerCase().trim();
  fetchJson(apiUrl + '/person').then((apiData) => {
    const filteredPersons = apiData.data.filter(person => {
      return person.name.toLowerCase().includes(searchData) || person.surname.toLowerCase().includes(searchData);
    });

    if (searchData === '') {
      return response.send(`<script>alert("Je kan niet zoeken naar niks!"); window.location.href = "/";</script>`);
    } else if (filteredPersons.length === 0) {
      return response.send(`<script>alert("Er zit niemand met '${searchData}' in de naam in squad D, E of F."); window.location.href = "/";</script>`);
    } else {
      response.render('search', {
        person: apiData.data,
        persons: filteredPersons,
        search: searchData
      });
    }
  }).catch(error => {
    console.error('Error:', error);
    response.status(500).send('Internal Server Error');
  });
});
```

# ejs-html
Nadat we de correcte data aan de correcte pagina hadden gelinkt was het tijd om die data overzichtelijk weer te geven. Dit hebben we gedaan met verschillende ejs bestanden. We gebruiken in bijna elk bestand loopjes om de data weer te geven. Een voorbeeld hiervan is ons search.ejs bestand. Wat hier gebeurt is dat er boven aan de pagina een uitgelegd wordt waar ernaar gezocht wordt. Vervolgens wordt voor elk persoon dat voldeed aan de zoekopdracht een item wordt aangemakat in een lijst met de bij behorende naam.

```
<main>
  <p> <%= "Zoekresulaten voor \'" + search + "\':" %> </p>
  <ul class="card-list">

    <% persons.forEach(person=> { %>
      <li class="card-item">
        <a href="/person/<%= person.id %>">
          <h2>
            <%= person.name + " " + person.prefix + " " + person.surname %>
          </h2>
        </a>
      </li>
      <% }) %>
  </ul>
  </main>
```