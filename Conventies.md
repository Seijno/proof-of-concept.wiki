# Conventies
Regels aan waar ik zelf aan houd tijdens het werken aan dit project.
## Code is in het engels. 
(dit is ook weergeven in de head area)

```HTML
<html lang="en">
```
```CSS
/* form/prompt styling */
.promptForm{
    width: 70vw;
    margin: 0 auto;
}
.formSubmit{
    width: 60vw;
    height: 2rem;
    border-radius: 15px;
    border: 1px solid var(--color-support);
    background: var(--color-accent);
    color: var(--color-nav-text);
}
```
## 4 spaties  (1 tab voor huidige laptop.)
```HTML
<main class="wrapper">
    <% items.forEach(item => {%>
        <label for="<%- item.name %>">
	    <a href="categorie/<%- item.id %>">
	        <div class="choiceMenu menuItem<%- item.id %>">
	            <p class="btnBorder"><%= item.name %></p>
	        </div>
	    </a>
	    <div class="loadHider">.</div>
        </label>
    <%}); %>
</main>
```

## Commentaar 
Zodat het duidelijk is wat er gebeurd.

```JS
    //loading prompt page with subcategorie id
app.get('/prompt/:id', async function(request, response) {
    fetchJson (`${prompt}${request.params.id}`).then((promptData) => {
        response.render('prompt', {
            promptItem: promptData.data
        });
    })
});
```
## Mobile first 
Later de media queries voor de andere devices.

```CSS
 /* desktop query */
@media (min-width: 1212px){

    .choiceMenu{
        display: inline-block;
        height: 60vh;
        width: 30vw;
        margin-left: 0;
    }
    .btnBorder{
        margin-top: 50%;
    }
    .wrapper{
        display: flex;
        justify-content: space-evenly;
    }
    .progress-container {
        display: none;
    }
}

/* tablet query */
@media (min-width: 800px){
    .logoName{
        color: var(--color-nav-text);
        margin-bottom: 3rem;
        margin-left: 0.5rem;
        margin-right: 2rem;
        display: inline-block;
        vertical-align: middle;
        /* height: 1.5rem; */
        width: 5rem;
        text-align: center;
        line-height: 1.5rem;
    }
}
/* a little adjustment for a breaking point */
@media (max-width: 1212px){
    .choiceMenu{
        height: 30vh;
        width: 70vw;
        max-width: 50rem;
    }
}
``` 

## (P)rogressive (E)nhancement
Site werkt volledig zonder client JS, enkel extra dingen worden gedaan via client js.
Site is functioneel met Node Express.js

## Layout-Shift
Layout-shift voorkom ik door een vaste minimum ruimte te geven aan de content items, hierdoor voorkom je dat tijdens het laden er misclicks kunnen geburen:
```CSS
.choiceMenu{
    display: flex;
    align-items: center;
    height: 12rem;
    width: 80vw;
    min-width: 250px;
    min-height: 250px;
    scale: 1;
    margin: 0 auto;
    margin-top: 2rem;
    margin-bottom: 1rem;
    transition: 1s ;
    opacity: 0;
    animation: fadeIn 1.5s forwards;
    background: var(--color-support);
}
```
## Client-side pleasurable
Om meer pleasurable in mijn project te stoppen heb ik 2 animaties toegevoegd:

### Upcoming items with delay

![image](https://github.com/Seijno/proof-of-concept/assets/104066080/851c520e-abe5-4846-8e3f-9591e916873e)

Hoe ik dit heb gedaan staat in het [https://github.com/Seijno/proof-of-concept/wiki/3.-Bouwen#delayed-upcoming](bouwen)
### Progress bar