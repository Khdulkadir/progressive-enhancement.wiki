# Beschrijving
Een mobiel menu is een menu die speciaal gemaakt is voor gebruikers op kleinere schermen.

# Laag 1 (HTML)

## Breakdownschets

![20240402_095339](https://github.com/Khdulkadir/progressive-enhancement/assets/144004145/e580bdc0-d513-4663-9a75-8d27ad57e8db)

Ik heb gebruikgemaakt van ul en li.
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
			nav {
				background-color: lightgreen;
				padding: 0;
				width: fit-content;
			}

			ul {
				padding: 0;
			}

			li {
				list-style: none;
				padding: 0;
			}
			

			li a {
				font-weight: 700;
				font-family: Arial, Helvetica, sans-serif;
				text-decoration: none;
				color: darkblue;
				width: 100%;
				padding: 10px 20px;
				display: block;
				&:hover {
					color: lightgreen;
					background-color: darkblue;
				}
			}
```
Al deze CSS is redelijk simpel en ondersteund door alle browsers.

## Testen

Ik heb de nieuwe CSS code getest in Firefox, Edge en Chrome (inclusief mobiel). De code werkt goed en zoals verwacht.

# Laag 3 (CSS+JS)

## Bouwen

Ik heb het menu in- en uitklapbaar gemaakt met css en js. 
```
			nav {
				background-color: lightgreen;
				padding: 0;
				width: fit-content;
				position: fixed;
				left: 100%;
				height: 100vh;
				z-index: 1;
			}
			.active {
				left: 0;
			}

			ul {
				padding: 0;
			}
			
			li {
				list-style: none;
				padding: 0;
			}
			

			li a {
				font-weight: 700;
				font-family: Arial, Helvetica, sans-serif;
				text-decoration: none;
				color: darkblue;
				width: 100%;
				padding: 10px 0;
				display: block;
				&:hover {
					color: lightgreen;
					background-color: darkblue;
				}
			}

			svg {
				cursor: pointer;
			}
			/* Hint: kijk eens naar :target */
		</style>
		
```

```
<script type="module">
			/* Schrijf hier eventueel je client-side JavaScript */
    const menuBtn = document.getElementById('menu-button');
    const nav = document.getElementById('menu');
	const close = document.getElementById('close');

    
    menuBtn.addEventListener('click', function() {
        // Toggle the 'active' class on the nav element
        nav.classList.toggle('active');
    });

	    close.addEventListener('click', function() {
        // Toggle the 'active' class on the nav element
        nav.classList.toggle('active');
    });
			/* Hint: dit component kan volledig met CSS, maar met JS kun je 'm helemaal afmaken */
		</script>
```

## Testen

Ik heb de nieuwe CSS code getest in Firefox, Edge en Chrome (inclusief mobiel). De code werkt goed en zoals verwacht op deze browsers. Maar op oudere apparaten werkt het gebruiken van Javascript niet goed, waardoor het menu niet uitklapt.