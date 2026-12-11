# Endringslogg

| Dato       | Versjon | Beskrivelse                                                                                                                        |
|------------|---------|------------------------------------------------------------------------------------------------------------------------------------|
| 2026-12-10 | 1.12    | Nytt API «Frikortspørring leverandørtilgang» (`/api/frikortsporring/leverandortilgang/v1`). Veiledning for valg av API, søknad om tilgang i HelseID Selvbetjening og leverandørens ansvar for logging. |
| 2026-10-01 | 1.11    | Presiserer at JWK skal caches og at klientstatus kun brukes ved oppsett eller manuell kontroll, ikke i automatiserte oppslag.      |
| 2026-09-14 | 1.10    | Legger til krav om klientsidecaching og avsnitt om tjenstlig behov / riktig bruk.                                                  |
| 2026-09-10 | 1.9     | Spesifiserer resource og klientstatus miljøtilgjengelighet.                                                                        |
| 2026-09-10 | 1.8     | Legger til bedre veiledning for oppsett av HELFO-avtale i test.                                                                    |
| 2026-09-03 | 1.7     | API-et er prodsatt. Legger til veiledning om testdata og oppsett av avtale i avtaleregisteret.                                     |
| 2026-08-11 | 1.6     | Avtalekontroll mot Helfo er nå aktiv. Oppdaterer klientstatus-eksempler (helfoAvtale gir OK/FEIL) og fjerner «kommende»-forbehold. |
| 2025-06-17 | 1.5     | Legger til avsnitt (og punkt i FAQ) om avtaler for samhandlere på forsiden.                                                        |
| 2025-06-17 | 1.4     | Endrer fra JWKS til JWK på endepunkt. Oppdaterer testpersoner til Tenor-identer                                                    |
| 2025-06-04 | 1.3     | Legger til 404 og 405 endepunkter på alle API-endepunkter. Fjerner DPoP-feil fra 400-eksempler. Legger til Allow-header i docs.    |
| 2025-06-03 | 1.2     | Legger til testpersoner for 'Hent egenandelsfritakstatus'                                                                          | 
| 2025-06-02 | 1.1     | Legger til FAQ og info om hvorfor request må krypteres i 'Hent egenandelsfritakstatus'                                             | 
| 2025-05-26 | 1.0     | Første versjon av dokumentasjonen for API-et.                                                                                      | 