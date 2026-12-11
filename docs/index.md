# Frikortoppslag API

Frikortløsningen tilbyr API-baserte tjenester for samhandling med behandlere, apotek og andre aktører i helsesektoren som har avtale med Helfo om direkte oppgjør.

## Tjenesten

API-et brukes av helseaktører til oppslag av egenandelsfritakstatus for en borger. Oppslaget gir svar på om borgeren er fritatt fra å betale egenandel for en gitt tjeneste på en gitt dato, basert på frikort eller minstepensjonist-status.

Forespørselen sendes som en JWE-kryptert HTTP POST-request, og responsen returneres som ukryptert JSON.

## Forutsetninger

For å kunne bruke API-et må følgende være på plass:

1. Helseaktøren må være registrert hos Helfo med gyldig avtale om direkte oppgjør. Se neste avsnitt og [helfo.no](https://www.helfo.no/) for mer informasjon.
2. Helseaktøren/leverandør må ha en klient registrert hos HelseID med godkjent tilgang til riktig API (se [Velg riktig API](#velg-riktig-api) og [Søke om tilgang](#soke-om-tilgang)).
3. Request-body må krypteres med JWE (se [JWE-kryptering](kryptering_av_request.md)).

### Avtaler for helseaktører { #avtaler-for-helseaktorer }

Helseaktører må ha en gyldig avtale om direkte oppgjør med Helfo. Avtalen kan være knyttet enten til virksomheten eller til en person.

- **Avtale på virksomhet**: typisk for aktører der oppslaget gjøres på organisasjonsnummer (f.eks apotek og bandasjister).
- **Personlig avtale**: typisk for behandlere (f.eks. lege, tannlege eller fysioterapeut).

Hvilken avtaletype som gjelder, må helseaktøren selv kjenne til og konfigurere integrasjonen etter.

### Velg riktig API

Frikortspørring tilbys gjennom **to separate API-er i HelseID**. De har ulik `resource`, ulikt scope og ulikt endepunkt, og et token for det ene API-et gir ikke tilgang til det andre.

| | **Frikortspørring** | **Frikortspørring leverandørtilgang** |
|---|---|---|
| **API i HelseID** | Helsedirektoratets API for frikortspørring | Helsedirektoratets API for frikortspørring leverandørtilgang |
| **Endepunkt** | [`/api/frikortsporring/helseid/v1`](endepunkter/hent_frikortstatus.md) | [`/api/frikortsporring/leverandortilgang/v1`](endepunkter/hent_frikortstatus_leverandortilgang.md) |
| **`resource`** | `hdir:frikortsporring` | `hdir:frikortsporring-leverandortilgang` |
| **Scope** | `hdir:frikortsporring/read` | `hdir:frikortsporring-leverandortilgang/read` |
| **Hvem er det for** | Behandler som selv er innlogget (personlig avtale), eller virksomhet med avtale på organisasjonsnummer (f.eks. apotek, bandasjist) | EPJ-leverandører som gjør oppslag på vegne av behandlere med personlig avtale |
| **HelseID-flyt** | `authorization_code` (personlig avtale) eller `client_credentials` (avtale på virksomhet) | `client_credentials` |
| **Avtalen kontrolleres på** | `pid` i tokenet (innlogget bruker), ellers organisasjonsnummer i tokenet | `behandlerIdent` i request-body. Kun personlig avtale. |
| **Hvem kan utføre oppslaget** | Kun behandleren selv (ved personlig avtale) | Behandleren eller hjelpepersonell (f.eks. helsesekretær) på vegne av behandleren |
| **Krever innlogget bruker** | Ja, ved personlig avtale | Nei |
| **Klientstatus** | [Ja](endepunkter/klientstatus.md) | Nei (foreløpig) |
| **Hvem logger hvem som utførte oppslaget** | HelseID-tokenet identifiserer innlogget bruker | Leverandøren, se [Leverandørens ansvar](#leverandorens-ansvar) |

#### Begrensninger med innlogget bruker

Ved personlig avtale på API-et **Frikortspørring** brukes `authorization_code`-flyten, og avtalekontrollen gjøres mot `pid` til den som er innlogget. Det gir to viktige begrensninger:

- **Kun behandleren selv kan gjøre oppslag.** Dersom en helsesekretær, resepsjonist eller annet hjelpepersonell er innlogget, er det deres `pid` som står i tokenet. De har ikke egen avtale med Helfo, og oppslaget avvises med `403 Forbidden`.
- **Tokenet er bundet til innloggingen.** Tokenet kan bare fornyes så lenge refresh-tokenet fra HelseID er gyldig. Levetiden oppgis i token-responsen og varer typisk en drøy arbeidsdag. Batchjobber og andre prosesser må derfor fullføres mens refresh-tokenet er gyldig, og oppslag for neste dags pasienter kan ikke gjøres uten at behandleren logger inn på nytt. Se [NHNs dokumentasjon om refresh-token](https://selvbetjening.nhn.no/docs#refresh-token).

!!! tip "Når skal leverandørtilgang brukes?"
    Praksiser der helsesekretærer eller annet personell som ikke er behandler gjør oppslag, skal bruke **Frikortspørring leverandørtilgang**. Det samme gjelder når oppslag skal gjøres uten at behandleren er innlogget, for eksempel innhenting av pasienter for neste dag i løpet av natten. Leverandørtilgang gjelder kun behandlere med **personlig avtale**. Virksomheter med avtale på organisasjonsnummer skal fortsatt bruke **Frikortspørring**.

Se også [HelseIDs token-endepunkt](https://utviklerportal.nhn.no/informasjonstjenester/helseid/bruksmoenstre-og-eksempelkode/bruk-av-helseid/docs/teknisk-referanse/endepunkt/token-endepunktet_no_nbmd) for detaljene om de to flytene.

## Miljøer

| Miljø      | Base-URL                                          |
|------------|---------------------------------------------------|
| Produksjon | `https://frikortbifrost.nav.no`                   |
| Test       | `https://frikortbifrost.ekstern.dev.nav.no`       |

---

## API-endepunkter

| Navn | Path | Metode | Beskrivelse                                                                                                                       |
|------|------|--------|-----------------------------------------------------------------------------------------------------------------------------------|
| [Hent egenandelsfritakstatus](endepunkter/hent_frikortstatus.md) | `/api/frikortsporring/helseid/v1` | POST | Sjekker om en borger er fritatt fra egenandel for en gitt tjenestetype på en gitt dato.                                           |
| [Klientstatus](endepunkter/klientstatus.md) | `/api/frikortsporring/helseid/v1/klientstatus` | POST | Verifiserer at integrasjonen er korrekt satt opp (autentisering, kryptering og avtaleforhold) ved oppsett eller manuell kontroll. |
| [Hent egenandelsfritakstatus – leverandørtilgang](endepunkter/hent_frikortstatus_leverandortilgang.md) | `/api/frikortsporring/leverandortilgang/v1` | POST | Som Hent egenandelsfritakstatus, men for EPJ-leverandører på vegne av en behandler med personlig avtale (`behandlerIdent`). |
| [Hent JWK](endepunkter/jwk.md) | `/api/frikortsporring/jwk` | GET | Henter offentlig JWK for JWE-kryptering.                                                                                          |

### Typer endepunkt

| Type | Content-Type | Beskrivelse |
|------|-------------|-------------|
| **POST/JWE** | `application/jose` | HTTP POST med JWE-kryptert JSON i request-body. Responsen returneres som ukryptert JSON (`application/json`). |
| **GET/JSON** | `application/json` | HTTP GET som returnerer JSON. |

---

## Autentisering og autorisasjon

### HelseID

API-et bruker **HelseID** for autentisering og autorisasjon. HelseID-tokenet **må** bruke **DPoP** ([RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449)) — vanlige Bearer-tokens er ikke støttet.

**Oppsett for Frikortspørring:**

1. Opprett en klient i HelseID Selvbetjening med tilgang til API-et **«Helsedirektoratets API for frikortspørring»**.
2. Konfigurer klienten med scope **`hdir:frikortsporring/read`**.
3. Ved token-forespørselen til HelseID **må** du sende med `resource`-parameteren satt til **`hdir:frikortsporring`**. Dette gir et audience-avgrenset token mot API-et. Verdien er den samme i test og produksjon.

**Oppsett for Frikortspørring leverandørtilgang:**

1. Opprett en klient i HelseID Selvbetjening med tilgang til API-et **«Helsedirektoratets API for frikortspørring leverandørtilgang»**.
2. Konfigurer klienten med scope **`hdir:frikortsporring-leverandortilgang/read`** og `client_credentials`.
3. Ved token-forespørselen til HelseID **må** du sende med `resource`-parameteren satt til **`hdir:frikortsporring-leverandortilgang`**. Verdien er den samme i test og produksjon.

For begge API-ene gjelder:

- Tokenet må ha **ett** audience. Be om token for ett API om gangen.
- Et token for det ene API-et gir ikke tilgang til det andre (`403 Forbidden`).
- Cache tokenet i henhold til `expires_in` i token-responsen. Ikke be om nytt token for hvert oppslag.

Mer informasjon om HelseID og oppsett:
[HelseID – NHN utviklerportal](https://utviklerportal.nhn.no/informasjonstjenester/helseid/)

### Søke om tilgang i HelseID Selvbetjening { #soke-om-tilgang }

Tilgang til API-ene søkes om i NHNs selvbetjeningsløsning for HelseID.

| API | Godkjenning |
|---|---|
| Frikortspørring (`hdir:frikortsporring/read`) | Gis automatisk når klienten ber om scopet. |
| Frikortspørring leverandørtilgang (`hdir:frikortsporring-leverandortilgang/read`) | Krever **manuell godkjenning** fra API-eier (Helsedirektoratet/NAV). |

| Miljø      | Selvbetjening                                                      |
|------------|--------------------------------------------------------------------|
| Test       | [selvbetjening.test.nhn.no](https://selvbetjening.test.nhn.no/)    |
| Produksjon | [selvbetjening.nhn.no](https://selvbetjening.nhn.no/)              |

**Steg for steg:**

1. **Bli leverandør i Helsenettet.** For å få klienter i produksjon må leverandøren ha signert NHNs leverandørvilkår. Se [Bli leverandør i Helsenettet](https://www.nhn.no/for-leverandorer/bli-leverandor-i-helsenettet). Testmiljøet kan tas i bruk før dette er på plass.
2. **Få tilgang til Selvbetjening** for virksomheten deres. Se [NHNs veiledning for tilgang til Selvbetjening](https://selvbetjening.nhn.no/docs#selvbetjening-access).
3. **Opprett klient i testmiljøet** i [selvbetjening.test.nhn.no](https://selvbetjening.test.nhn.no/). Velg klienttype etter [NHNs retningslinjer](https://selvbetjening.nhn.no/docs) (f.eks. multi-tenant for sentraliserte løsninger, eller klientmal for lokalt installerte EPJ-er).
4. **Be om tilgang til riktig API og scope** på klienten (se [Velg riktig API](#velg-riktig-api)).
    - **Frikortspørring:** tilgangen gis automatisk.
    - **Leverandørtilgang:** forespørselen får status «venter på godkjenning». Vi blir varslet automatisk og behandler forespørselen. Vi kan ta kontakt for å få mer informasjon om systemet og hvordan dere oppfyller [leverandørens ansvar](#leverandorens-ansvar), særlig loggingen av hvem som utfører oppslag.
5. **Implementer og test** mot testmiljøet med [testdata](#testdata-for-avtalekontroll).
6. **Gjennomfør kodegjennomgang hos HelseID** før produksjonssetting. Se [NHNs implementasjonsguide for klienter](https://selvbetjening.nhn.no/docs).
7. **Opprett klient i produksjon** i [selvbetjening.nhn.no](https://selvbetjening.nhn.no/) og be om tilgang til samme API og scope (punkt 4). Leverandørtilgang må godkjennes på nytt i produksjon.

Status på en tilgangsforespørsel kan ses i Selvbetjening. Spørsmål om godkjenning av leverandørtilgang kan sendes til [frikort.teknisk@nav.no](mailto:frikort.teknisk@nav.no). Spørsmål om selve Selvbetjening og HelseID rettes til NHN: [kundesenter@nhn.no](mailto:kundesenter@nhn.no).

### Kontroll av avtaleforhold

I tillegg til autentisering via HelseID kontrollerer API-et at oppslaget gjøres for en aktør med aktiv avtale med Helfo. Denne kontrollen gjøres mot Helfos register over avtaleforhold, og utføres **før** noe svar returneres.

#### Frikortspørring leverandørtilgang

Avtalen kontrolleres **kun** mot personlig avtale for `behandlerIdent` i request-body. Claims i tokenet (`pid`, organisasjonsnummer) brukes ikke. Avtale på virksomhet gir ikke tilgang. Mangler behandleren aktiv personlig avtale, returneres **`403 Forbidden`** med feilkode `INGEN_TILGANG`.

#### Frikortspørring

Registeret sjekkes i følgende rekkefølge, basert på informasjonen i claims fra HelseID-tokenet:

1. **Helsepersonellets fødselsnummer (PID-claim):** Dersom tokenet inneholder et PID-claim (innlogget helsepersonell), brukes fødselsnummeret til den innloggede brukeren for å slå opp i avtaleregisteret.
2. **Underenhetens organisasjonsnummer (`orgnr_child`):** Dersom det ikke finnes et PID-claim i tokenet, brukes organisasjonsnummeret til underenheten (child) for oppslag.
3. **Hovedenhetens organisasjonsnummer (`orgnr_parent`):** Dersom hverken PID-claim eller `orgnr_child` er tilgjengelig, brukes organisasjonsnummeret til hovedenheten (parent) for oppslag.

Dersom ingen av identifikatorene gir treff i avtaleregisteret, returnerer API-et **`403 Forbidden`** med feilkode `INGEN_TILGANG`.

#### Testdata for avtalekontroll

For å komme gjennom avtalekontrollen i testmiljøet må aktøren finnes i Helfos avtaleregister. Hvordan dette settes opp avhenger av avtaletypen:

- **Avtale på virksomhet (organisasjonsnummer):** Organisasjonsnummeret må legges til i avtaleregisteret manuelt. Kontakt oss.
- **Personlig avtale (typisk tannlege og lege):** Du kan selv finne en test-helseaktør som eksisterer eller opprette en i Syntpop. Ved Frikortspørring er det fødselsnummeret som sendes i `pid`-claimet. Ved leverandørtilgang er det fødselsnummeret som sendes i `behandlerIdent`.
    - Gå inn på https://syntpop.nhn.no/. Finn eller opprett en helseaktør. Den må eksistere med FNR og i HPR. Legg til gyldig rekvisisjonsrett og gyldig periode. Helst ikke velg en som er markert "Annen eier".
    - Deretter må du inn på https://praksisinformasjon.test.helsedirektoratet.no/. Logg inn med TEST-IDP og FNR til helseaktøren.
        - Helseaktør - Legg inn nødvendig informasjon (Bl.a. kreves e-post og telefonnummer for å registrere praksis)
        - Praksiser - Registrer en gyldig praksis for helseaktøren
        - Avtaler og samtykker - Registrer avtale om direkte oppgjør.

Etter dette er gjort må du forvente noe synk-tid før avtalen er registrert hos oss. Ta kontakt dersom den ikke er registrert innen 24 timer (du vil få 403 - Ingen gyldig HELFO-avtale).


!!! tip "Sett opp personlig avtale også i test"
    Behandlere med personlig avtale (typisk tannlege og lege) må sende med et HelseID-token med `pid` (behandlerens personlige ident/FNR). Avtalekontrollen er ikke like streng i testmiljøet, men dersom dere skal ha personlig avtale i produksjon anbefaler vi å sette den opp i testmiljøet også, slik at integrasjonen testes med riktig oppsett. Det inkluderer også å sende med orgnr_parent.

---

## Leverandørens ansvar ved leverandørtilgang { #leverandorens-ansvar }

Ved **Frikortspørring leverandørtilgang** identifiserer HelseID-tokenet bare EPJ-systemet og virksomheten, ikke personen som gjør oppslaget. NAV logger hvilken klient som gjorde oppslaget og hvilken `behandlerIdent` som ble oppgitt, men kan ikke se hvem som faktisk satt bak. Ansvaret for sporbarheten ligger derfor hos leverandøren.

Leverandøren er ansvarlig for:

1. **Korrekt `behandlerIdent`.** Oppslaget skal bare gjøres på vegne av en behandler som brukeren faktisk jobber for, og som borgeren har en behandlingsrelasjon til. EPJ-en skal hente `behandlerIdent` fra den aktuelle konsultasjonen/timen eller fra behandleren brukeren er knyttet til, og ikke la brukeren oppgi en vilkårlig ident.
2. **Logging av hvem som utfører oppslaget.** Leverandøren er selv ansvarlig for, og **pålagt** å, logge hvem som utfører hvert oppslag. Dersom en helsesekretær utfører et oppslag for en lege, skal det i ettertid kunne etterprøves hvem som gjorde oppslaget og på vegne av hvilken behandler. Loggen bør minst inneholde:
    - hvem som utførte oppslaget (bruker i EPJ-en, f.eks. hjelpepersonell)
    - hvilken behandler oppslaget ble gjort på vegne av (`behandlerIdent`)
    - hvilken borger det ble gjort oppslag på
    - tidspunkt
    - `Correlation-Id` fra responsen, slik at oppslaget kan kobles mot NAVs logg
3. **Utlevering av logg ved kontroll.** Ved mistanke om misbruk skal leverandøren eller virksomheten kunne fremlegge loggen for oppslaget.
4. **Tilgangsstyring i EPJ-en.** Bare personell med tjenstlig behov skal kunne gjøre oppslag, og bare på vegne av behandlere de jobber for.

Mangler i dette kan føre til at tilgangen til leverandørtilgang trekkes tilbake.

---

## Riktig bruk og tjenstlig behov

Oppslag mot API-et skal kun gjøres når det foreligger et **tjenstlig behov**, det vil si i forbindelse med behandling, utlevering eller oppgjør for en borger du (eller virksomheten) har en konkret relasjon til. Oppslag avslører sensitive personopplysninger og logges for sporbarhet og kontroll.

**Eksempler på akseptabel bruk, med tjenstlig behov:**

- En behandler slår opp en borger som er inne til time/behandling hos vedkommende.
- Et apotek eller en bandasjist slår opp en kunde ved utlevering av vare/resept.
- Oppslag i forbindelse med en planlagt konsultasjon der borgeren har en relasjon til behandleren/virksomheten.
- En helsesekretær slår opp en pasient som har time hos legen hun jobber for, med leverandørtilgang og legens `behandlerIdent`.

**Eksempler på uakseptabel bruk, uten tjenstlig behov:**

- Oppslag på personer du ikke har en behandlingsrelasjon til (f.eks er ugyldige grunner nysgjerrighet, familie, naboer, offentlig kjente personer).
- Oppslag av hele pasientlisten til en fastlege for å sitte med oppdatert frikortstatus for alle legens pasienter.
- Oppslag for andre formål enn å vurdere egenandelsfritak, f.eks. for å bygge egne registre.
- Oppslag med leverandørtilgang på vegne av en behandler borgeren ikke har time eller behandling hos.

Misbruk kan følges opp og føre til at tilgangen trekkes tilbake.

---

## OpenAPI-spesifikasjon

Swagger for OpenAPI: [SWAGGER - FRIKORTSPORRING-API](https://frikortbifrost.ekstern.dev.nav.no/swagger-ui/index.html)

En fullstendig OpenAPI 3.1-spesifikasjon for API-et er tilgjengelig:
[frikortsporring-api.yaml](frikortsporring-api.yaml)

---

## Endringslogg

Det føres en endringslogg for dokumentasjonen:
[Endringslogg](generelt/endringslogg.md)


## Kontakt
Ved spørsmål, ta kontakt på e-post:
**frikort.teknisk@nav.no**