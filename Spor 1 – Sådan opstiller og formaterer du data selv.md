### Hvilken type af data har du?  

Før du kan begynde at opstille og formatere din data, skal du finde ud af, hvilken type af data du har. Her skelner vi imellem *occurrence data* og *sampling event data*.  

Du har et ***occurrence*** datasæt, hvis det indeholder:  

* Information om specifikke artsfund
* Information om hvornår arterne er fundet
* Information om hvor arterne er fundet henne

Detaljegraden af occurrence data kan variere meget, og indsamlingen af data er ikke organiseret men derimod typisk præget af tilfældighed.

Du har et ***sampling event*** datasæt, hvis det indeholder:  

* Information om specifikke artsfund
* Information om hvornår arterne er fundet
* Information om hvor arterne er fundet henne
* Information om hvordan du har indsamlet data
* Eventuelle detaljer om omstændighederne for indsamlingen såsom temperatur eller jordbundsforhold

Detaljegraden af sampling event data er typisk høj, og indsamlingen af data er præget af at være organiseret og følger som regel en bestemt standardiseret protokol.  

Nedenfor kan du finde vejledning til, hvordan du opstiller og formaterer dit datasæt afhængigt af, hvilken type det er. Når dit datasæt er klar, sender du det til [DanBIF](mailto:danbif@snm.ku.dk), og så tjekker vi, at alt er, som det skal være.

#### Occurrence data  

For occurrence data leveres der ét regneark, hvor data opstilles i rækker og kolonner. Hver række repræsenterer ét artsfund, og hver kolonne repræsenterer én type af information om det artsfund. Kolonnerne skal navngives, så de passer til termerne, som GBIF bruger (Darwin Core standard). Nogle kolonner er obligatoriske, og for flere er der bestemte retningslinjer for, hvordan data skal formateres. Men selv for kolonner, der ikke kræver bestemt formatering, er det generelt en god ide at sørge for, at man er konsistent i den måde, som man angiver sin data på.  

Vi har samlet al relevant information om opstilling og formatering af occurrence data i et regneark. Regnearket består af tre dele:  

1. En oversigt over *udvalgte* GBIF-kolonner med deres navn og en forklaring på deres indhold samt eventuelle bestemte formateringsregler. Her finder du også links til yderligere information (bl.a. finder du i bunden et link til en oversigt over *alle* tilgængelige GBIF-kolonner), og der er en kolonne, hvor du kan udfylde med spørgsmål til os.
2. Et eksempel-ark med de *udvalgte* GBIF-kolonner, som kan kopieres og bruges til opstilling af din data.
3. Et separat ark med yderligere information om de tre licenser, som man kan vælge imellem for at angive andres brugsrettigheder over ens datasæt.

**Regneark:**<br> 
[![Hent occurrence data regneark][1]][2]

[2]: https://github.com/NHMDenmark/DanBIF-Wiki/raw/main/Wiki/Downloads/Occurrence_data_regneark.xlsx
[1]: https://raw.githubusercontent.com/NHMDenmark/DanBIF-Wiki/main/Wiki/Billeder/excel-template2.png (Hent occurrence data regneark)
  
Brug informationen i regnearket til at opstille og formatere din data korrekt. Hvis du har nogle spørgsmål, kan du bruge kolonnen i regnearket og sende det til os, eller du kan [sende os en mail](mailto:danbif@snm.ku.dk) med dine spørgsmål.

Derudover kan du bruge [GBIFs data validator](https://www.gbif.org/tools/data-validator) til at tjekke, om dit datasæt er opstillet og formateret korrekt. Det kræver, at man har en bruger på GBIFs hjemmeside, men oprettelsen er utrolig nem - man skal kun angive et brugernavn, en mailadresse og en adgangskode.

#### Sampling event data  

For sampling event data leveres der to regneark. Det ene indeholder data om, *hvor*, *hvornår* og *hvordan* du har gjort dine artsfund, og det andet indeholder data om, *hvad* du har fundet. Hvis man har et sampling event datasæt vil man ofte have flere artsfund, som er gjort på præcis det samme sted og tidspunkt (eller i samme tidsinterval). Ved at adskille artsfundene fra data relateret til selve dataindsamlingen behøver man kun indføre gentagne dataindsamlinger én gang i sit datasæt. Hvert artsfund bliver derefter koblet til selve dataindsamlingen med et unikt ID, som går igen i begge regneark. Denne bestemte opsætning af data giver mulighed for, at man efter publicering i GBIFs dataportal kan sortere og fremsøge artsfundene baseret på separate dataindsamlinger, hvilket kan være meget brugbart for visse typer af projekter og undersøgelser.

For begge regneark gælder det, at data opstilles i rækker og kolonner. Hver række repræsenterer én dataindsamling (det ene regneark) eller ét artsfund (det andet regneark), og hver kolonne repræsenterer én type af information om den dataindsamling/det artsfund. Kolonnerne skal navngives, så de passer til termerne, som GBIF bruger (Darwin Core standard). Nogle kolonner er obligatoriske, og for flere er der bestemte retningslinjer for, hvordan data skal formateres. Men selv for kolonner, der ikke kræver bestemt formatering, er det generelt en god ide at sørge for, at man er konsistent i den måde, som man angiver sin data på. 

Vi har samlet al relevant information om opstilling og formatering af sampling event data i et regneark. Regnearket består af 5 dele:

1. En oversigt over *udvalgte* GBIF-kolonner for dataindsamlingen med deres navn og en forklaring på deres indhold samt eventuelle bestemte formateringsregler. Her finder du også links til yderligere information (bl.a. finder du i bunden et link til en oversigt over *alle* tilgængelige GBIF-kolonner), og der er en kolonne, hvor du kan udfylde med spørgsmål til os.
2. En oversigt over *udvalgte* GBIF-kolonner ligesom 1. men for artsfundene.
3. Et eksempel-ark til data om dataindsamlingen med de *udvalgte* GBIF-kolonner, som kan kopieres og bruges til opstilling af din data.
4. Et eksempel-ark ligesom 3. men til data om artsfundene.
5. Et separat ark med yderligere information om de tre licenser, som man kan vælge imellem for at angive andres brugsrettigheder over ens datasæt.

**Regneark:**<br> 
[![Hent sampling event data regneark][3]][4]

[4]: https://github.com/NHMDenmark/DanBIF-Wiki/raw/main/Wiki/Downloads/Sampling_event_data_regneark.xlsx
[3]: https://raw.githubusercontent.com/NHMDenmark/DanBIF-Wiki/main/Wiki/Billeder/excel-template2.png (Hent sampling event data regneark)


Brug informationen i regnearket til at opstille og formatere din data korrekt. Hvis du har nogle spørgsmål, kan du bruge kolonnen i regnearket og sende det til os, eller du kan [sende os en mail](mailto:danbif@snm.ku.dk) med dine spørgsmål. Du kan finde mere information om [sampling event data](https://www.gbif.org/sampling-event-data) på GBIFs hjemmeside.

Derudover kan du bruge [GBIFs data validator](https://www.gbif.org/tools/data-validator) til at tjekke, om dit datasæt er opstillet og formateret korrekt. Det kræver, at man har en bruger på GBIFs hjemmeside, men oprettelsen er utrolig nem - man skal kun angive et brugernavn, en mailadresse og en adgangskode.