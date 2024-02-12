# Planning week 1
** 12 Februari **
* ProjectBoard
* API analyseren
* Schetsen maken
* Taken verdelen

** 14 Februari **
* 4 designs gekozen

** 16 Februari **
* Code review
* Design review


# WHOIS API
We kunnen uit de WHOIS API verschillende data halen die ingevuld, zie:
```{
  "data": [
    {
      "id": 1,
      "name": "Joost",
      "prefix": "",
      "surname": "Faber",
      "role": [
        "squad_leader"
      ],
      "nickname": "joostf",
      "github_handle": "joostf",
      "website": "https://fdnd.nl/",
      "bio": "",
      "avatar": "",
      "email": "j.faber@hva.nl",
      "phone_number": "",
      "squad_id": 3,
      "custom": "{\r\n\"leeftijd\":50,\r\n\"werk\":\"fdnd @ hva\"\r\n}"
    }
```

De data kunnen we sorteren in exact en ambigue:

**Exact**
* ID
* Squad ID
* Role

**Ambigue:**
* Name
* Prefix
* Surname
* Github handle
* Nickname
* Website
* Bio
* Avatar
* Email
* Phone Number
* Custom

# Wat te toen
Wat we moeten doen is de data uit de api halen en weergeven op een webpagina en dit op een of andere manier overzichtelijk weergeven. We kunnen dit sorteren, op ambigue/exacte kenmerken. Het idee is ook dat je bij mensen opmerkingen/reacties kan achterlaten. 


# Teamcanvas
We hebben in Miro een teamcanvas gemaakt met het project in grote lijnen.
![image](https://github.com/rutgerkock/connect-your-tribe-squad-page/assets/114153177/5e49d8e6-86bd-4085-9d52-e9ffbbbbed4d)



