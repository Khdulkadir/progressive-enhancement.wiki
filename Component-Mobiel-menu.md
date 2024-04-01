# Beschrijving
Een mobiel menu is een menu die speciaal gemaakt is voor gebruikers op kleinere schermen.

# Laag 1 (HTML)

## Breakdownschets

## Bouwen

Voor deze laag heb ik alleen de nav, ul en li elementen gemaakt voor de basis van het menu.
```
			<nav>
				<ul>
					<li><a href="index.html">Home</a></li>
					<li><a href="faq.html">Veelgestelde vragen</a></li>
					<li><a href="switch.html">Switch control</a></li>
					<li><a href="menu.html">Mobiel menu</a></li>
					<li><a href="rating.html">Rating</a></li>
					<li><a href="carrousel.html">Carrousel</a></li>
					<li><a href="pickers.html">Favorieten picker</a></li>
					<li><a href="tabs.html">Tabbladen</a></li>
					<li><a href="file.html">File image upload met preview</a></li>
				</ul>
			</nav>
```

## Testen

Ik heb de code getest in Firefox, Chrome en Edge. In alledrie de browsers (inclusief mobiel) was het resultaat identiek en werkte het goed. De list itemns zijn de basis van het mobiele menu dus deze is altijd functioneel. Alle browsers in de laatste 15 jaar ondersteunen de ul en li elementen. Mocht de nav element niet ondersteund worden, dan wordt deze genegeerd.

# Laag 2 (CSS)

## Bouwen

Ik heb het menu de huisstijl en feedback gegeven.
```
			.switch {
			position: relative;
			display: inline-block;
			width: 80px;
			height: 35px;
			}

			.switch input {
			visibility: hidden;
			}

			.slider {
			position: absolute;
			cursor: pointer;
			top: 0;
			left: 0;
			right: 0;
			bottom: 0;
			background-color: #a8a8a8;
			transition: 0.3s;
			border-radius: 50px;
			}

			.slider:before {
			position: absolute;
			content: "";
			height: 28px;
			width: 28px;
			left: 4px;
			bottom: 4px;
			background-color: white;
			transition: 0.3s;
			border-radius: 50%;
			}

			input:checked + .slider {
			background-color: #2196F3;
			}

			input:checked + .slider:before {
			left: 45px;
			content: "aan";
			font-size: 13px;
			text-align: center;
			}
```
Al deze CSS is redelijk simpel en ondersteund door alle browsers in minimaal de laatste 5 jaar.

## Testen

Ik heb de nieuwe CSS code getest in Firefox, Edge en Chrome (inclusief mobiel). De code werkt goed en zoals verwacht.

# Laag 3 (CSS+JS)

## Bouwen

Ik heb de switch verbeterd door er 
```
border-radius
```
en
```
transition
```
aan de css toe te voegen.

## Testen

Ik heb de nieuwe CSS code getest in Firefox, Edge en Chrome (inclusief mobiel). De code werkt goed en zoals verwacht.