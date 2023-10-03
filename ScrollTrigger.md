# Trigger Animationen über Scrollpositionen mit Scrollama 

### Scrollama
Code https://github.com/russellsamora/scrollama <br/>
Demo https://russellsamora.github.io/scrollama/basic/ <br/><br/>

## Basic Step trigger
https://github.com/russellsamora/scrollama/tree/v2 <br/>
HTML Aufbau, diejenigen Elemente, die eine Aktion triggern sollen sind mit einer gemeinsamen Klasse (hier `step`) gekennzeichnet.


```html
<section id='scroll'>
	<!--  step/text container  -->
	<div class='scroll__text'>
		<div class='step' data-step='1'>
			<p>STEP 1</p>
		</div>
		<div class='step' data-step='2'>
			<p>STEP 2</p>
		</div>
		<div class='step' data-step='3'>
			<p>STEP 3</p>
		</div>
		<div class='step' data-step='4'>
			<p>STEP 4</p>
		</div>
	</div>
</section>

```

Scrollama Library einbinden! Lokal oder von Content Delivery Network:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/scrollama/3.2.0/scrollama.js"></script>
```
Überblick JS Aufbau, Big Picture
```js
// initialize the scrollama
var scroller = scrollama();


// scrollama event handlers
function handleStepEnter(response) { 
    //do something
}

function handleStepExit(response) {
		//do something
}

// kick-off code to run once on load
function init() {
                scroller
				.setup({
					step: ".scroll .scroll__text .step", //hier wird auf die Trigger Elemente zugegriffen
					debug: false,
					offset: 0.5
				})
				.onStepEnter(handleStepEnter)
				.onStepExit(handleStepExit);
}

// start it up
init();

```

Animationen können über CSS Klassen designt werden, ein Status nicht animiert (default) und ein Status animiert (im Fenster sichtbar). Beispiel.

```css
.step {
            margin: 2rem auto 4rem auto;
            transition: all 2s;
            padding-top:30vh;
            padding-bottom:30vh;
            opacity:0.3;
            background-color: white;
        }
.step.animated {
           
            opacity: 1;
            background-color: yellow;
           
}

```
Jetzt kann die Klasse `animated` in den beiden Funktionen `handleStepEnter` und `handleStepExit` zugewiesen, respektive wieder entfernt werden:

```js
 // scrollama event handlers
        function handleStepEnter(response) {
            response.element.classList.add("animated");
        }

        function handleStepExit(response) {
            response.element.classList.remove("animated");
        }
```

## Fertiges Beispiel auf Github
https://github.com/digitalideation/dipro_data_2023/tree/main/scrollama

## Extended
https://www.theguardian.com/technology/ng-interactive/2019/jan/11/the-internet-but-not-as-we-know-it-life-online-in-china-russia-cuba-and-india
