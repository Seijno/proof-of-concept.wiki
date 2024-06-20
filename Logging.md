# Logging
Hier gaat mijn progressie staan die ik maak tijdens het werken aan dit project.

## week 1

### 03-06 Kennis making 
Wij zijn als groepje naar de locatie gegaan waar we een afspraak hadden met Robert. Hier kregen we de briefing van de opdracht, daarna ben ik met een volle kop naar huis gegaan. Deze dag bestond uit analyseren.

### 04-06 Analyseren, Ontwerpen en opstart code
Als nieuwe start in dit project zijn ik en de andere van de groep begonnen aan de analyseer fase. Ik ben begonnen met de briefing (die we hadden gekregen van Robert) in de wiki gezet, daarna heb ik samen met de groep de debriefing gemaakt en opgestuurd. Na de debriefing hebben we een planning gemaakt in het project board en hebben we daarna enkele mappen gemaakt (Sitemap, Mindmap). Als laatst hebben we op school de basis code alvast klaar gelegd zodat we kunnen beginnen zodra de API klaar staat.

Zelf ben ik thuis begonnen aan bedenken voor ideeën en heb ik alvast enkele schetsen gemaakt. 

### 05-06 DB bedenken en wireframe
Grootse deel van de dag was overleggen, overleggen over de manier hoe de site zou runnen, hoeveel pagina's het nodig heeft en hoe de DB eruit moest zien. Later op de dag is de DB ontvangen en hebben we een deel kunnen instellen, helaas van de DB nog niet helemaal goed ingesteld en moeten we dit dus op een later moment afmaken. Zelf heb ik nog kunnen werken aan de telefoon [wireframe](https://github.com/Seijno/proof-of-concept/wiki/2.-Ontwerpen#wireframe) en thuis de desktop.

### 06/7-06
In deze 2 dagen heb ik een begin gemaakt aan de code en geprobeerd data te GETen, niet alles lukt maar ik maak stappen, verder heb ik de wireframe gemaakt van alle devices. Wel heb ik uiteindelijk het opstarten met code weten te lukken en zo dus gebouwd en ook het verwachte doel van week 1 gehaald.

## week 2

### 10-06
Om te beginnen met week 2 ben ik gelijk begonnen met coderen, snel kwam ik met problemen aan die ik niet wist te fixen en ben ik er omheen gaan werken voor nu.

### 11-06
Gelukkig had ik vandaag veel de kans om hulp te vragen aan docent. Zo heb ik nu een goed gestructureerde pagina structuur met maar 1 categorie pagina i.p.v voor elke categorie en sub categorie een apparte pagina.

### 12-06
Vandaag gingen ik weer samen met Lesley kijken of we mekaar konden helpen, zo vroeg ik ook nog hulp aan de docenten en alhoewel ze me een stap dichterbij kregen heb ik het nog niet kunnen maken dit hoop ik snel af te kunnen krijgen, verder heb ik wel een goede animatie erbij kunnen doen om het project meer pleasureable te maken. Ook heb ik verder moeite gestoken in de wireframes van de verschillende devices.

### 13-06
Vandaag hadden wij een sprint review met onze opdrachtgever hierbij gaf hij mij feedback over waar ik vast liep na een vraag gesteld te hebben erover en kan ik met die informatie morgen met de docenten hopelijk het probleem verhelpen, verder heb ik vandaag gewerkt aan de gedragsindicators.

## 14-06 
Het probleem met de subcategorie is eindelijk opgelost, de fout lag in dat ik de fatch deed naar een url die nog niet compleet was, zo heb ik het opgelost:
``` JS
app.get('/categorie/:id', async function(request, response) {
    fetchJson (`${subcategorie}${request.params.id}`).then((subcategorieData) => {
        response.render('categorie', {
            subcategorieItems: subcategorieData.data,
            // promptItems: promptData.data
        });
    })
  });
```
Ook heb ik de pagina op een server gezet namelijk bij Render, dit helpt voor het integreren.

## week 3

### 17-06
Vandaag heb ik aandacht besteed aan de README verder heb ik ook nog een beetje kunnen bouwen en ben ik begonnen aan de prompt pagina.

### 18-06
Vandaag ben ik verder gegaan met de bewijslast verzamelen en de gedrags indicators in te vullen.

### 19-06
Vandaag heb ik de prompt pagina en post kunnen maken en heb ik de laatste dingen aan mijn code kunnen doen voor de eindpresentatie van morgen 
(waarschijnlijk zie ik morgen weer nieuwe issues)
Interessante code:
```JS
app.get('/result', async function(request, response) {
    response.render('result', {result})
});

    // data post
app.post('/result', function(req, res) {
    const textData = req.body.textData,
    textData2 = req.body.textData2,
    fileData = req.body.fileData,
    numberData = req.body.numberData,
    dateData = req.body.dateData;
    result.push(textData, fileData, dateData, textData2, numberData);
    res.redirect(301, '/result');
    console.log(result);
  });
```
### 20-06
Vandaag had ik de eind presentatie en ben ik zeer tevreden met de reactie op mijn werk, hij heeft mij nog tips gegeven over fetchJson en heeft hij mij inspiratie gegeven met een coole developer: [Temani Afif](https://css-articles.com/) over hoe je goede achtergronden maakt.