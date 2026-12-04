# Pillai Reset 2.0

En personlig utviklingsapp med valgfri ukentlig vennekonkurranse.

## Hva er nytt i 2.0

- Mørkere, roligere skoggrønt grensesnitt med tydeligere hierarki og større trykkflater.
- Søvnmodul: registrer datoen du våknet, leggetid og oppvåkning. Søvnlengde beregnes også når natten går over midnatt.
- Søvnregistreringer valideres, og appen hindrer to nattesøvnregistreringer for samme oppvåkningsdato.
- Søvnoversikt med gjennomsnitt og historikk siste 30 dager, samt søvnlengde siste uke.
- Søvnkort på forsiden.
- Balanserte standardforslag for årsplanen: 500 studietimer, 120 treningsøkter, 3000 sider, 70 % vanemål, 10 000 kr spart og 8 karrierehandlinger. Alle tall kan redigeres.
- Hurtiglogg for trening ber om faktisk varighet, og studieloggen ber om emnevalg når flere emner finnes.
- Vennekoder i nytt format (`PILLAI2:`) deler ukens vaneprosent, lengste daglige rekke, studietimer, treningsøkter og gjennomsnittlig søvnlengde.
- Eldre vennekoder (`DETOX1:`) kan fortsatt leses.
- Service worker-cache er versjonert på nytt slik at GitHub Pages-brukere får de nye filene.
- Eksisterende lagringsnøkkel og dataversjon er beholdt. Eldre sikkerhetskopier uten søvnsamlingen migreres ved import.

## Viktig om data og venner

- Data lagres lokalt på hver enhet i nettleserens localStorage. Det finnes ingen server eller automatisk synkronisering.
- Vennekonkurransen fungerer med manuelle ukeskoder. Alle må kopiere og sende en ny kode når de vil oppdatere tallene.
- Koden deler bare visningsnavn, uke/dato, vaneprosent, lengste rekke, studietimer, treningsøkter og gjennomsnittlig søvnlengde. Ikke del koden offentlig.
- Appen kan ikke automatisk oppdage når du sovner eller våkner. Du må registrere dette selv.
- Ta en JSON-sikkerhetskopi før du oppdaterer GitHub Pages. Ikke slett nettleserdata før du har kontrollert sikkerhetskopien.

## Publisering på GitHub Pages

1. Eksporter JSON-backup fra den eksisterende appen.
2. Pakk ut ZIP-filen.
3. Last opp alle filene direkte i roten av `Pillai-reset`-repositoryet.
4. Commit endringene til `main`.
5. Vent på grønn status under Actions.
6. Åpne appen på nytt. Hvis gammel versjon vises, lukk appen helt og åpne den igjen; service worker-cache er oppdatert til `pillai-reset-v6`.
7. Kontroller dataene før du fortsetter å registrere.

## Teststatus

- JavaScript syntakskontroll gjennomført for `core.js`, `views.js`, `year.js`, `app.js` og `sw.js`.
- Søvnlengde over midnatt testet.
- Bakoverkompatibel import av sikkerhetskopi uten `sleep`-samlingen testet.
- Ikke fullstendig ende-til-ende-testet i iOS Safari eller på en publisert GitHub Pages-instans.
