# Ofte stilte spørsmål (FAQ)

## Generelt

??? question "Kan tjenesten testes fra internett?"
    Ja. Testmiljøet er tilgjengelig fra internett på `https://frikortbifrost.ekstern.dev.nav.no`. Du trenger et gyldig HelseID-token fra testmiljøet for å autentisere deg.

??? question "Har dere en Slack-kanal?"
    Ja. Send e-post til [frikort.teknisk@nav.no](mailto:frikort.teknisk@nav.no) dersom du ønsker å bli lagt til.

??? question "Hvor finner jeg OpenAPI-spesifikasjonen?"
    OpenAPI 3.1-spesifikasjonen er tilgjengelig både som [YAML-fil](../frikortsporring-api.yaml) og via [Swagger UI](https://frikortbifrost.ekstern.dev.nav.no/swagger-ui/index.html).

## Kryptering

??? question "Hvorfor må requesten krypteres?"
    Selv om request-payloaden i seg selv kan virke uskyldig, avslører den at en borger har mottatt en bestemt helsetjeneste på en gitt dato. Dette regnes som sensitive personopplysninger. Helsedirektoratets policy krever ende-til-ende-kryptering av slike data i offentlig sky.

??? question "Trenger jeg et eget sertifikat for å signere requesten?"
    Nei. API-et bruker kun JWE-kryptering, ikke signering. Du trenger derfor ikke et eget sertifikat — kun den offentlige nøkkelen fra [JWK-endepunktet](../endepunkter/jwk.md) for å kryptere requesten.

??? question "Hvor ofte roteres JWK-nøklene?"
    Nøkkelen kan roteres uten forvarsel. **Cache JWK lokalt og gjenbruk den ved oppslag.** Hent ny nøkkel fra [JWK-endepunktet](../endepunkter/jwk.md) før den cachede nøkkelen utløper (`exp` angir utløpstidspunktet). Ikke hardkod nøkler lokalt.

## Autentisering

??? question "Vil spørringen kreve CPA?"
    Nei, tjenesten krever ingen CPA (samarbeidsavtale). Autentisering skjer utelukkende via HelseID.

??? question "Støttes vanlige Bearer-tokens?"
    Nei. API-et krever DPoP-baserte tokens. Vanlige Bearer-tokens blir avvist.

??? question "Hva er `resource`-parameteren, og er den lik i test og produksjon?"
    `resource`-parameteren sendes med i token-forespørselen til HelseID og gir et audience-avgrenset token mot API-et. Den **må** settes til `hdir:frikortsporring` for Frikortspørring og `hdir:frikortsporring-leverandortilgang` for leverandørtilgang. Verdien er den samme i både test og produksjon. Merk at dette er noe annet enn scope (`hdir:frikortsporring/read` / `hdir:frikortsporring-leverandortilgang/read`).

??? question "Hvordan registrerer jeg en klient i HelseID?"
    Opprett en klient i HelseID Selvbetjening og be om tilgang til riktig API og scope. Frikortsporring leverandortilgang-APIet må godkjennes av oss. Frikortsporring-APIet trenger ikke godkjenning. Fri. Se [Søke om tilgang i HelseID Selvbetjening](../index.md#soke-om-tilgang).

??? question "Hvilket API skal jeg bruke – Frikortspørring eller leverandørtilgang?"
    Se [Velg riktig API](../index.md#velg-riktig-api). Virksomheter med avtale på organisasjonsnummer (f.eks. apotek) og behandlere som selv er innlogget, kan bruke **Frikortspørring**. EPJ-leverandører som gjør oppslag på vegne av behandlere med personlig avtale, f.eks. når en helsesekretær gjør oppslaget, skal bruke **Frikortspørring leverandørtilgang**.

??? question "Hvorfor får helsesekretæren vår 403 når hun gjør oppslag?"
    På **Frikortspørring** kontrolleres avtalen mot `pid` til den innloggede brukeren. En helsesekretær har ikke egen avtale med Helfo, og oppslaget avvises. Bruk **Frikortspørring leverandørtilgang** og oppgi behandlerens ident i `behandlerIdent`. Se [Begrensninger med innlogget bruker](../index.md#begrensninger-med-innlogget-bruker).

??? question "Kan jeg bruke samme token til begge API-ene?"
    Nei. Hvert API har egen `resource` og eget scope, og tokenet må ha ett audience. Be om ett token per API.

??? question "Hvem logger hvem som gjorde oppslaget ved leverandørtilgang?"
    Leverandøren. NAV ser bare klienten og `behandlerIdent`. Leverandøren er pålagt å logge hvem som faktisk utførte oppslaget, slik at det kan etterprøves. Se [Leverandørens ansvar](../index.md#leverandorens-ansvar).

??? question "Gir avtale på virksomhet tilgang til leverandørtilgang?"
    Nei. Leverandørtilgang kontrollerer kun personlig avtale for `behandlerIdent`. Virksomheter med avtale på organisasjonsnummer skal bruke **Frikortspørring**.

??? question "Hva er forskjellen på personlig avtale og avtale på virksomhet?"
    Personlig avtale brukes når oppslaget gjøres på innlogget bruker, mens avtale på virksomhet brukes når oppslaget gjøres på organisasjonsnummer.  Se [forutsetningene på forsiden](../index.md#avtaler-for-helseaktorer) for mer.

??? question "Hvilken HelseID-flyt skal jeg bruke?"
    På Frikortspørring: `authorization_code` for personlig avtale og `client_credentials` for avtale på virksomhet. På leverandørtilgang: alltid `client_credentials`. Se også [HelseIDs token-endepunkt](https://utviklerportal.nhn.no/informasjonstjenester/helseid/bruksmoenstre-og-eksempelkode/bruk-av-helseid/docs/teknisk-referanse/endepunkt/token-endepunktet_no_nbmd) for detaljene.

??? question "Hvordan får jeg riktig testdata for avtalekontrollen?"
    For å komme gjennom avtalekontrollen må aktøren finnes i Helfos avtaleregister. Ved avtale på virksomhet må organisasjonsnummeret legges til, mens aktører med personlig avtale (typisk tannlege og lege) selv må opprette avtalen på personens fødselsnummer (`pid`-claimet). Kuhr har publisert en veiledning: [testdata.md](https://github.com/navikt/kuhr-krav-api-dokumentasjon/blob/main/testdata.md). Se også [Testdata for avtalekontroll på forsiden](../index.md#testdata-for-avtalekontroll). Dersom dere skal ha personlig avtale i produksjon, anbefaler vi å sette den opp i testmiljøet også, slik at integrasjonen testes med riktig oppsett.

## Funksjonalitet

??? question "Støtter tjenesten mengdespørring (batch-oppslag)?"
    Nei. API-et tilbyr kun enkeltoppslag. Dersom du tidligere har brukt mengdespørring, må hvert oppslag nå gjøres som separate kall mot API-et.

??? question "Når har jeg lov til å gjøre et oppslag?"
    Kun når det foreligger et tjenstlig behov — altså i forbindelse med behandling, utlevering eller oppgjør for en borger du eller virksomheten har en konkret relasjon til. Se [Riktig bruk og tjenstlig behov](../index.md#riktig-bruk-og-tjenstlig-behov).

??? question "Må jeg cache svarene på klientsiden?"
    Ja. Det skal i utgangspunktet kun sendes én spørring per borger per døgn per behandler/tjenesteyter. Se [Caching og duplikate oppslag](../endepunkter/hent_frikortstatus.md#caching-og-duplikate-oppslag).

??? question "Kan jeg slå opp historisk frikortstatus?"
    Ja, du kan angi en vilkårlig `tjenestedato` i requesten, men maks 2 år tilbake i tid. 

??? question "Hvilke tjenestetyper støttes?"
    Se [kodeverket](kodeverk.md) for en oversikt over gyldige tjenestetypekoder.
