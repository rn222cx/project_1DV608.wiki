## Testfall 1, Navigera till startsidan
 
### Input
* Navigera till [http://45.55.147.164/game](http://45.55.147.164/game)

### Output
* Navigations meny visas
* Lista på nuvarande spel med tillhörande bild

![testfall](https://github.com/rn222cx/project_1DV608/blob/master/testfallsbilder/HomePage.png)

## Testfall 2, Försök lägg till spel

### Input
* Klicka på ADD GAMES

### Output
* Please login to add games

## Testfall 3, Registrera en ny användare

### Input
* Navigera till REGISTER
* Fyll i Användarnam (minst 3 tecken)
* Fyll i lösenord samt lösenord igen (minst 2 tecken)

### Output
* Skickas tillbaka till startsidan
* Navigations menyn har förändrats till en mer passande

![testfall](https://github.com/rn222cx/project_1DV608/blob/master/testfallsbilder/LoginNav.png)

## Testfall 4, Logga ut och logga in

### Input
* Klicka på LOGOUT
* Klicka på LOGIN
* Fyll i Användarnam samt lösenord med registrerad användare
* Klicka på login

### Output
* Testfall 3

## Testfall 5, Lägg till spel

Sida med gratis nedladdningsbara spel [http://www.crazymonkeygames.com/download.php](http://www.crazymonkeygames.com/download.php)

### Input
* Välj en valfri Title (minst 3 tecken)
* Välj en valfri fil (Måste består av swf eller unity3d format)
* välj en bild (Måste består av png,jpg,jpeg,gif format)
* Klicka på submit

### Output
* Game successfully added

![testfall](https://github.com/rn222cx/project_1DV608/blob/master/testfallsbilder/GameAdded.png)

## Testfall 6, Spela spelet

### Input
* Navigera till HOME
* Klicka på valfritt spel

### Output
* Spelet körs (För att köra unity spel i chrome krävs NPAPI aktiverat)

## Testfall 7, 404

### Input
Navigera till * Navigera till [http://45.55.147.164/game/Denhärsidanfinnsinte](http://45.55.147.164/game/Denhärsidanfinnsinte)

### Output
* 404 Pacman

![testfall](https://github.com/rn222cx/project_1DV608/blob/master/testfallsbilder/404.png)