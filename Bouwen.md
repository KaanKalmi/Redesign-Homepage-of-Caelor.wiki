### Uitleg JS code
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

### Mobile version 11/1
<img height=400px src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/6f33360c-b130-4160-82ed-6f9c4398f59e">

### Mobile version 18/1
<img height=400px src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/1defaa25-4e7b-4b9a-83ce-217897453c6c">

### Tablet version 18.1
<img height=400px src="https://github.com/KaanKalmi/the-startup-responsive-interactieve-website/assets/144000125/2c4ded3a-fed3-48be-89c6-ee982450fe75">
