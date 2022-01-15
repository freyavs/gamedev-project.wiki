General idea: use practica 1 and 3, but now make it multiplayer so players have to race against eachother, idea is that you can create a lobby and friends can join you to race them

First: delete all the widget menu stuff for now, and start from zero (so we just have the landscape and castle etc, but no more pause menu etc. - for now)

https://www.youtube.com/watch?v=GcZQ2o6LpDI&ab_channel=RyanLaley part 1 - goes through replicate etc, says there might be problems with sprinting between client and server etc, so tested this out but as my sprinting and jumping is not caused because of a local input, there's no problems with replicate

https://www.youtube.com/watch?v=Q8lpq6Fg7lY&ab_channel=RyanLaley part 2 - optimizing with relevancy (what data should be sent to server/client or not) - for now i will wait with this as it isnt critical to the functioning of the project

https://www.youtube.com/watch?v=Ck1LZBxm_cc&ab_channel=RyanLaley part 3 - online doors, also does not yet seem very relevant right now

https://www.youtube.com/watch?v=kOZeGgh24Yc&ab_channel=RyanLaley part 4 - how to sync values across multiple clients and the server using the rep-notify feature. This is actually handy for syncing the timers between all clients. Because now, the timer starts at different times etc, it would be better if only the server has control of the timer. - problem is that timer code is in thirdpersoncharacter, so anyway the timers wont sync up, for this we will have to have some more central logic, will see if thistutorial talks about it

part 5-6 is over animation, dont have that yet so will wait with that

part 7 is about shooting damage, dont have that either (maybe will add it)

### feature: potions en goldbar updaten voor multiplayer
Hier had ik heel wat problemen mee, ik wou dat een potion verdwijnt als een speler erover gaat, maar het nog steeds zichtbaar is voor de andere spelers. In multiplayer is dit niet perse het simpelste omdat je dus op 1 client iets anders moet doen dan in de andere clients, en omdat de server ook bijna alle events recieved waardoot tijdens het proberen vaak de server ook opeens het object niet meer zag. Op een punt leek het te werken met destroy, maar dan ontving de client van het destroyde object niet meer de overlap events van de andere spelers waardoor bv hun eindtijden etc nietmeer geupdate werden. Uiteindelijk was de oplossing de potion op invisible zetten en zorgen dat de speler niet meerdere keren kan geboost worden. Bij de goldbar was de oplossing dus ook een finishedLevel variabele waardoor hij niet meerdere keren kon eindigen moest hij toch nog overlappen.
--> dit was echt een van de moeilijkste delen eig omdat er niet echt specifieke tutorials waren voor hoe ik wou dat het werkte

### feature: lijst van eindscores (listView & endMenu struggles)
https://www.youtube.com/watch?v=AmFGRmfAEHs&ab_channel=RyanLaley part 8 - player scores i would actually like to use. At finishing the game, I should try to save the time in PlayerState. (also show player health etc. could keep going with that) - should also still move some logic to playercontroller as that would be better

I want at the end to show a score of all the players that have finished - na veel struggle (character loopt over goldbar en alle zien de eind score) was uiteindelijk de oplossing om levelcompleted event naar controller te zetten. De controller is enkel aanwezig in de local client waardoor niet alle characters dus de levelend event opgeroepen worden. Komt ook perfect uit want de goldbar wordt enkel vernietigd voor de gefinishte actor wat ik eig wou

### fix: eind tijden updaten als nieuwe speler eindigt
Nu is nog het probleem dat de eind scores van de andere speler op 0 staan.. opl: player state aanpassen in character, en widget oproepen in controller (zo worden dus alle tijden van de spelers getoond) probleem is enkel nog dat de speler die al gedaan is geen geupdate tijden krijgt.. hoe fixen

om dit goed te krijgen heb ik zo veel zitten printen om te kijken wat de server uitvoert en wat de clients, uiteindelijk had ik een authority switch nodig en een custom event dat enkel wordt uitgevoerd op de server, om dus de lijst up te daten begint het te lukken maar het probleem is nu dat de player states niet updaten na het vernietigen van de goldbar - probleem is dat ik het mezelf moeilijk heb gemaakt door de goldbar te laten verdwijnen waardoor dat de events niet meer overal opgeroepen worden. Oplossing: goldbar invisible maken en enkel update time oproepen als de controller nog niet gefinished was - zo blijven de overlap events in alle clients gebeuren


het ding is dat nu er dus een server functie wordt opgeroepen die dus voor alle spelers zegt dat ze hun lijsten moeten updaten maar volgens mij is er wss wel een betere optimalere manier om dit te doen. Technisch gezien zou het beter zijn om de sort array enkel bij de initiele ending te doen en vanaf dan kan je gewoon spelers toevoegen aan de eindlijst maar jaaaa

### feature: sorteer de eindtijden
probleem is dat player array van game state un read only array is dus we moeten eerst de array kopieren naar een andere array en dan rare blueprint functie met swap om de tijden te sorteren

### feature: toon eindtijd op endmenu en HUD want dat gebeurt niet meer
moest gewoon terug timer text instellen, kon ook gewoon in character dit aanpassen en code gebruiken die er al is
heb ook HUD weggedaan als end menu wordt getoond

### fix: globale timer voor alle spelers, nu verschillen de seconden soms nog van elkaar
todo


# Nieuw groot deel: sessies (games hosten, kiezen etc)
https://www.youtube.com/watch?v=tcVEP2fqYmA&ab_channel=RyanLaley

optie menu skippen we for noww

- eerst zzorgen dat je main menu kan gebruiken - maak de widgets (zie screenshots) : MainMenu level en in de level blueprint roep je de widget op
- code voor host en connect session
- subsystem steam verbinden -> dit wss beter skippen, het is eigenlijk niet moeilijk om dit op te zetten werkt bijna gelijk aan LAN, juist dat je wat settings moet toevoegen en dan natuurlijk moet spelen vanuit 2 verschillende laptops en 2 verschillende steam accounts wat niet gaat voor mij, dus ik heb LAN settings gebruikt - om te testen moet je "play as client" doen
- lobby maken: lobbycontroller etc, du sin OnlineGameInstance bij hostSession moeten we lobby level openen. Probleem camera lijkt niet te werken voor de clients - de camera verplaatst  nu heb ik gewoon een delay gezet maar moet beter kunnen: opplossing was om auto manage active camera in de controller uit te zetten
- in lobby opties kunnen kiezen: hier niet maps want we hebben maar 1 level, hopelijk gaan ze wel een kleur van skin kunnen instellen
  --> belangrijk om canvas visibility op visible te zetten en niet op not hit-testable zodat de muis zichtbaar blijft
- start match button: execute commando, TODO loading screen want nu ziet het er wat raar uit
- player list die kleur, naam en kijkt of speler klaar is
- kleur instellen: er is geen widget voor dus 3 sliders, en dan instellen dat character verandert van kleur
   --> punt is dat het hier beter zou zijn om een soort "ready" feature te maken zodat kleur geupdate wordt voor iedereen als speler op "klaar" drukt en dan komt er bv een vinkje ofzo.. ma tbh het is echt nog veel werk dus geen tijdddd
  --> probleem is enkel server kleur veranderen toont in player lijst, dus er is nog iets fout: oplossing was server-functio oproepen vanuit de widget en niet vanuit de lobbycontroller
 --> nog probleem: bij spawnen wordt enkel lokale speler zijn kleur upgedate - met repNotify kleur instellen door een on-server functie vqn de charater aan te roepen vanuit controller 
- volgende punt was zorgen dat een speler niet een sessie kan joinen die ondertussen al gestart is: destroySession zodat ie niet meer zichtbaar is en kick speler als hij toch nog kon joinen
- ook bij het joinen moet speler  naam geupdate worden maar die zit in player state

## widgets opkuisen
### estetic
- fonts wat aanpassen etc maar eigenlijk niet meer
- kleuren aanduiden bij kleuren mixen RGB
### main menu en lobby hebben allebei loading screen nodig
- gewoon tekst op loading zetten bij "join session" button ipv sessions found
- bij lobby moeten eigenlijk de spelers mss wel best verdwijnen, makkelijk bij host omdat die gewoon een knop heeft maar client ziet er eig niet raar uit als server op de knop heeft gedrukt 

@## postsproduction fixes
- camera in lobby sprong altijd binnen het lichaam, moest een instelling uitzetten
- kleur van spelers die geen kleur hebben gekozen is zwart in de server
- error msg testen maar dat gaat niet
- restart button
- quit button
- eind menu eind tijd en tijd in lijst komen niet overeen
- eind menu is d emuis niet zichtbaar dus dit moet beter kunnen


## conclusie
- Iets maken voor multiplayer is veel meer werk in de achtergrond, je wilt bv iets simpels doen maar je moet altijd denken op welke manier wil ik dat client en servermet elkaar communiceren en uitproberen wat werkt of niet - want je moet bij veel functies vaak kijjken welke replicate je nodig hebt etc
- tbh veel over widgets geleerd en hoe ze beter te plaatsen door al die menu gezever
- heb ook 2 manieren van lijsten maken gezien en tbh het gebruiken van een vertical box is veel makkelijekr dan een list view (de ene voor de eind lijst de andere voorde speler lijst in het begin van de lobby)

## dingen om te verbeteren
- duidelijk de aestethics van heel het spel zoals vooral het main menu en de lobby
- geweldig zou zijn om natuurlijk ook levels te selecteren en dus meerdere levels te hebben
- eventueel optimalisaties voor multiplayer bekijken om alles efficienter en sneller te laten runnen, er zijn wss zeker wat onnodige dingen
- optie/pauze menu in het main menu en tijdens het spel