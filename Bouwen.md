## Uitleg JS code voor de carousel
```js
let currentSlideIndex = 0;
let slides = document.getElementsByClassName("carousel-item");
let dots = document.getElementsByClassName("dot");

function showSlide() {
  for (let i = 0; i < slides.length; i++) {
    slides[i].style.display = "none";
  }
  for (let i = 0; i < dots.length; i++) {
    dots[i].className = dots[i].className.replace(" active", "");
  }
  slides[currentSlideIndex].style.display = "block";
  dots[currentSlideIndex].className += " active";
}

function changeSlide(n) {
  currentSlideIndex += n;
  if (currentSlideIndex >= slides.length) {
    currentSlideIndex = 0;
  }
  if (currentSlideIndex < 0) {
    currentSlideIndex = slides.length - 1;
  }
  showSlide();
}

function goToSlide(n) {
  currentSlideIndex = n;
  showSlide();
}

window.addEventListener('load', function() {
  let previousButton = document.querySelector(".prev");
  let nextSlideButton = document.querySelector(".next");

  previousButton.onclick = function() {
    changeSlide(-1);
  };
  nextSlideButton.onclick = function() {
    changeSlide(1);
  };

  showSlide();
});
```
we maken de 3 variabelen aan genaamd: currentSlideIndex, slides en dots.

Hierna hebben we de functie showslide(), die is verantwoordelijk voor het displayen van de juiste slide en ook de juiste bijbehorende dot,

Vervolgens de functie changeslide(n), die functie verandert de slide met als argument n, die word positief of negatief(wat 1 slide terug gaat) door het gebruik van n kunnen we berekenen dat wanneer currentSlideIndex hoger is dan de aantal slides, dat het terug gaat naar slide 1.

En als laatst hebben wij de window.addEventListener op load, die zorgt ervoor dat wanneer de pagina laad dat de vorige/volgende knoppen werken, hierbij doen wij een even listener op beide knoppen voor een click, dus als je op de previousButton klikt gaat er 1 af van de currentSlideIndex, en bij nextSlideButton komt er 1 bij de currentSlideIndex. 

En als laatst de showSlide() die called naar de 1ste slide zodat die zichzelf laat zien wanneer de pagina laad.

### Voorbeeld van de carousel:
![opera_P5glK8a0Dh](https://github.com/KaanKalmi/Redesign-Homepage-of-Caelor/assets/144000125/fcb9ca69-82b1-4e81-bc14-76d439b9ebaa)

## Uitleg mobile first
### Mobile version 11/1
<img height=400px src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/6f33360c-b130-4160-82ed-6f9c4398f59e">

### Mobile version 18/1
<img height=400px src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/1defaa25-4e7b-4b9a-83ce-217897453c6c">

### Tablet version 18/1
<img height=400px src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/2c4ded3a-fed3-48be-89c6-ee982450fe75">

### Mobile version 25/1
<img src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/dc66e14b-2d11-44a5-8bcf-93ed6b56d6d7" height=350px display=inline>
<img src="https://github.com/KaanKalmi/Redesign-Homepage-of-Caelor/assets/144000125/ec8f350d-8e2a-44cd-bb1a-f867e3470fb9" height=350px display=inline>
<img src="https://github.com/KaanKalmi/Redesign-Homepage-of-Caelor/assets/144000125/7e7b9e29-16d9-4220-b466-1bb0484b3b13" height=350px display=inline>
<img src="https://github.com/KaanKalmi/Redesign-Homepage-of-Caelor/assets/144000125/86a7eb69-0c27-4b90-a6a8-e64e07d1af03" height=350px display=inline>

### Tablet version 25/1
<img src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/dc66e14b-2d11-44a5-8bcf-93ed6b56d6d7" height=350px display=inline>
<img src="https://github.com/KaanKalmi/Redesign-Homepage-of-Caelor/assets/144000125/232afddf-004c-4c0b-887b-46b2f418a3d0" height=350px display=inline>
<img src="https://github.com/KaanKalmi/Redesign-Homepage-of-Caelor/assets/144000125/a58c174d-22dd-40e4-9f72-7f1c41a906ff" height=350px display=inline>


### Desktop version 25/1
<img src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/dc66e14b-2d11-44a5-8bcf-93ed6b56d6d7" height=350px display=inline>
<img src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/ac134968-c6e9-4faf-9442-e2a14bb0339f" height=350px display=inline>
<img src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/538b1ba6-a16e-4589-8f39-079e758aa4db" height=350px display=inline>

Zoals je ziet heb ik hier telkens een betere en betere design gemaakt voor mobile en dat vervolgens als ik tevreden was vergroot voor tablet, en uiteindelijk ook is voor pc. Hierbij maakte ik gebruik van maar 2 breakpoints op 450/768px en 1024+px.

Voorbeeld:
```css
/* || Small Screen */
footer { display: flex; flex-direction: column; justify-content: center; border-top: 1px solid var(--primary-color);}

.footer-element { padding-left: 16px; padding-right: 16px; font-size: 12px; list-style-type: none; text-decoration: none;
     & dd { margin-left: 0; line-height: 1.6em; }
     & dt { font-weight: bold; margin-bottom: .2em; text-align: center; }
     & a { color: var(--text-color); text-decoration: none; }
}

/* || Medium Screen */
@media screen and (min-width: 420px) {
    footer { flex-direction: row; }

    .footer-element { flex: auto; padding-left: 20px; padding-right: 20px; max-width: 45ch; 
     & dt { font-size: 1.2em; font-weight: bold; margin-bottom: 1em; text-align: left; }
     & dd { font-size: 12px; margin-left: 0; line-height: 1.6em; }
    }  
}

/* || Large Screen */
@media screen and (min-width: 1024px) {
    .footer-element { flex: auto; padding-left: 20px; padding-right: 20px; max-width: 75ch; 
     & dt { font-size: 20px; font-weight: bold; margin-bottom: 1em; text-align: left; }
     & dd { font-size: 16px; margin-left: 0; line-height: 1.6em; }
    }  
}
```
