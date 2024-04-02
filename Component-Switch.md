# Beschrijving
Switch is een soort knop, waarop de gebruiker kan klikken. De switch kan ervoor zorgen dat een element schakelt tussen twee toestanden

# Laag 1 (HTML)

## Breakdownschets
![20240402_095343](https://github.com/Khdulkadir/progressive-enhancement/assets/144004145/fbf81786-8007-48c5-b251-ffdb30101e0a)
Ik heb gebruik gemaakt van details en summary.
## Bouwen

Voor deze laag heb ik alleen de de input checkbox gebruikt, wat de basis is voor een switch.
```
<label class="switch">
			<input type="checkbox">
			<div class="slider"></div>
		</label>
```

## Testen

Ik heb de code getest in Firefox, Chrome en Edge. In alledrie de browsers (inclusief mobiel) was het resultaat identiek en werkte het goed. De checkbox is de basis van de switch dus het ziet er niet uit als een switch maar geeft functioneel wel hetzelfde effect. Alle browsers in de laatste 15 jaar ondersteunen de checkbox input.

# Laag 2 (CSS)

## Bouwen

Ik heb de checkbox de weergave van een switch en user feedback gegeven met CSS. 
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