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

En tenslotte de lighthouse test, waar we nog enkele dingen moeten veranderen.
https://private-user-images.githubusercontent.com/144004887/308986459-59f054aa-85e6-4b78-b59b-ecf944a1c307.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MDkyODE5NTQsIm5iZiI6MTcwOTI4MTY1NCwicGF0aCI6Ii8xNDQwMDQ4ODcvMzA4OTg2NDU5LTU5ZjA1NGFhLTg1ZTYtNGI3OC1iNTliLWVjZjk0NGExYzMwNy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzAxJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMwMVQwODI3MzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT04OTdkNjk0N2I4MjU1YjM5MTI1NDc5NTAwNjc1N2VhNzcwZTFlOGFhNmYxMWEyODhiYmY1NTFlNTg1YzYwMzVkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.gL0MciWT5HR76rzCmjaNuHdVwDpahiLBiOsC5gtbLkw