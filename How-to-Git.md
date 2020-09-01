## Workflow
Vi tenker å følge en workflow som sikkert mange er kjent med som heter Gitflow.

## Brancher
Når man jobber med en feature / task så lager man først en branch utifra 'master' med et navn som beskriver delen eller featuren man jobber med. Husk å legge til en referanse i commit-meldingen til hvilken issue det bidrar til i form av en #<issuu-id>.

`git checkout -b <navn>` der navn er navnet på den nye branchen

`git push --set-upstream origin dev` for å gjøre branchen tilgengelig for alle

_Branch: scorelabel._
Hvis man har gjort noe som bidrar til en issue nevner man taskens nummer i commit meldingen. 

_Commit melding_
"added logic to player score. #4"

Hvis man har lagt til noe som gjør at issuen skal closes kan man skrive i meldingen: 
"<beskrivelse> closes #4"

## Hvordan bruke git
Liten oppfriskning på litt git commands å huske på:

### Add & Commit
`git add .` - legger til alle filer som er endret lokalt inn i index. Kan også være lurt å kun adde de filene som faktisk er endret ved å bruke

`git commit -m <melding>` - committer alle filene og endringene som ligger inne i index. (Husk å referere til issue i meldingen med '#Task nummer' som du jobber med)

`git push origin <branch>` - pusher det du har committet i branchen din lokalt til remote slik at andre kan hente det ut ved pull.

`git pull origin <branch>` - henter alle endringer fra remote i <branch>. 
Kan også bruke:

`git pull` - henter alt fra remote inkludert nye brancher osv.

### Branching
`git checkout -b <feature_x>` - lager ny branch utifra den branchen du er aktiv i med navn <feature_x> og går inn i den.

`git checkout <checkout>` - bytter aktiv branch til < branch >.

`git branch -d <freature_x>` - sletter branchen med navn <feature_x>.

`git push origin <branch>` - pusher branchen < branch > til remote slik at den er tilgjengelig for andre. 

`git branch -a` - se alle brancher som ligger lokalt og på remote.

### Workflow i praksis
Eksempel på workflow:

**Steg 1:** Si vi har en task med id #6 og med beskrivelse: `Set up and handle touch input from user`

Da tar man først å oppretter en egen branch for dette ved å først sørge for at man er i dev branchen slik at man får riktig versjon og så sjekker at du er up-to-date her ved å pulle fra denne.

**Steg 2:** Da er man klar til å branche ut å begynne på oppgaven.
Da lager du først en ny branch enten med navn som beskrive issue eller feature id.

`git checkout -b handletouch` (evt. feature_6)

**Steg 3:** Man begynner så å jobbe med featuren og er klar til å committe noe som bidrar til issue-en men som ikke closer den. Da legger man først alt i index, så committer man det med referanse melding og så pusher man det til remote.

`git add .` - adder alle endringer til index

`git commit -m "Initialized touch input. #6"`

`git push origin handlekurv`

**Steg 4:** Man jobber så videre og ferdigstiller featuren slik at tasken kan closes. 

**Steg 5:** Når alt er på plass i branchen handletouch kan man så opprette en pull request med dev for å merge endringene inn her.

_PS! Husk å slette branchen når man er ferdig med en oppgave. Dette kan du gjøre ved kommandoen over for å slette lokalt og for å slette fra remote kan du gjøre det ved git push origin --delete <branch> i terminalen._