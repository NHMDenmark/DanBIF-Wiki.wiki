Når data er publiceret i GBIF, er det efterfølgende muligt at genpublicere nye versioner af datasættet. Der kan være behov for dette, hvis der er blevet lavet ændringer i datasættet, eller hvis datasættet er blevet udvidet med flere artsfund.

Hvis data er publiceret gennem DanBIFs IPT, kan du bruge din egen konto til at genpublicere datasættet med den nye version. Du kan også sende den nye version til [DanBIF](mailto:danbif@snm.ku.dk), og så sørger vi for genpubliceringen.

Hvis man selv ønsker at stå for genpubliceringen, er det vigtigt, at den nye version opfylder følgende punkter:

* Filnavnet skal være det samme som for den forrige version
* Der må ikke være tilføjet eller fjernet kolonner
* Navnene på kolonnerne må ikke være blevet ændret
* Rækkefølgen på kolonnerne skal være den samme som i den forrige version 

Hvis et eller flere af ovenstående punkter ikke er opfyldt, må du [kontakte DanBIF](mailto:danbif@snm.ku.dk) for at få hjælp til genpubliceringen.

Udover at opfylde de ovenstående punkter skal datasættet indeholde unikke occurrenceIDs for hvert af artsfundene. Alle artsfund i den første/forrige version vil allerede have fået tildelt unikke occurrenceIDs, og disse skal forblive de samme. På denne måde vil eventuelle ændringer blive genpubliceret til de korrekte artsfund (fx ombestemmelse af art). Hvis den nye version indeholder nye artsfund, skal du sørge for at tildele disse unikke occurrenceIDs, der svarer til formatet af de andre occurrenceIDs i datasættet. Nye artsfund skal desuden overholde de samme retningslinjer for opstilling og formatering, som gælder for resten af datasættet.

**OBS!** Ved genpublicering af et datasæt overskrives den tidligere version med den nye og opdaterede version. Det er derfor vigtigt, at den nye version indeholder tidligere publicerede artsfund udover eventuelt nytilføjede artsfund. Man må gerne fjerne enkelte tidligere publicerede artsfund fra datasættet, hvis årsagen er velbegrundet. Man skal dog være opmærksom på, at man vil få en meddelelse fra GBIF, hvis der fjernes en betydelig andel af tidligere publicerede artsfund fra datasættet.

### Trin for trin vejledning

VIGTIGT! Sørg for at filen opfylder punkterne beskrevet ovenfor. Dernæst kan du følge denne vejledning.

Første skridt er at sørge for, at filen med datasættet er gemt som en csv-fil, og at filnavnet er identisk med filnavnet for den forrige version. Derefter følger du nedenstående vejledning:

1. Gå ind på hjemmesiden for [DanBIFs IPT](https://ipt.danbif.dk)
1. Klik "LOGIN" i højre hjørne og log ind med din bruger
1. Vælg "Manage Resources" fra menuen øverst på siden
1. Find dit datasæt på listen og vælg det
1. Under "Source Data" klikker du på "+ Add" i øverste højre hjørne (hvorefter der popper en boks op)
1. Fanen "File" burde være valgt allerede, men ellers vælg fanen "File" og klik på "Choose files"
1. Find og vælg din fil - OBS! Filen skal være i csv
1. Hvis filnavnet er identisk med den forrige versions, bliver du spurgt, om du vil overskrive den gamle version med den nye - vælg "Confirm" og klik derefter på "Upload"
1. Tjek at informationen om antallet af rækker og kolonner under filnavnet ser korrekt ud
1. Rul ned til "Publication" og klik på "Publish" i øverste højre hjørne

Herefter bliver du dirigeret videre til en ny side, hvor du kan se, om genpubliceringen var succesfuld eller ej. Hvis IPT'en melder fejl, kan du bruge dens afrapportering til at finde fejlen. Efter fejlene er blevet rettet, kan du prøve at genpublicere igen (følg punkt 5-11 men vælg versionen med fejlrettelserne).

Når den nye version er blevet succesfuldt genpubliceret, mangler der stadig et sidste skridt, før du kan se den nye version i GBIFs dataportal. GBIFs register skal registrere, at der er en ny version og derefter optage den, hvorefter den kan ses i GBIFs dataportal. Denne proces kan tage nogle dage, men hvis der går over en uge, kan du [kontakte DanBIF](mailto:danbif@snm.ku.dk) og bede om hjælp.   