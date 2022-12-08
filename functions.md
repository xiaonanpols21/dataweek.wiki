# Functions-data.js

```js
// Get header images
function dVisuals(visualsBts, visualsHs) {
    const imgBts = document.querySelector("#h-img-bts");
    const imgHs = document.querySelector("#h-img-hs");

    imgBts.src = visualsBts[1].url;
    imgHs.src = visualsHs[0].url;
};
```
Maak variables van de images in html en selecteer ze dan. Dan pak je de variables en doe je .src om de link te veranderen. 

```js
// Tracks
function dTracks(sliceTrackBts, sliceTrackHs) {
    const galBts = document.querySelector("#galBts");
    const galHs = document.querySelector("#galHs");

    // ForEach tracks BTS
    sliceTrackBts.forEach(item => {
        const img = item.track.album.coverArt.sources[0].url;
        const name = item.track.name;
        const artist = item.track.artists.items[0].profile.name;

        const html = 
        `<article>
            <img src="${img}" alt="${name}">
            <h4>${name}</h4>
            <p>${artist}</p>
        </article>`;
        galBts.insertAdjacentHTML("beforeend", html);
        // Web API, insertAdjacentHTML is om het te tonen in de galBts of galHs. Beforeend betekend: Before the end of the element (last child), W3Schools https://www.w3schools.com/jsref/met_node_insertadjacenthtml.asp
        g.trackAnimate(html);
    });

    // ForEach tracks Harry Styles
    sliceTrackHs.forEach(item => {
        const img = item.track.album.coverArt.sources[0].url;
        const name = item.track.name;
        const artist = item.track.artists.items[0].profile.name;

        const html = 
        `<article>
            <img src="${img}" alt="${name}">
            <h4>${name}</h4>
            <p>${artist}</p>
        </article>`;
        galHs.insertAdjacentHTML("beforeend", html);
        g.trackAnimate(html);
    });
};
```
De containers waarin de content moet komen wordt aangeroepen. Dan pak je de data en doe je een foreach. Je maakt variables van de elementen die anders moeten. In de variable html zijn `` gebruikt daarvoor. In de foreach is er een trackAnimate toegevoegd die gemaakt is met Gsap in een andere file. De animaties worden in beide foreach gedaan zodat ze gelijk afspelen ipv dat het begint bij BTS en eindigt met Harry Styles. 

## Icon
```js
// Listeners show icons
function dListeners(iconsAmountBts, iconsAmountHs) {
    const listenersBts = document.querySelector(".icon article:first-of-type");
    const listenersHs = document.querySelector(".icon article:last-of-type");

    // ForEach Listeners BTS
    iconsAmountBts.forEach(item => {
      const html = `<i class="fa-sharp fa-solid fa-person-dress bts-icon"></i>`;
      listenersBts.insertAdjacentHTML("beforeend", html);
      g.iconAnimate(html);
    });

    // ForEach Listeners BTS
    iconsAmountHs.forEach(item => {
        const html = `<i class="fa-sharp fa-solid fa-person-dress hs-icon"></i>`;
        listenersHs.insertAdjacentHTML("beforeend", html);
        g.iconAnimate(html);
    });
};
```
De containers waar de icons in moeten wordt aangeroepen. Er wordt een foreach gemaakt. Hij pakt de data van iconsAmount. En iconsAmount is een array van allemaal losse cijfers. Dan kan zo meerdere icons geplaatst worden door aantal cijfers van de array. In allebei de foreach is er een animatie toegevoegd. Dit zorgt ervoor dat de icons 1 voor 1 in beeld komen. 

## Listeners tooltip
```js
// Listeners tooltip
function dListTooltip(names, listeners) {
    const nameBts = document.querySelector("#bts-tooltip h3");
    const nameHs = document.querySelector("#hs-tooltip h3");

    const amountBts = document.querySelector("#bts-tooltip h4");
    const amountHs = document.querySelector("#hs-tooltip h4");

    nameBts.textContent = names[0];
    nameHs.textContent = names[1];

    amountBts.textContent = listeners[0];
    amountHs.textContent = listeners[1];

    // Gsap
    gsap.registerPlugin(ScrollTrigger);
    gsap.from(amountBts, {
        textContent: 0,
        duration: 4,
        ease: "Power1.easeIn",
        snap: { textContent: 1 },
        scrollTrigger: "#bts-tooltip h4"
    });

    gsap.from(amountHs, {
        textContent: 0,
        duration: 6,
        ease: "Power1.easeIn",
        snap: { textContent: 1 },
        scrollTrigger: "#hs-tooltip h4"
    });
};
```
Er is een soort tooltip gemaakt met naam van artiest, aantal streams. Daar moeten variables worden gemaakt en dan moet de tekst veranderd worden met textContent door de juiste data. Er is een animatie toegevoegd in deze functie. Doordat deze animatie in een functie staat moet de registerplugin aangeroepen worden. De animatie begint pas als de section in beeld is. Er is een countup van de getallen. Het zijn 2 verschillende omdat het mij leuk leek dat BTS hun cijfers eerder stoppe dan die van Harry omdat Harry meer heeft. 

## Export
```js
export {
    dVisuals,
    dTracks,
    dListeners,
    dListTooltip
}
```
Deze functies moeten worden geëxporteerd zodat ze het gaan doen omdat de html alleen is gelinkt aan main.js