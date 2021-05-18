Loggbok!

2021-02-12

Skapade mapp struktur och jobbade med arktitekur. Började göra en route som visade databas entiteten Moves och jobbade med crud. Nästa gång ska jag ta reda på hur jag kan spara bilder och texter kanske ska man använda andra paths som sparas i databasen till bilderna och texten.

2021-02-26

Idag fortsatte jag jobba med min route där jag skapar moves. Skapade ett antal moves och skapade ett fungerande formulär där ajg lägger in namn, decription, difficuluty, genre, created by, img_path. Allt funkade som de ska och den insert allt detta till min databas. Vad som var svårt idag var att komma igång igen då de var lov och man inte var inne i all kod. Man kände sig lite rostig så saker tog längre tid än vad de borde. Sedan kunde jag inte få Img att visas och jag försökte lösa de problemet ganska länge utan någon större lycka än att jag vet att de handlar om views och inte koden eller databasen. Det var kul att lära sig om hur man lägger till bilder och sånt. Ett annat problem var att jag märkte att om man skapar ett move och lägger in den databasen så kommer man inte kunna lägga till en till med samma namn. Vilket är uppenbart men de tog ett tag innan jag förstod att det var felet. Nästa gång ska jag lösa bild problemet och kanske börja på någon slags registrering. eller LVL systemet.

2021-03-05 

Idag fixade jag bild problemet som visade sig vara att jag lagt in public mappen när det bara skulle vara från upload mappen då public är osynlig för allmänheten. Sedan gjorde jag en relationstabel mellan genre och moves och ändrade i kodes så när man gör nya moves kommer det ocskå att in i denna relationstabell. Till sist började jag med inloggningen och dess funktion. Nästa gång ska jag fortsätta med de och skapa registeringen.

2021-03-12

Idag gjorde jag klart registreringen och inloggningen. Därefter fick jag feedback från emil att göra lägga till mapper för views. För att följa restful routes. Därefter jobbade jag med lvl tabellen och skriv in en kod som gjorde att ens lvl syntes på sin user sida. Jag hade problem med hur db skickade antingen ut hashes eller dubbelarrayer när jag bara behövde value i tabellen i db. Men de lyckades jag lösa när jag resercha lite om hur hashes funkar. Därefter jobbade jag på min user_lvl_relationship tabell asså min många till många relation och hur den då la in id till denna tabell när en användare registreras. Nästa gång ska jag jobba med min learned tabell och hur användare ska kunna välja vilka moves de har lärt sig. 

2021-03-19

Idag försökte jag göra en knapp i slim som skulle ifall den va pressed göra en funktion. Jag prövade flera grejer men inget ville funka. Läste om allt men kunde inte hitta något om ajg inte använde någon sorts av java script Försökte även göra css men funka inte så allt de måste jag försöka fixa nästa gång.

2021-03-26

Försökte lösa samma problem som förra gången men lyckades inte. Dock lär jag mig hur check boxes funkar och fick en sötrre förståelse på params.

2021-04-16

Idag löste jag problemet jag haft ett tag med min learned tabell och learning tabell. Löste problemet genom att använda ett formulär där man fick checka in ifall man vill lära sig detta movet eller om man redan kan de. Sedan tog den value och genom detta value aktiverades funktioner pga av de. 

2021-04-23
Idag fixade jag så att man såg vilka moves som man har lärt sig samt vilka man tränar på just nu. Jag fixade även så att level uppdateras beroende på hur många moves du har lärt dig. Hade massa små probelem men fixade alla och de var för många att nämna. Flera funktioner gjordes för små saker. för att effektivisera programmet och vara tydligt. 

2021-04-26
Idag fixade jag de sista små fixet. T.ex. att ifall man lär sig ett move så försvinner det ur move listan. Jag fixade även massor av css för att göra sida trevligare och jag gjorde klart och fixade yardoc. Hade lite problem med git när jag gjorde yardoc men med hjälp av ninus löste vi det. Vi behövde bara göra de från git terminalen istället för cmd. Google chrome bråkade också när jag gjorde css och ville inte uppdatera men ladda ner en extension som fixade det. 

2021-05-07 
Idag började jag på en delete funktion för users. Jag fixade även lite DRY kod och fixade en connect to db funktion. Så att den connectar till data basen i början. Jag tog även bort sessions från model och ska fråga om det är okej att session tillges i model. Nästa gång ska jag göra klart delete funktionen för users samt göra så man kan ändra usernames. 

2021-05-18 
Gjorde klart Delete funktion och att byta användarnamn. Behöver dock dokumenteras och valideras. Nästa gång ska jag validera , kolla route namnen och fixa inloggnings försöken.