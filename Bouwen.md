### 28-9-2023

Aan de hand van de nieuwe breakdownschets die ik vandaag gemaakt heb, ben ik begonnen met het bouwen van de website. Met de OBA website van Amber als uitgangspunt, heb ik al mijn Html geschreven in een nieuwe Html-file voor bij het tabje 'reserveringen'. Deze heb ik ook gelinkt vanuit de index.html.

![Schermafbeelding 2023-09-28 154604](https://github.com/Annevd/the-client-website/assets/144004647/0a917a92-2cef-4249-ad09-885dbe65ba38)

### 3-10-2023

Vandaag ben ik begonnen met de css voor mobile-first.

![main ss](https://github.com/Annevd/the-client-website/assets/144004647/53c2a872-e4aa-43b9-a7fb-a25468586193)

Ik heb op de main gebruik gemaakt van flex met de flex-direction: column; omdat ik de content op een smal scherm onder elkaar wil hebben.
Daarnaast heb ik op de andere elementen justify-content: center; en align-text: center; omdat ik ook de content op een smal scherm in het midden wil hebben. 

### 4-10-2023

Na mijn layout op een smal scherm afgemaakt te hebben ben ik verder gegaan naar grotere schermen via media queries. Deze keer heb gebruik gemaakt van min-width in plaats van max-width omdat ik nu van klein naar groot werk.

![Schermafbeelding 2023-10-04 162711](https://github.com/Annevd/the-client-website/assets/144004647/e1ae14c3-9241-403b-9970-5c18aff3d758)

Bij bovenstaande media query heb ik gekeken naar vanaf waar mijn layout niet meer klopte/ mooi was. In dit geval kwam vanaf 520px de lightbulb foto naast de titel te staan terwijl ik hem nog eronder wilde. Met deze code zet ik hem weer onder de titel.

![Schermafbeelding 2023-10-04 163722](https://github.com/Annevd/the-client-website/assets/144004647/7e88c1ca-24ce-4efc-ad20-76cc45673726)

Vanaf grotere schermen, in dit geval 850px, wil ik niet meer dat de content in één kolom in het midden staat dus maak ik nu gebruik van flex en grid om de content naast elkaar te zetten.
