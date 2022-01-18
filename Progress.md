! Executie programma:
OF je speelt via een new editor window (PIE) met meer dan 2 clients, en je stelt in play as client
OF je speelt een stand alone game maar max 2 clients want meer is zeeer zeer moeilijk voor de laptop en dan is er te veel lag voor het spel
of je speelt via de executable maar daar kan je maar 1 tegelijk van openen?

### fix: eind tijden updaten als nieuwe speler eindigt
het ding is dat nu er dus een server functie wordt opgeroepen die dus voor alle spelers zegt dat ze hun lijsten moeten updaten maar volgens mij is er wss wel een betere optimalere manier om dit te doen. Technisch gezien zou het beter zijn om de sort array enkel bij de initiele ending te doen en vanaf dan kan je gewoon spelers toevoegen aan de eindlijst maar jaaaa

punt is zou beter geweest zijn met repnotify wtf


# Nieuw groot deel: sessies (games hosten, kiezen etc)

- lobby maken: lobbycontroller etc, du sin OnlineGameInstance bij hostSession moeten we lobby level openen. Probleem camera lijkt niet te werken voor de clients - de camera verplaatst  nu heb ik gewoon een delay gezet maar moet beter kunnen: opplossing was om auto manage active camera in de controller uit te zetten
- in lobby opties kunnen kiezen: hier niet maps want we hebben maar 1 level, hopelijk gaan ze wel een kleur van skin kunnen instellen
  --> belangrijk om canvas visibility op visible te zetten en niet op not hit-testable zodat de muis zichtbaar blijft
- start match button: execute commando, TODO loading screen want nu ziet het er wat raar uit
- player list die kleur, naam en kijkt of speler klaar is
- kleur instellen: er is geen widget voor dus 3 sliders, en dan instellen dat character verandert van kleur
   --> punt is dat het hier beter zou zijn om een soort "ready" feature te maken zodat kleur geupdate wordt voor iedereen als speler op "klaar" drukt en dan komt er bv een vinkje ofzo.. ma tbh het is echt nog veel werk dus geen tijdddd
  --> probleem is enkel server kleur veranderen toont in player lijst, dus er is nog iets fout: oplossing was server-functio oproepen vanuit de widget en niet vanuit de lobbycontroller
 --> nog probleem: bij spawnen wordt enkel lokale speler zijn kleur upgedate - met repNotify kleur instellen door een on-server functie vqn de charater aan te roepen vanuit controller 
- volgende punt was zorgen dat een speler niet een sessie kan joinen die ondertussen al gestart is: destroySession zodat ie niet meer zichtbaar is en kick speler als hij toch nog kon joinen (in thirdpersongamemode controleren of als hij joint het aantal spelers niet meer is dan het aantal spelers dat verwacht wordt - je kan aan gamemode namelijk variabelen meegeven dus je kan meegeven met hoeveel spelers de sessie gestart is)
- ook bij het joinen moet speler naam geupdate worden maar die zit in player state

## widgets opkuisen
### estetic
- fonts wat aanpassen etc maar eigenlijk niet meer
- kleuren aanduiden bij kleuren mixen RGB
### main menu en lobby hebben allebei loading screen nodig
- gewoon tekst op loading zetten bij "join session" button ipv sessions found
- bij lobby moeten eigenlijk de spelers mss wel best verdwijnen, makkelijk bij host omdat die gewoon een knop heeft maar client ziet er eig niet raar uit als server op de knop heeft gedrukt 

### eind menu restart button
Ok hier is het doel dus dat de speler terug naar main menu kan gaan en een nieuwe game starten
er zijn direct al een paar problemen:
- als speler weggaat zal die speler zijn eindscore niet gezien worden: oplossing is dus een playerlist bijhouden met alle spelers vanaf het begin.. brr lets not
- openlevel is blijkbaar niet genoeg: oplossing is destroysession bij het laden van mainmenu
- als host weggaat sluit ue af met een error: oplossing is hier zorgen dat als de host sluit dat eerst alle andere spelers worden teruggestuurd ook, extra met een error message dat de host het spel heeft verlaten, hoe: gebruik authority switch om afhankelijk van de speler ander gedrag te tonen op mouseclick, als het een gewone speler is kan die gewoon openLevel mainmenu doen, bij server vraag je alle controller klassen op en roep je voor allemaal de leavesessioninprogress node op (behalve voor de server zelf) en dan geef je de server een kleine delay waarna hij zelf ook naar mainmenu gaaat. delay is nodig of anders hebben de andere spelers nog niet de tijd gehad om het spel te verlaten en loopt het fout
- error message tonen als host spel verlaten heeft werkt door een option string mee tegeven bij het openen van main menu "hostLeft", dan gebruiken we een switchOnString om te kijken of we een error message moeten tonen (dit in mainmenugamemode)

### nog fixes:
- het eind menu kunnen tonen en verbergen want er was wat problemen met hoe de muis enz input was
-  als er te veel lag was updaten de lijsten niet goed genoeg aangezien het met delay wordt gedaan maar als die delay niet genoeg is dan vindt de speler geen nieuwe waarden oplsosing is dus om te controleren of de lijst die er is overeenkomt met de nieuwe speler lijst


## conclusie
- Iets maken voor multiplayer is veel meer werk in de achtergrond, je wilt bv iets simpels doen maar je moet altijd denken op welke manier wil ik dat client en servermet elkaar communiceren en uitproberen wat werkt of niet - want je moet bij veel functies vaak kijjken welke replicate je nodig hebt etc


## dingen om te verbeteren
- duidelijk de aestethics van heel het spel zoals vooral het main menu en de lobby
- loading menus voor zowel host als client, betere loading screens
- geweldig zou zijn om natuurlijk ook levels te selecteren en dus meerdere levels te hebben
- eventueel optimalisaties voor multiplayer bekijken om alles efficienter en sneller te laten runnen, er zijn wss zeker wat onnodige dingen
- optie/pauze menu in het main menu en tijdens het spel
- spelerlijst globaal bijhouden zodat niet elke client moet updaten en dat bij verlaten van het spel zijn score blijft voor de andere spelers