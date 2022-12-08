# Gsap

```js
import gsap from "gsap";
import ScrollTrigger from "gsap/ScrollTrigger";
```
Gsap wordt geïmporteerd en een plugin wordt geïmporteerd. ScrollTrigger is ervoor dat de animatie het gaat doen wanneer de selected item in de viewport is. 

```js
gsap.registerPlugin(ScrollTrigger);
const animation = gsap.timeline();
```
Gsap heeft ook een timeline. Dat kan je meerdere animaties maken die automatisch op elkaar wordt afgestemd. 

```js
function iconAnimate(element) {}
```
Animaties dat iets moet doen met data wordt in een functie gezet en geplaatst bij de functions die de data op beeld tonen. Dit is omdat De animatie moet wachten op de data voordat hij er iets mee kan doen. 