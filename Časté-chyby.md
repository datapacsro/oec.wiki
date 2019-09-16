# Časté chyby

### Signature authority is different than expected
Signature authority znamena, ze sa pokusate komunikovat s eKasa systemom so zlym certifikatom.
Bud mate
* Nastavene produkcne prostredie eKasa a testovacie autentifikacne a identifikacne udaje
* Nastavene testovacie prostredie eKasa a produkcne autentifikacne a identifikacne udaje

### 502 Bad gateway
Zariadenie OEC po zapnuti potrebuje urcity cas kym nabehne. Kym nie je plne dostupne hlasi pri requestoch chybu 502. Nabeh trva zvycajne do 90s.
