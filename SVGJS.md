# Arbeit mit SVG und JavaScript

## Beispiele Websites, die SVG nutzen
* https://www.pola.com/wecaremore/
* https://meplace.co/
* https://miki.ch/
* https://weprofit.global/


## Tutorial 
* <a href="https://css-tricks.com/using-svg/" target="_top">[Artikel] SVG in HTML </a>
* <a href="https://www.mediaevent.de/tutorial/svg-javascript.html">[Artikel] SVG und JavaScript </a>

## CSS Attribute über JavaScriot steuern

## Simples Beispiel
SVG Code, wichtig jedes Element hat seine eigene, eindeutige id, die im Dokument nur einmal vorkommen darf, hier `id="sun"`
```html
    <svg id="visual" viewBox="0 0 900 600" width="900" height="600" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1">
        <circle id="sun" r="200" pathLength="60" cx="450" cy="300" fill="rgb(200,0,0)" opacity="1"/>
    </svg>
```
Code für den Button, auch er hat eine id, das erleichtert den Zugriff.
```html
 <button id="showHideButton" class="btn btn-success btn-ghost">Show/Hide Sun</button>
```

Zugriff über JavaScript, über das Document Object Model wird auf das Element zugegriffen und die Darstellung des Elements wird in einer Variable gespeichert:
Beachte, die eindeutige id wird der Funktion `document.getElementById` übergeben.

```js
const sun = document.getElementById('sun');
```
Click Aktion abfangen, Aktion auslösen, Verändern von CSS Eigenschaften.
```js 
// Event listeners for buttons
        showHideButton.addEventListener('click', () => {
            if (sun.style.display === 'none' ) {
                sun.style.display = 'block';
            } else {
                sun.style.display = 'none';
            }
        });
```

## Fertiges Beispiel auf Github
https://github.com/digitalideation/dipro_data_2023/tree/main/SVG_JS


## Beispiel Farbtafel
https://wisotop.de/CIE-Normfarbtafel.php

## CSS Attribute über JavaScript steuern
Übersicht über die Attribute und die Syntax: https://www.w3schools.com/jsref/dom_obj_style.asp

## Advanced Libraries for SVG
GSAP (Greensock Library) 
* https://greensock.com/svg-tips/
* [Tutorial] https://www.youtube.com/watch?v=TSx9O67VOqU
AnimeJS
* https://animejs.com/

