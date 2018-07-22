Spodaj so kategorije znotaj frontenda, če tista v kateri si delal manjka, dodaj.

***
### SERVICES

***

**app/services/api**
### api.service 
To sem naredil za to, da lahko importaš ta service v katerem bodo v bodoče razno razne funkcije (tudi testne), kar se tiče API klicev. (tako ali tako se bo user_role preverjal na backendu)
 
* **apiCall(apiZahteva: string)** -_vrne http reply na zahtevan api klic (ponavadi se na ta klic funkcije .subscribaš), ki je v obliki ("domena"/api/"apiZahteva"), domena in predpona api pred apiZahtevo se naštela na interceptorju http requestov._

***

### COMPONENTS

***

**app/controllers/nastavitve/add-folder**
### add-folder.component 
Komponenta z navodili in funkcijo (TODO), ki omogoča vstavljanje oz. dodajanje novih slik v bazo podatkov. Do nje lahko dostopa samo Admin (TODO).
* _za enkrat ima samo funkcijo pridobivanja statične poti do map slik (še za dopolnit)_
