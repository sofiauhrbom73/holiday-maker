# Individuell reflektion – Holiday Maker

## Databaser och informationsstrukturer

### Datamodell och tekniska val

Arbetet med Holiday Maker har gett mig möjlighet att fördjupa och repetera mina kunskaper inom relationsdatabaser och SQL. Jag har framför allt arbetat med hur information struktureras, hur tabeller relateras till varandra och hur databasens regler påverkar hela lösningen.

Jag har delat upp informationen i tabeller för boenden, faciliteter, rum, kunder och bokningar. Primärnycklar och främmande nycklar gör relationerna tydliga: en kund kan ha flera bokningar och ett rum kan bokas vid olika tillfällen. Kund- och boendeuppgifter behöver då inte upprepas för varje bokning. Jag har även använt begränsningar som `NOT NULL`, `UNIQUE` och `CHECK` för att låta databasen upprätthålla regler, till exempel att en bokning måste ha giltiga datum och ett positivt antal gäster.

Faciliteterna ligger i en egen tabell med boendets ID som både primärnyckel och främmande nyckel. Det ger högst en facilitetsrad per boende. En sak att vara medveten om är att databasen inte kräver att varje boende har en sådan rad; en saknad rad betyder därför att uppgifterna saknas, inte nödvändigtvis att boendet saknar faciliteter. För den här uppgiften är en separat stadstabell inte nödvändig, men den skulle kunna vara lämplig om städer behövde egna uppgifter eller återanvändas på fler ställen.

Jag lagrar inte antal nätter eller totalpris i bokningstabellen. I stället beräknas totalpriset från bokningens datum och rummets pris. Det minskar duplicerad data och risken att ett lagrat totalpris inte längre stämmer. Nackdelen är att en prisändring på rummet också ändrar det visade totalpriset för äldre bokningar. I ett verkligt bokningssystem skulle jag överväga att spara priset per natt som en ögonblicksbild på bokningen. Då bevaras priset kunden accepterade, men samma prisuppgift lagras på ytterligare ett ställe.

### SQL, dataintegritet och säkerhet

Tillgänglighetssökningen var en av de mer utmanande delarna. En bokning överlappar den sökta perioden när dess incheckning är före den sökta utcheckningen och dess utcheckning är efter den sökta incheckningen. De strikta jämförelserna gör att en ny gäst får checka in samma dag som den förra gästen checkar ut. De fångar också fallet där en befintlig bokning helt ligger inuti den sökta perioden.

Jag använder parametrar för användarens värden i SQL-frågorna. Om stadsnamnet i sökfrågan i stället hade fogats direkt in i SQL-texten skulle ett värde som `x' OR 1=1 -- ` kunna ändra stadsvillkoret och ge träffar från andra städer. I den här frågans utformning ligger de efterföljande villkoren på nya rader, så kommentaren skulle inte ta bort dem; den skulle ändå kunna kringgå stadskontrollen. Med `@city` skickas samma text som ett värde, inte som SQL-kod, så den kan inte ändra frågans struktur. Sorteringskolumnen kan inte skickas som en vanlig SQL-parameter; därför väljer programmet mellan två fasta `ORDER BY`-uttryck efter att användaren valt alternativ 1 eller 2. Användaren kan alltså inte mata in egen SQL för sorteringen.

En sökning och en senare bokning är två skilda tillfällen, så tillgängligheten kan ändras däremellan. Därför kontrollerar programmet kapaciteten och överlappande bokningar på nytt när bokningen sparas. Bokningen skapas i en transaktion. `SELECT ... FOR UPDATE` låser den valda rummets rad tills transaktionen avslutas. Om två programinstanser som följer samma bokningsflöde försöker boka samma rum samtidigt får den ena vänta; efter den första transaktionens commit ser den andra bokningen vid sin kontroll och kan avbryta. Låset skyddar däremot inte mot ett annat program eller en person som skriver bokningar direkt till databasen utan att följa samma låsflöde.

### Testning, resultat och förbättringar

I [Manual-Testing.md](./Manual-Testing.md) är manuella kontroller av tillgänglighet, överlapp, kapacitet, filter, sortering, ändring och avbokning dokumenterade som godkända. Punkt 8, att kontrollera beständighet genom att starta om programmet, är ärligt markerad **Not tested** som en manuell kontroll. Det finns också ett automatiskt xUnit-test som skapar en bokning, startar programmet igen och kontrollerar att bokningen finns kvar. Det automatiska testet och den manuella kontrollen är två olika saker; jag ska inte beskriva punkt 8 som manuellt testad.

Testerna för överlappande bokningar visar också att programmet gör en ny kontroll när bokningen sparas om en bokning har tillkommit efter sökningen. Det är inte samma sak som ett test med två samtidiga programinstanser. För att stärka lösningen ytterligare skulle jag därför testa två samtidiga bokningsförsök för samma rum och period, samt genomföra den manuella omstartskontrollen mot en separat, beständig testdatabas. En ytterligare förbättring vore att spara priset vid bokningstillfället. Jag skulle också vilja sätta upp CI/CD så att byggen och tester körs automatiskt vid ändringar.

### AI och andra hjälpmedel

Jag har använt AI som stöd för att diskutera lösningar och få hjälp med felsökning, och DataGrip för att arbeta med och kontrollera databasen. Jag har använt egna tester och kontroller av databasens resultat för att verifiera förslag och upptäcka när något inte fungerat som förväntat. AI-förslag har varit ett stöd, inte en ersättning för att kontrollera lösningen.
