# Verslag per week
## Week 4

### Wat heb ik deze week gedaan per competentie?
Deze week ben ik vooral bezig geweest met het setuppen voor het eindproduct. Dit betekent dat ik heb geprobeerd een connectie te leggen tussen Visual Studio Code en Github, ik heb hier eerst ChatGPT voor gevraagd, die suggereerde een extension van VS Code. Dit lukte niet want kon niet de juiste extension vinden. Later kwam ik uit op Github Desktop. Dit werkte wel en maakte het mogelijk voor mij om de boilerplate code en een standaard formulier op de Github te zetten.

In de code die ik heb geüpload naar Github, zit ook een connectie naar de database in MongoDB. Dit had ik in de les gedaan, dit lukte me best snel, ik zag al snel hoe de code die we van school hebben gekregen overeenkwam met de code die MongoDB vertelde om die connectie te leggen. Ik moest alleen even zoeken in MongoDB naar de juiste gegevens van de gebruiker, heb dit nagevraagd bij de docent. Daarna lukte connectie

In de code voor github zat ook de gitignore, hier was ik heel voorzichtig mee. Ik wilde namelijk niet per ongeluk gegevens van de .env op de github zetten. Ik heb hiervoor eerst het geupload met gewoon wat random waardes zodat de echte waardes nooit op github zouden komen. Nadat ik zag dat de .env goed wordt uitgezet door de .gitignore, kon ik de juiste gegevens bij mezelf invullen. Ook heb ik de gitignore in eerste instantie automatisch laten generen door github en gecheckt of hier ook de juiste onderdelen in staan voor onze eigen doeleinden.

Ik heb onderzoek gedaan naar hoe ik een connectie kan leggen tussen Visual Studio en de MongoDB database

Als team eisen opgesteld, ik kwam met idee om MSCW daarop te gebruiken


### Welke hulpvragen heb ik?
* Ik zou hulp kunnen gebruiken om de waardes van een formulier door te sturen naar de database in MongoDB 

### Welke feedbackvragen heb ik?
* Is het handig dat ik de .env-example in de github heb staan en dat teamleden dan alleen de waardes even hoeven in te vullen

### Welke feedback heb ik ontvangen?
* Karina: "Ik vind dat je heel goed communiceert wat je aan het doen bent"
* Quirine: "Goed dat je op deze manier een basis hebt opgezet"
Voor Mongo connectie misschien externe hulp nodig.

### Persoonlijke notitie 
* Project bord in Github vullen met taken

## Week 5

### Wat heb ik deze week gedaan per competentie?
Deze week heb ik gewerkt aan de connectie tussen Visual Studio code en MongoDB. Het is me gelukt om via een formulier gegevens in te vullen en deze terug te zien in een MongoDB database. Ik liep eerst vast maar dat kwam doordat MongoDB niet alle IP adresses toeliet, docent had geholpen. De rest van het registreren en inloggen was me gelukt door middel van ChatGPT.
Gecheckte bronnen:
* Hulp met formulier: https://stackoverflow.com/questions/73130775/does-the-name-and-id-need-to-be-the-same-in-a-html-form-input
* Soorten input types: https://www.w3schools.com/html/html_form_input_types.asp
* Proberen connecten met MongoDB: https://stackoverflow.com/questions/68461978/how-do-i-post-the-contents-of-a-form-to-mongodb-using-js-node-and-express

Ik heb deze week ook gewerkt aan wat extra dingen die te maken hebben met het inloggen en registreren. ChatGPT kon me snel helpen met het er voor zorgen dat elk email adres uniek is door te checken of een ingevuld email adres al in de database staat.
ChatGPT kon me alleen minder goed helpen bij het ervoor zorgen dat de gebruiker zijn naam kan veranden. De code die hij gaf werkte bij mij niet en gaf mij een error. Na wat onderzoek ben ik op een website gekomen van MongoDB zelf en heb daar wat code gevonden. Ik heb de 2 stukken code gecombineerd en nu werkt het. <br>
updateOne: https://www.mongodb.com/docs/drivers/node/current/usage-examples/updateOne/

Code van ChatGPT: <br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/2d2cf9cb-5809-4a89-9267-02b493453d9f)

Combinatie code: <br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/9a2df16e-a7d4-4216-bd45-d65d4bde547d)

### Welke hulpvragen heb ik?
* Ik heb op het moment nog niet met iets nieuws begonnen, maar misschien wat hulp bij inlogsessies

### Welke feedbackvragen heb ik?
* Vinden jullie het fijner om eerst backend onderdelen te hebben om daar de frontend op te maken, of juist andersom?

### Welke feedback heb ik ontvangen?
* Mischa: Het verschilt per situatie van of de backend of frontend handiger is om eerst te doen. 
* Karina: "Ik vond het fijn dat je iets liet weten van waar je aan heb gewerkt, dan blijft de rest up to date"
* Quirine: "Fijn dat ik ook die praktische vragen stel"



## Week 6
### Wat heb ik deze week gedaan per competentie?
Ik ben deze week begonnen met het er voor zorgen dat de wachtwoorden gehasht worden, dit met behulp van ChatGPT
Daarna heb ik gewerkt aan het maken van sessions, dit onder andere met hulp van ChatGPT maar ook van de website:
https://expressjs.com/en/resources/middleware/session.html

Ik heb ook gewerkt aan het opzetten van de profielpagina, dus ervoor zorgen dat hij alleen bereikt kan worden als de persoon is ingelogd en dat er gegevens op de profielpagina te zien zijn.

Het is me niet gelukt om een profielfoto toe te voegen. ChatGPT vertelde dat ik daar multer voor moest gebruiken, maar ik bleef maar tegen errors oplopen en voor me gevoel was er een makkelijkere manier. Dus daar ga ik later nog naar kijken.
Ik heb er op de donderdag nog naar gekeken, nu lukte het wel. Ik heb elke keer mijn code goed gecheckt en elke error steeds gevraagd aan ChatGPT, het lukt nu om afbeeldingen toe te voegen, op te laten slaan in de database en weer te laten zien op de profielpagina

### Welke hulpvragen heb ik?
* Het zou handig zijn als de API het komende weekend zou werken, want dan heb ik nog tijd om de favorieten pagina te maken. Het is voor mij namelijk makkelijker als dat eerst geregeld is zodat ik geen placeholder cards zelf hoef te maken.

### Welke feedbackvragen heb ik?
* Wat vinden jullie van mijn manier van werken, hebben jullie dingen die ik zou moeten veranderen?

### Welke feedback heb ik ontvangen?
* Quirrine: "Ik vind dat je chill werkt, wat fijn werkt in groepsverband. En het is fijn dat je gewoon laat weten waar je mee bezig bent, en of iets weel of niet lukt. Keep up the good work!"
* Karina: "Ik vind dat ik altijd bij je terecht kan als ik vragen heb, dat je dan ook meteen onderzoek gaat doen als dat mogelijk is. Dat je goed mogelijkheden afweegt."


## Week 7
### Wat heb ik deze week gedaan per competentie?
Ik heb deze week gewerkt aan het toevoegen en het verwijderen van favorieten in de database. Hier had ik veel moeite mee. Ik had eerst veel met ChatGPT gedaan, maar kwam daar niet uit. Ik kwam erachter dat het inladen van de favorieten namelijk waarschijnlijk niet lukte omdat hij te veel requests tegelijk deed en daardoor vast liep. Ik heb geprobeerd dit op te lossen met de module "limiter" en "node-cache", maar deze snapte ik te weinig waardoor ik de code niet goed begreep en daardoor niet goed kon aanpassen. Ik had wat gegoogled en kwam op deze stackoverflow pagina terecht:
<br>
https://stackoverflow.com/questions/39256689/how-to-slow-down-this-node-looping-http-request <br>
Deze gebruikte setTimeOut om wat meer tijd te gunnen tussen de requests. Met wat hulp van ChatGPT kwam hier een functie uit die ervoor zorgde dat het daarna wel werkte. <br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/a3fd0b6d-7ead-4a3f-a985-9f94611fd91e) <br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/67363ec6-e351-4be4-a42a-0b6105d8fd2c)

Ik had alleen nog steeds problemen met het verwijderen van de favorieten. Hij verwijderde wel uit de database, maar het lukte niet om de pagina te herladen waar de gebruiker zich op dat moment al bevindt. Uiteindelijk was het gelukt met behulp van de volgende link:
https://stackoverflow.com/questions/15825333/how-to-reload-current-page-in-express-js

Ik heb deze week ook gewerkt aan het laten zien van de profile afbeelding op elke pagina als een klein icoontje binnen de profielknop rechtsboven in het scherm. Aangezien dit dan bij elke route steeds meegegeven moet worden leek het me handig om dit via een functie te doen die ik elke keer opnieuw kan aanroepen. Dit zou namelijk veel regels code schelen. <br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/3fef5a9b-6edd-48e8-9843-92a42dd3baa5)

Ik heb ook nog gewerkt op de vrijdag ochtend aan het stylen van de error pagina. Hier had ik wel een ander fontawesome icon voor gebruikt. Voor de rest heb ik de navigatiebalk gefixt qua functionaliteit en gekopieerd naar elke template.


### Welke hulpvragen heb ik?
Aangezien ik niet veel ervaring met de API zelf heb, en Karina wel, leek het me handig dat als we een paar van de events in onze database willen opslaan als backup, dat we daar dan samen naar gaan kijken.

### Welke feedbackvragen heb ik?
Wat vinden jullie van de huidige stijl van de error pagina en de vervanging van het fontawesome icoontje.

### Welke feedback heb ik ontvangen?
Leuk icoontje
* Karina:"Je bent super actief, misschien soms teveel. Je bent altijd bezig met het project. Ik vind het goed dat je altijd deelt waarmee je bezig bent, je staat altijd klaar om te helpen. Geeft uitgebreid feedback. Goed dat je altijd een taakverdeling maakt tussen backend en frontend"
* Mischa: "Reageert snel en staat altijd klaar om te helpen"
* Querine: "Laat altijd weten waarmee je bezig bent, je ziet dat je het ook leuk vind om aan te werken. Chill dat je altijd zegt dat je beschikbaar bent en dat we vragen kunnen stellen."

## Week 8
### Wat heb ik deze week gedaan per competentie?
Ik heb deze week gewerkt aan het proberen te verbetern van de buttons. Ik heb geprobeerd de CSS zo op te stellen dat je de class "button" aan het element kan geven en dat de styling dan altijd klopt, ook als er een img of i element in staat.
<br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/c24bf545-8d78-48f2-ab95-53aaddeae5f3)
<br>
Daarbuiten heb ik ook gewerkt aan het verbeteren van de like button. In eerste instantie werkte de knoppen alleen door op de homepagina te liken en dan bij de profiel pagina weer te disliken, maar dan kon je dus nooit op de homepagina weer disliken. Ik heb de 2 routes samengevoegd naar een gecombineerd route, alleen werkte dit dan nog steeds niet voor de profiel pagina, dus daar gebruik ik dan nog wel de dislike route.
<br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/6693f485-593a-4012-8f49-b13a575ec45e)
<br>
Ik heb ook een nieuwe route aangemaakt voor de error page, dit ging eerst steeds handmatig, maar het leek me handiger om hier een aparte route voor te maken omdat het dan beter zou werken met de navigatiebalk van die pagina, hij moest namelijk het variabel van IsLoggedIn meekrijgen voor bepaalde knoppen in de nav. Door hiervoor 10 regels code toe te voegen scheelde het ongeveer 45 regels code voor de complete server.js <br>
Hoe we eerst de errors deden: <br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/60c38e00-02e1-435d-ab3b-f210f14d5c9c)<br>
Hoe we ze nu doen: <br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/c30bb428-141a-4492-aaa1-434e8cb40b47) <br>
![image](https://github.com/quirinezonneveld/bloktech_team2/assets/143947718/e10c9a08-a597-4a0a-b624-5a1ce5a46b6e)

Deze week heb ik ook nog veel geholpen met het oplossen van merge conflicts en bugs in het algemeen bij teamgenoten. Ik heb ook de ReadMe geschreven op de woensdag. Ik had even aan ChatGPT gevraagd wat er gebruikelijk is om in een README te zetten in combinatie met die informatie van deze link: <br>
https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/

Nadat ik de kopjes had met wat hulp voor markdown van ChatGPT, heb ik zelf de informatie gevuld binnen de kopjes.
Ook heb ik de wiki gevuld over de manier van ons github gebruik en het competentieverslag ingevuld

