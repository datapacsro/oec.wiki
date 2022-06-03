Od 1.7.2022 sa na Slovensku zrušia 1 a 2 centovky. Pri platbe hotovosťou bude výsledná suma účtu zaokrúhlená matematicky na násobky 5 centov.
Finančná správa nevyžaduje v súvislosti s eKasa žiadne úpravy dátovej správy a teda ani odosielanie výsledného zaokrúhlenia hotovosti. 
### Vyjadrenie FS:
> Štruktúra dátovej správy ostáva bez zmeny. ORP, v prípade platby v hotovosti, zašle do systému e-Kasa už zaokrúhlenú celkovú sumu dokladu (Amount). Iné údaje o zaokrúhlení v rámci dátovej správy už ORP na server e-Kasa zasielať nebude.
**V dátovej správe sa nebude uvádzať žiadny ďalší údaj o zaokrúhlení. Hodnota zaokrúhlenia nebude uvádzaná ako položka (Item) a nebude je priraďovaná žiadna sadzba dane z pridanej hodnoty**. Zaokrúhlenie nebude mať spätný vplyv na rozpis dane z pridanej hodnoty na pokladničnom doklade ani na hodnotu predávaných položiek. Hodnoty základu dane a dane z pridanej hodnoty sa vypočítajú z cien položiek (Item) a zaokrúhli sa až výsledná suma dokladu bez vplyvu na základ dane a daň z pridanej hodnoty na pokladničnom doklade (výpočet základu dane a dane z pridanej hodnoty bude zo sumy pred zaokrúhlením).
Položky, rozpis DPH (základ dane a daň) ostávajú bez zmeny, zaokrúhli sa pri hotovostnej platbe len hodnota pokladničného dokladu (amount).

### Nutné úpravy, ktoré musíte spraviť v pokladni
* Vyplniť Amount zaokrúhlenou sumou
* Doplniť do tlačovej šablóny tlač zaokrúhlenia aby zákazník mal jasnú informáciu o tom prečo je rozdiel medzi súčtom položiek a výslednou sumou

### Usmernenie MF SR k zaokrúhľovaniu
> **Dôležité**: sumy 0.01€ a 0.02€ sa zaokrúhľujú nahor na 0.05€. Ostatné sumy sa zaokrúhľujú matematicky

https://www.mfsr.sk/sk/media/tlacove-spravy/novela-zakona-cenach.html?forceBrowserDetector=blind

### OEC
OEC v aktuálnej verzii korektne spracuje požiadavku od pokladne aj so zaokrúhlenou výslednou sumou (Amount). Zatiaľ neplánujeme robiť žiadne úpravy na tlač zaokrúhlenia nakoľko od vás, integrátorov, neevidujeme v tomto smere žiadne požiadavky. Ak máte požiadavku na úpravu, **prosím vyplňte tento krátky formulár** <https://bit.ly/oec12cent>


### Príklad dokladu so zaokrúhlením
``` json
{
    "PrintTemplate": null,
    "Receipt": {
        "Amount": 13.55,
        "BasicVatAmount": 2.71,
        "CashRegisterCode": "88821209186900005",
        "CreateDate": "2021-09-26T08:50:12",
        "InvoiceNumber": null,
        "IssueDate": "2021-09-26T08:51:36",
        "Items": [
            {
                "ItemType": "K",
                "MeasurementUnit": "ks",
                "Name": "Termohrnček",
                "Price": 13.54,
                "Quantity": 1,
                "SellerId": "SK2120918690",
                "SellerIdType": "IC_DPH",
                "VatRate": 20
            }
        ],
        "Paragon": false,
        "ParagonNumber": null,
        "ReceiptNumber": 572896,
        "ReceiptType": "PD",
        "ReducedVatAmount": 0,
        "TaxBaseBasic": 10.83,
        "TaxBaseReduced": 0,
        "TaxFreeAmount": 0
    },
    "ReceiptRenderer": null
}
```
![IMG_20220524_145509](https://user-images.githubusercontent.com/301750/170065458-b0e8e38b-3821-4262-9777-405cd956bf76.jpg)

