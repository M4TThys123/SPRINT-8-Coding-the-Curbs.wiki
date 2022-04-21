
## 👨🏼‍💻 Uitleg pseudo-code 
Zodra de pagina wordt geladen komen we aan bij de **Empty state**. Tijdens deze state wordt getData uitgevoed, vervolgens verandert deze state naar loading. Dat zie je terug in mijn state.js/state(loading). 

Bij de **getData** worden de fetch(data) clean(data) en store(data) uitgevoerd, daarna word de render(data) uitgevoerd en dan verandered de state naar state(loaded). 

Bij **interactie** op de pagina word je doormiddl van een (click) via router.js/handleRoute()terug verwezen naar api.js/getData. Indien er iets fout gaat bij het ophalen van de data kom je bij de state.js/state(err), dit is een foutmelding pagina.

# Hoe structureer  je code

**# 1 file**
1. let & const
2. logic= de volgorde waarin de functies worden aan groeperen (eventlisteners, loading)
3. functions = ['get()', 'render()'];

**# file per ‘module’**
= [’main.js’, ‘get.js’ ‘render.js’]

**# modules**
main.js
import ... get.js
import ... render.js

```javascript
const smartzoneTable = document.querySelector('.card-wapper');

async function renderSmartzones(smartzones) {
      smartzones.forEach(smartzone => {
        // Create a HTML section
        smartzoneTable.insertAdjacentHTML('beforeend',
            `
            <section class="card">
                <img src="${smartzone.image}" alt="">
                <section class="card-discription">
                    <div class="title">
                        <h3 id="naam">${smartzone.name}</h3>
                        <span>
                            <p id="stad">${smartzone.town}</p>
                            <p id="locatie">${smartzone.location}</p>
                        </span>
                    </div>

                    <p id="omschrijving">${smartzone.description}</p>

                    <div class="card-information">
                        <ul class="flex">
                            <li>
                                <h4>Grootte:</h4>
                                <span id="grootte">${smartzone.size}</span>
                            </li>
                            <li>
                                <h4>Gebruik:</h4>
                                <span id="gebruik">${smartzone.usage}</span>
                            </li>
                            <li>
                                <h4>Tijdstip:</h4>
                                <span id="tijdstip">${smartzone.time}</span>
                            </li>
                        </ul>
                    </div>
                    
                    <div class="card-footer">
                        <h4>Functie:</h4>
                        <span id="functie">${smartzone.function}</span>
                    </div>
                </section>
            </section>
        `
        )
    })
}

```

