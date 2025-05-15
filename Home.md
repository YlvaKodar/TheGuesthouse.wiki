Welcome to the TheGuesthouse wiki!

# Asignment:
Obs: Det här är Ylvas sammanfattning, läs uppgiften i sin helhet i PDF-en.
"Ni driver ett mindre pensionat och nu är det dags att skriva ett system som hantera bokningar.
All information, som applikationen hanterar, ska finnas i en databas, som ni själva skriver. Allt som
applikationen ”gör” ska kunna göras genom en Thymeleaf-site, som ni också bygger."
Obs: Applikationen är inte till för kunder, utan pensionatets personal.

Denna uppgift utförs i grupper om 3-4 personer. Det ingår i uppgiften att tillsammans i gruppen fundera ut hur er site ska
se ut och hur ni ska bygga era entititer, controllers, repos, servicar, dto:er mm. på ett funktionellt och bra sätt.

## Funktionskrav för G:
Applikationen ska kunna hantera ett antal rum, kunder och bokningar.
### Kunder
Kunduppgifter ska kunna
- registreras
- redigeras
- deletas (förutsatt att de ej har aktiv bokning).
### Rum och bokningar
- Rum ska kunna bokas en eller flera nätter.
- Bokningar ska kunna redigeras eller avbokas.
- Rum ska ej kunna dubbelbokas.

## Funktionskrav för VG:
Förutom krav för G skall följande krav uppfyllas:
### Olika sorters rum
Applikationen ska hantera flera olika sorters rum: enkelrum och dubbelrum (av minst två olika storlekar?).
### Extrasängar
Vid bokning av dubbelrum ska det finnas möjlighet att sätta in extrasängar.
Upp till två extrasängar kan sättas in; antal sängar beror på rummets storlek.
### Sökning
Man ska kunna få fram bokningsbara rum genom att söka på datum-interval och antal personer.

## Allmänna krav
### Appen
- Appen byggs med Spring Boot och Hibernate.
- Det ska finnas en Thymeleaf-site som interagerar med systemet.
- Ett Controller-lager ska ta emot requests och serva ut Thymeleaf-mallar.
- Ett Service-lager ska hålla affärslogik och transfera mellan Entity-objekt och Dto-Objekt i din kod.
- Det ska finnas vettiga felmeddelanden och återkopplingar som bekräftar användarens integration med systemet.
- Kod ska täckas av enhetstester i största möjliga mån.
### Datahantering
- Databasen ska skrivas Code first.
- Validerings-annoteringar i modell-klasserna ska säkerställa att datat som skickas in till databasen är på korrekt utformat.
- All data ska vara persistent, dvs. alla dataändringar som görs från Thymeleaf-mallarna ska sparas i databasen.
### Övrigt
- I uppgiften ingår att arbeta agilt (se nedan).
- Sigrun ska bjudas in som colaborator till Github-repot.

## Arbetssätt
### Inledande sprintplanering
I början av arbetet, ha en sprintplanerings-session med hela gruppen:
- Gå igenom alla krav och bryt ner dem i detalj.
- Gör en scrumboard med lapppar för alla steg (tickets).
### Under arbetets gång
- Jobba konsekvent med tickets; ta en ticket och flytta på scrumboarden för att visa var du är i processen.
- Parprogrammera gärna.
- Ha återkommande avstämningar (daily scrums) med hela gruppen.
### Tänk på
Ha öppen kommunikation, närvara på mötena, återkoppla till gruppen.
Be om hjälp om du inte kan göra din grej eller önskar dig en genomgång.
Det är alltid ok att säga till om nåt känns jobbigt eller fel.

## Redovisning
Redovisning 28 maj. Redovisningen motsvarar en sprintdemo:
Visa att alla spec funkar, hur koden är uppbyggd, samt berätta om er process.

# Uppgiften i sin helhet
[Inlämningsuppgift_2024.pdf](https://github.com/user-attachments/files/20228736/Inlamningsuppgift_2024.pdf)
