# Modal mischief & dialog dilemmas
Hidde focust op Frontend en accessibility. Hij werkt als freelance voor dutch government. Mozilla en w3c.
Hij schrijft veel blogposts.

**In the beginning content was linear.**
**Today it can overlap in all sorts of ways.**

## TERMINOLOGY
- Modal vs non-modal 
- Modal = is het enige ding waarmee je kan interacten
- Non modal = je kan blijven interacten met andere delen van de pagina. Voorbeelden hiervan zijn een menu

**A modal element is a drastic measure, as the user can do nothing else. Use it sparingly!**

## Light vs explicit dismiss
- Light = als je naast het item klikt gaat die automatisch dicht
- Explicit dismiss = gebruiker drukt op een knop, script die niet is weggehaald. Bijv een tweet die je wegklikt

- Z-index vs top layer
- Z-index = laag waar het item in zit
- Top layer = hoogste laag van de items
- Backdrop = toplagers hebben deze builtin
- Keyboard focus trap = is always temporary

## Componenten
- Dialog = element waar een component een actie heeft. Soort subwindow.
- Modal dialog vs non modal dialogs
- Modal dialog = content daarbuiten word unusable
- Non modal dialog = kan dit wel

### Popover 
is een nieuwe attribute en je voegt behaviours toe. Bijv elementen die boven andere moeten komen. En meestal laatje er maar eentje zien op hetzelfde moment.  content daarbuiten word niet effect.
sluit automatisch.
Het positioneren van deze kan lastig zijn omdat hij in de toplayer zit. Hier hebben ze wat voor bedacht namelijk anchor positioning.

- disclosure widgets = veelgestelde vragen, wanneer je op een vraag klikt en het klapt uit.                  
aria controls en aria expanded.

### Waar komt het vandaan?
OpenUI, dit is een groep die html elementen maakt. 

## Reflectie
De presentatie was goed te volgen. Ik merkte dat het veel terminology uitgelegd was. Sommige dingen wist ik al en sommige nog niet. 