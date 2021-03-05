Loggbok!

2021-02-12

Skapade mapp struktur och jobbade med arktitekur. Började göra en route som visade databas entiteten Moves och jobbade med crud. Nästa gång ska jag ta reda på hur jag kan spara bilder och texter kanske ska man använda andra paths som sparas i databasen till bilderna och texten.

2021-02-26

Idag fortsatte jag jobba med min route där jag skapar moves. Skapade ett antal moves och skapade ett fungerande formulär där ajg lägger in namn, decription, difficuluty, genre, created by, img_path. Allt funkade som de ska och den insert allt detta till min databas. Vad som var svårt idag var att komma igång igen då de var lov och man inte var inne i all kod. Man kände sig lite rostig så saker tog längre tid än vad de borde. Sedan kunde jag inte få Img att visas och jag försökte lösa de problemet ganska länge utan någon större lycka än att jag vet att de handlar om views och inte koden eller databasen. Det var kul att lära sig om hur man lägger till bilder och sånt. Ett annat problem var att jag märkte att om man skapar ett move och lägger in den databasen så kommer man inte kunna lägga till en till med samma namn. Vilket är uppenbart men de tog ett tag innan jag förstod att det var felet. Nästa gång ska jag lösa bild problemet och kanske börja på någon slags registrering. eller LVL systemet.

2021-03-05 

Idag fixade jag bild problemet som visade sig vara att jag lagt in public mappen när det bara skulle vara från upload mappen då public är osynlig för allmänheten. Sedan gjorde jag en relationstabel mellan genre och moves och ändrade i kodes så när man gör nya moves kommer det ocskå att in i denna relationstabell. Till sist började jag med inloggningen och dess funktion. Nästa gång ska jag fortsätta med de och skapa registeringen.