# Doposielanie správ

Datapac OEC.LAN zariadenie podľa požiadaviek zákona zabezpečuje doposielanie správ. Implementuje tieto metódy.

## Automatické doposielanie cez časovač
Zariadenie sa každých 6 hodín snaží doposlať správy.

## Automatické doposielanie pri zistení online
Ak 3 po sebe idúce dátové správy sú v režime offline, OEC zastaví časovač a prestane automaticky doposielať správy keďže je predpoklad, že sa to nepodarí.
Pri každom novom doklade alebo polohe sa bude snažiť správu poslať online. Akonáhle sa podarí dátovú správu poslať online, spustí sa automatické doposielanie správ.

## Manuálne dosposlanie cez OECConfigurator
Pomocou OECConfigurátora je možné manuálne doposlať správy cez menu Doposlanie neodoslaných správ.

## Doposlanie cez API
OEC API poskytuje metódy

```GET /oec/api/resend/{CashRegisterCode} - začne doposielanie pre zvolenú pokladňu```

```GET /oec/api/resendAll - začne doposielanie pre všetky definované pokladne```

