# AlgorithmLib/
Denna katalog innehåller biblioteket med algoritmer:

**SortingManager.cs:** Innehåller implementationer av olika sorteringsalgoritmer.


**SearchingManager.cs:** Innehåller implementationer av olika sökalgoritmer.


Dessa klasser är avsedda att användas för att jämföra prestanda och effektivitet hos olika algoritmer.

# GMI24H_VT25_SortSearch_Labb_/
Denna katalog innehåller laborationskoden:


**Program.cs:** Huvudprogrammet som kör laborationen.


**LogEntry.cs:** En modellklass som representerar en rad i loggfilen som ger struktur åt varje loggrad så att den kan sorteras och analyseras på olika sätt. Innehåller även ToString för att skriva ut posten i korrekt format.


Innehåller:
* Timestamp – tidpunkt för loggposten
* IpAddress – IP-adressen som gjorde anropet
* Method, Path – HTTP-metod och sökväg
* StatusCode – HTTP-statuskod


**RandomLogGenerator.cs:** Klass som genererar loggposter (LogEntry) med hjälp av slumpmässiga, men reproducerbara, värden.
Metoden GenerateLogs(int count, int seed) skapar en angiven mängd loggar. Med samma seed genereras alltid samma datasekvens - perfekt för testning!


