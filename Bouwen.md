# Bouwen

Tijdens het maken van de eerste versie van de carousel/slideshow, kwam ik achter een aantal problemen, hierbij heb ik bronnen gebruikt als css-tricks, mdn, github copilot chat en kevin powell. De JavaScript Code van [Commit 50](https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/commit/3fba4e363146a6c505bcfcff3e4dc588cac34f0b) heb ik geschreven en verbetert d.m.v Github Copilot chat. De uitleg dat gegeven werd was als volgt:

> Here's a breakdown of the code:
> * slideIndex is a global variable that keeps track of the current slide.
> * updateSlide(slideIndex) is called initially to set up the first slide.
> * plusSlides(n) is a function that changes the current slide by n slides. If n is positive, it goes forward; if n is negative, it goes backward. It then calls updateSlide with the new slideIndex.
> * currentSlide(n) is a function that sets the current slide to the nth slide. It then calls updateSlide with the new slideIndex.
> * updateSlide(n) is a function that updates the slideshow to display the nth slide and hide all others. It also updates the navigation dots to reflect the current slide.
> * It first gets all the slides and dots elements from the DOM and converts them into arrays.
> * It then adjusts slideIndex if it's out of bounds. This is done using the modulo operator (%) to wrap slideIndex around to the start or end of the slides array as necessary.
> * It then hides all slides and deactivates all dots by looping through the slides and dots arrays and setting their styles and classes appropriately.
> * Finally, it displays the current slide and activates the corresponding dot by setting their styles and classes.

### Mobile version 11/1
![image](https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/6f33360c-b130-4160-82ed-6f9c4398f59e)
