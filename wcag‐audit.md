# Lighthouse Accessibility test
<img width="2212" height="200" alt="afbeelding" src="https://github.com/user-attachments/assets/48c6b454-72fb-4b1f-bf6e-996c3fb5c922" />


## problemen
- Image elements do not have [alt] attributes.

afbeeldingen hebben geen alternatieve tekst voor als de afbeeldingen niet werken. dit kan worden aangepast worden door in de alt een beschrijvende tekst van de afbeelding te schrijven. 


- Background and foreground colors do not have a sufficient contrast ratio.

achtergrond en voorgrond kleuren zijn niet contrasterend genoeg. voorgrond kan in de achtergrond verdwijnen voor sommige gebruikers.  Dit kan worden opgelost worden door de kleuren aan te passen zodat er meer contrast ontstaat tussen de twee. 

 - Heading elements are not in a sequentially-descending order

Deze fout betekent dat in de heading-structuur vande pagina (zoals h1, h2, h3, enz.) een niveau overslaat, de pagina heeft alleen een h6. dit kan worden opgelost door de heading aan de passen in de juiste volgorde. 


## goede uitkomsten
- Document has a <title> element
- html element has a [lang] attribute
- Skip links are focusable.

##  Handmatige tests
### test de website met je keyboard
als ik op tab klik is er in het begin een duidelijke volgorde het begint boven en gaat van links naar rechts, maar als ik soms op tab klik gebeurt er niks in de focus. dit kan offscreen content zijn. 

### Test with a screen reader
als ik de voiceover aan zet dan geeft het duidelijk aan waar de focus is. en de offscreen content van de vorige test wordt aangegeven als afbeeldingen. er wordt duidelijk aangegeven wanneer je op een link bent, maar op sommige links kan ik niet klikken. en de knop van cadeaubon kopen zegt de voice over iets anders dan cadeaubon. 

### interactive elements 
img hebben geen alt. buttons zijn duidelijk klikbaar als je er boven hovert verandert de vormgeving. 

### headings and landmarks
de website is verdeeld in landmark elements: een header, main en footer  
de website heeft alleen een h6. 



