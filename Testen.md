# Gebruikerstesten
Uit een gebruikerstest bleek dat het ontbreken van een light/dark mode vervelend was, dus dit hebben we toegevoegd. We hebben dit gedaan met een prefers-color-scheme media query zodat de gebruiker bij het inladen al op de door de browser op het apparaat ingestelde thema zit en niet nog hoeft te wisselen.

```
@media (prefers-color-scheme: light) {
  body {
    background-color: #ffffff;
    color: #333333;
  }

  details {
    background-color: #5f5f5f;
    color: #ffffff;
  }
}
```

Ook bleek dat de zoekfuntie moeilijk te gebruiken was omdat op veel telefoons werden er spaties of hoofdletters automatisch toegevoegd aan de zoekopdracht, waar je vervolgens geen resultaten op kreeg. Dit hebben we verholpen door spaties en hoofdletters uit de zoekopdracht te halen waar uiteindelijk de data mee gefilterd wordt. Zie:

```
  const searchData = request.query.search.toLowerCase().trim();
  fetchJson(apiUrl + '/person').then((apiData) => {
    const filteredPersons = apiData.data.filter(person => {
      return person.name.toLowerCase().includes(searchData) || person.surname.toLowerCase().includes(searchData);
    });
```
# Lighthouse
En tenslotte de lighthouse test, waar we nog enkele dingen moeten veranderen.

![image](https://github.com/rutgerkock/connect-your-tribe-squad-page/assets/114153177/d174653f-50db-4e43-818c-a1a248776077)
