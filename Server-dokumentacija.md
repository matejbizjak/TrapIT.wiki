Spodaj so kategorije znotaj backenda, če tista v kateri si delal manjka, dodaj.

***
## ROUTES

### Settings.router (src/routes/)
Namen tega router-ja je, da se bilo kateri api-klici, ki getajo ali setajo kakšne informacije o serverju nahajajo oz. gredo skozi ta router. V ta route se posredujejo vsi "/api/settings/" klici.

**Trenutni API-klici**
* "/settings/basePath" - _vrne trenutno nastavljeno statično pot do slik_

## SERVICES

### Settings.service (src/services/)
Uporablja se za funkcije API klicev [Settings.router-ja](###Settings.router).
* getBasePath(req: Request, res: Response, next: NextFunction) - _vrne http reply na api zahtevek_
