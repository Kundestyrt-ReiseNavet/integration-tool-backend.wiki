## Før du starter på en oppgave
1. Teamet definerer oppgavene og har en felles "Defenition of Done".
2. Alle tasks er lagt inn i Integrasjonstest-siden på wiki, og har oppgaver har punkter i Tasken som skal integrasjonstestes.
3. Ta på seg en oppgave (en task)Snakk med gruppen før man tar på seg oppgaven, og bli enige om fordeligen. Dersom det er tomt for oppgaver må det settes opp et møte og planlegge hvilke oppgaver som skal prioriteres videre.

## Når du starter på en oppgave
1. Assign deg selv til tasken, eller følge tasken dersom man er flere som jobber på den sammen. 
2. Flytt tasken til "Development" i taskboardet og gjør det kjent med "Defenition og Done" og
Integrasjonstest for tasken.
3. Opprett en ny branch for tasken du jobber med utifra Master-branchen.
git checkout -b <#2000-Listevisning>

## Gjennomføringen av en oppgave
1. Push endringer til oppgavens branch, husk å inkludere navn på task i commit-meldingen slik at den linkes til tasken.
git push origin #2000-Listevisning
2. Sjekk av alt du gjør på tasken i "Defenition of Done".
3. Test all ny funksjonalitet lokalt ved en komponenttest. Testingen skal loggføres i testplanen.

## Ferdig med en oppgave
1. Sjekk av alt er checket av på "Defenition of Done".
2. Flytt tasken til "QA" i taskboardet og assign en person.
3. Send inn en pull-request for å merge branchen inn i "Master" når alt er ferdig testet lokalt. Assign en person til å gjennomføre QA.  
git add .
git commit -m "Handle user input. #2000"
4. Slett branchen.
git push origin --delete <branch>
5. Oppdater listen for regresjonstest dersom man legger til ny funksjonalitet
git branch -d <branch>

## Testing av en oppgave
1. Sett tasken til "Testing" i taskboardet og assign en person.
3. Gjennomfør regresjonstest
4. Fyll ut informasjonen i tabellen for testplan etter gjennomført testing.
5. Hvis alt går etter planen, flytt task til Closed. Hvis noe ikke blir godkjent følg fremgangsmåte fra
testplan