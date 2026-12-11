# Hent egenandelsfritakstatus – leverandørtilgang

Endepunkt for EPJ-leverandører som skal sjekke om en borger er fritatt fra å betale egenandel, **på vegne av en behandler med personlig avtale** om direkte oppgjør med Helfo.

Endepunktet krever **ikke** innlogget bruker. Klienten autentiserer seg med HelseID `client_credentials`, og behandleren oppgis i request-body (`behandlerIdent`). Det gjør at også helsesekretærer og annet hjelpepersonell kan gjøre oppslag for behandleren, og at oppslag kan gjøres uten at behandleren har en aktiv innlogging.

Se [Velg riktig API](../index.md#velg-riktig-api) for når dette endepunktet skal brukes, og [Leverandørens ansvar](../index.md#leverandorens-ansvar) for krav til leverandøren.

Fritak gjelder hvis borgeren har innvilget frikort for det kalenderåret tjenestedatoen faller i.

**Reservasjon:** Borgere kan reservere seg mot den automatiske frikortordningen. For borgere med reservasjon vil tjenesten alltid svare negativt (`harEgenandelsfritak: false`). Borgere med reservasjon må selv fremvise frikortbevis.

!!! warning "Krav: cache svar på klientsiden"
    For å unngå unødvendige, duplikate oppslag skal svar caches på klientsiden. Se [Caching og duplikate oppslag](#caching-og-duplikate-oppslag).

!!! warning "Krav: leverandøren skal logge hvem som utfører oppslaget"
    NAV ser bare hvilken EPJ-klient som gjorde oppslaget og hvilken behandler det ble gjort på vegne av. Leverandøren er selv ansvarlig for å logge hvilken person som faktisk utførte oppslaget. Dersom en helsesekretær gjør et oppslag for en lege, skal dette kunne etterprøves i ettertid.

---

## Endepunkt

| Felt         | Verdi                                                                         |
|--------------|-------------------------------------------------------------------------------|
| **Path**     | `/api/frikortsporring/leverandortilgang/v1`                                   |
| **Metode**   | `POST`                                                                        |
| **Auth**     | HelseID DPoP-token, `client_credentials` (scope: `hdir:frikortsporring-leverandortilgang/read`) |

Token må hentes med `resource=hdir:frikortsporring-leverandortilgang`. Et token for `hdir:frikortsporring` gir **ikke** tilgang til dette endepunktet, og omvendt. Se [HelseID-oppsett](../index.md#helseid).

---

## Request

### Headers

| Header          | Påkrevd | Verdi                                                      |
|-----------------|---------|------------------------------------------------------------|
| `Authorization` | Ja      | `DPoP <helseid-token>`                                     |
| `DPoP`          | Ja      | DPoP-bevis. Må være bundet til request-URI og HTTP-metode. |
| `Content-Type`  | Ja      | `application/jose`                                         |
| `Correlation-Id`| Nei     | Valgfri UUID for sporing. Hvis ikke angitt, genererer API-et en ny ID. Returneres alltid i responsen. |

### Request body

Request-body sendes som en JWE-kryptert streng, se [JWE-kryptering](../kryptering_av_request.md). Det dekrypterte innholdet skal være:

```json
{
  "borgerIdent": "12345678901",
  "tjenestetypeKode": "LE",
  "tjenestedato": "2026-06-15",
  "behandlerIdent": "10987654321"
}
```

### Felter i request

| Felt              | Type   | Påkrevd | Beskrivelse                                                                            |
|-------------------|--------|---------|----------------------------------------------------------------------------------------|
| `borgerIdent`     | String | Ja      | Fødselsnummer eller D-nummer (11 siffer) for borgeren det gjøres oppslag for.           |
| `tjenestetypeKode`| String | Ja      | Kode for tjenestetype. Se [kodeverk](../generelt/kodeverk.md) for gyldige verdier.     |
| `tjenestedato`    | String | Ja      | Dato for behandlingen (ISO 8601, `YYYY-MM-DD`). Fritaksstatus vurderes for denne datoen. |
| `behandlerIdent`  | String | Ja      | Fødselsnummer eller D-nummer (11 siffer) til **behandleren** med personlig avtale med Helfo som oppslaget gjøres på vegne av. Skal **ikke** være identen til hjelpepersonellet som utfører oppslaget. |

### Avtalekontroll

Avtalekontrollen gjøres **kun** mot personlig avtale for `behandlerIdent`, og vurderes for dagens dato.

- Avtale på virksomhet (organisasjonsnummer) gir **ikke** tilgang til dette endepunktet. Virksomheter med avtale på organisasjonsnummer (f.eks. apotek og bandasjister) skal bruke [Hent egenandelsfritakstatus](hent_frikortstatus.md).
- `pid` og organisasjonsnummer i tokenet brukes ikke i avtalekontrollen.
- Dersom `behandlerIdent` ikke har aktiv personlig avtale, returneres `403 Forbidden` med feilkode `INGEN_TILGANG`.

---

## Response

Svaret har samme format som [Hent egenandelsfritakstatus](hent_frikortstatus.md#response), både ved suksess og feil. Se der for response body, response headers, feilformat og feilkoder.

### HTTP-statuskoder

| Statuskode                  | Beskrivelse                                                                       |
|-----------------------------|-----------------------------------------------------------------------------------|
| `200 OK`                    | Oppslaget var vellykket. Se [response body](hent_frikortstatus.md#response-body-200-ok). |
| `400 Bad Request`           | Ugyldig request: ugyldig JWE, ugyldig JSON, valideringsfeil, eller `behandlerIdent` mangler eller er tom. |
| `401 Unauthorized`          | Autentisering feilet: token er ugyldig, utløpt eller har mer enn ett audience.     |
| `403 Forbidden`             | `behandlerIdent` har ikke aktiv personlig avtale med Helfo, eller tokenet har feil audience/scope for leverandørtilgang. |
| `404 Not Found`             | Ukjent API-path.                                                                  |
| `405 Method Not Allowed`    | HTTP-metode er ikke tillatt for dette endepunktet.                                |
| `429 Too Many Requests`     | For mange forespørsler sendt på kort tid. Vent i henhold til `Retry-After`.      |
| `500 Internal Server Error` | Uventet feil på serversiden.                                                      |

---

## Caching og duplikate oppslag

For å unngå unødvendige kall til tjenesten skal det i utgangspunktet kun sendes **én spørring per borger per døgn per behandler**.

Et duplikat-oppslag er et oppslag som er identisk med et oppslag gjort tidligere samme døgn for samme behandler, altså samme `borgerIdent`, `tjenestedato`, `tjenestetypeKode` og `behandlerIdent`. Det gjelder også når oppslagene er gjort av ulike personer, f.eks. to helsesekretærer som slår opp samme pasient for samme lege.

Det forventes at journalsystemet tar vare på svar fra siste døgn, slik at det ikke kjøres flere identiske oppslag innenfor samme døgn.

---

## Eksempler

### Request

```http
POST /api/frikortsporring/leverandortilgang/v1 HTTP/1.1
Host: frikortbifrost.nav.no
Authorization: DPoP eyJhbGciOiJSUzI1NiIsInR5cCI6ImF0K2p3dCJ9...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIsImFsZyI6IkVTMjU2Iiw...
Content-Type: application/jose
Correlation-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6

eyJhbGciOiJSU0EtT0FFUC0yNTYiLCJlbmMiOiJBMjU2R0NNIiwia2lkIjoiZnJpa29ydGJpZnJvc3QtZW5jLTIwMjYwMzEyLTEifQ...
```

### Response — borger er fritatt

```http
HTTP/1.1 200 OK
Content-Type: application/json
Correlation-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6

{
  "harEgenandelsfritak": true
}
```

### Response — behandlerIdent mangler

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
Correlation-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6

{
  "correlationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "feilkode": "UGYLDIG_REQUEST",
  "melding": "Valideringsfeil: 'behandlerIdent' mangler",
  "timestamp": "1716283200000"
}
```

### Response — behandler mangler personlig avtale

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json
Correlation-Id: 3fa85f64-5717-4562-b3fc-2c963f66afa6

{
  "correlationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "feilkode": "INGEN_TILGANG",
  "melding": "Konsument har ikke en aktiv avtale med Helfo som gir tilgang til dette APIet",
  "timestamp": "1716283200000"
}
```

---

## Testdata

- **Borgere:** bruk [testpersonene](hent_frikortstatus.md#testpersoner) under Hent egenandelsfritakstatus. De gjelder for begge endepunktene.
- **Behandler (`behandlerIdent`):** må ha personlig avtale om direkte oppgjør i Helfos avtaleregister i testmiljøet. Se [Testdata for avtalekontroll](../index.md#testdata-for-avtalekontroll) for hvordan du oppretter en test-behandler i Syntpop og registrerer avtale i praksisinformasjon.
