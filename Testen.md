# Gebruikerstesten
Uit een gebruikerstest bleek dat het ontbreken van een light/dark mode vervelend was, dus dit hebben we toegevoegd.
Ook bleek dat de zoekfuntie moeilijk te gebruiken was omdat op veel telefoons werden er spaties of hoofdletters automatisch toegevoegd aan de zoekopdracht, waar je vervolgens geen resultaten op kreeg. Dit hebben we verholpen door spaties en hoofdletters uit de zoekopdracht te halen waar uiteindelijk de data mee gefitlerd wordt. Zie:

```
  const searchData = request.query.search.toLowerCase().trim();
  fetchJson(apiUrl + '/person').then((apiData) => {
    const filteredPersons = apiData.data.filter(person => {
      return person.name.toLowerCase().includes(searchData) || person.surname.toLowerCase().includes(searchData);
    });
```