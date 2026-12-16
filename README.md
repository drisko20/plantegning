# Plantegning

Webapp til iPhone og PC til plantegninger på besigtigelser: sager med skadesoplysninger, etager, rum og vægge, inventar, døre og vinduer, farvemarkeringer, fotopunkter, fugtmålinger, areal af skader og PDF med skadesliste.

**Sikkerhed:** Alle sager og fotos gemmes kun på enheden, krypteret (AES-256) med din kode. Appen sender ingen data nogen steder hen, og den henter intet udefra. Dette repository indeholder kun appens kode, aldrig dine sager.

## Installer på iPhone
1. Åbn appens adresse i Safari.
2. Tryk på Del → "Føj til hjemmeskærm".
3. Åbn appen fra hjemmeskærmen og vælg en kode (mindst 6 cifre). Koden kan ikke nulstilles.

## Brug på PC
Åbn samme adresse i Chrome eller Edge. Sager flyttes mellem iPhone og PC med "Send sagen som låst fil" (adgangskode på mindst 8 tegn) og hentes med "+" → "Hent låst fil".

## Opdatering
Når filerne ændres, skal `VERSION` i `sw.js` sættes op, så iPhone henter den nye version. Luk appen helt og åbn den igen.
