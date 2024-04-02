# Beschrijving
FAQ is een onderdeel van een pagina waarbij de lezer antwoorden en informatie kan vinden op vragen die vaak gesteld worden door gebruikers. Vaak zijn de antwoorden ingeklapt om ruimte te besparen. Pas als de vraag de gebruiker aantrekt en erop klikt, klapt het antwoord uit.

# Laag 1 (HTML)

## Breakdownschets

![20240402_095347](https://github.com/Khdulkadir/progressive-enhancement/assets/144004145/e8528b71-8cc5-47c6-8a8a-7c5a62870535)

Ik heb gebruik gemaakt van details en summary.

## Bouwen

Voor deze laag heb ik alleen de details element gemaakt, met daarin de vraag in de summary tag:
```
<details>
			<summary>
				<h2>Moet ik al kunnen coderen?</h2>
			</summary>
				<p>
					Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen in de stof.
				</p>
		</details>
```

## Testen

Ik heb de code getest in Firefox, Chrome en Edge. In alledrie de browsers (inclusief mobiel) was het resultaat identiek en werkte het goed. Als de details of summary element niet ondersteund wordt door een browser, dan wordt alle inhoud als alleen tekst weergegeven.
# Laag 2 (CSS)

## Bouwen

Ik heb de huisstijl toegepast door kleuren, fonts en borders te geven. 
```
			details {
				border: 1px solid black;
				padding: 10px;
				width: fit-content;
				border-radius: 10px;
				margin-top: 10px
			}

			details summary {
				cursor: pointer;
				display: flex;
				align-items: center;
				&::before {
					content: "+";
					font-size: 30px;
					margin-right: 10px;
					height: fit-content;
					line-height: 0;
				}
			}
```
Al deze CSS is redelijk simpel en ondersteund door alle browsers in minimaal de laatste 5 jaar.

## Testen

Ik heb de nieuwe CSS code getest in Firefox, Edge en Chrome (inclusief mobiel). De code werkt goed en zoals verwacht. Als de details of summary element niet ondersteund wordt door een browser, dan wordt alle inhoud als alleen tekst weergegeven met daarbij de css styling. Als flex niet ondersteund wordt, wordt dat omgezet naar block. | Getest met Safari op ipad mini: Nesting wordt niet ondersteund, de css met nesting wordt genegeerd.
![20240402_100343](https://github.com/Khdulkadir/progressive-enhancement/assets/144004145/d9ecb8af-a77d-453a-bdf0-168d81d1fa8b)


# Laag 3 (CSS+JS)

## Bouwen

Als laagste laag heb ik, om de ux te verbeteren, de + veranderd naar een - wanneer de <details> uitgeklapt is.

```
			details[open] summary:before {
				transform: rotate(45deg);
			}
```

Rotate is een relatief nieuwe CSS property en kan bij mensen die met verouderde browsers surfen niet goed toegepast worden.

## Testen
Ik heb de derde laag getest in Firefox, Edge en Chrome (inclusief mobiel). De code werkt goed en zoals verwacht. Als de rotate niet ondersteund wordt door de browser, dan blijft het element in zijn originele staat.
