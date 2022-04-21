
## 👨🏼‍💻 Uitleg pseudo-code 
Zodra de pagina wordt geladen komen we aan bij de **Empty state**. Tijdens deze state wordt getData uitgevoed, vervolgens verandert deze state naar loading. Dat zie je terug in mijn state.js/state(loading). 

Bij de **getData** worden de fetch(data) clean(data) en store(data) uitgevoerd, daarna word de render(data) uitgevoerd en dan verandered de state naar state(loaded). 

Bij **interactie** op de pagina word je doormiddl van een (click) via router.js/handleRoute()terug verwezen naar api.js/getData. Indien er iets fout gaat bij het ophalen van de data kom je bij de state.js/state(err), dit is een foutmelding pagina.
