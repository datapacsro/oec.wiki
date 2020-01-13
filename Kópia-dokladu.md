# Kópia dokladu

Datapac OEC poskytuje možnosť vytlačiť kópiu **posledného dokladu**. Kópia sa vytlačí na pripojenej tlačiarni alebo odošle e-mailom podľa špecifikovaného renderera.
> Za doklad sa okrem pokladničného dokladu považuje aj vklad, výber, úhrada faktúry a neplatný doklad.

> Upozornenie: Pri kópii dokladu sa použije defaultná šablona, ktorá je v OEC. Nie je možné použiť vlastnú šablonu.

Ak je potrebné vytlačiť kópiu iného ako posledného dokladu, tak je potrebné túto funkcionalitu zabezpečiť v pokladničnom/účtovnom systéme a do OEC poslať cez freeprint. 

> Upozornenie: Kópia dokladu vytlačená cez freeprint musí spĺňať požiadavky zákona o ERP a ďalších zákonov platných v SR. Zodpovednosť za súlad so zákonom v prípade tlače cez freeprint je na pripojenom pokladničnom/účtovnom systéme.

## API volanie kópie dokladu
```
Content-type: application/json
GET /oec/api/receipt/{CashRegisterCode}/{DateTime}/{ReceiptNumber}
```

### Príklad
```
Content-type: application/json
GET  http://localhost:63329/api/receipt/88812345678900001/2019-06-18T16:02:12/3480
```

Ak je v BODY uvedený renderer, použije sa.
```
Content-type: application/json
GET  http://localhost:63329/api/receipt/88812345678900001/2019-06-18T16:02:12/3480
BODY
{"ReceiptRenderer": {
                              "Renderer": "email",
                              "EmailHeaders": {
                                            "To": "destination@destination.com",
                                            "Subject": "Doklad: 16007OP01000003"
                              }
}
```

