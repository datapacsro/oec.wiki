Zmena letného a zimného času v OEC je
* Automatická v prípade správne nakonfigurovaného NTP servera
* Manuálna ak nie je nakonfigurovaný NTP server. V tom prípade použite na synchronizáciu času metódu ```setTime```
```
POST http://<adresa>/oec/api/time/2019-06-09T20:46:00
```

