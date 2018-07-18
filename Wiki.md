* Node.js: 8.11.2 LTS
* npm: 5.6.0

Zelo priporočam, da delate z [WebStorm](https://www.jetbrains.com/webstorm/) IDE-jem. Študentje imamo brezplačno licenco.
In imaš mapo `klient` v enem oknu, `streznik` v drugem.
V obeh mapah naredi `npm install` (WebStorm te sam opozori, da moraš to narediti - da so se spremenili paketi v `package.json`).

V bazi moraš imeti kreiranega userja `trapit_user` z geslom `geslo123` (glej nastavitve v datoteki `ormconfig.json` na strežniku). Skripte za kreirat bazo so v [tem](https://bitbucket.org/marmiha/trapit_baza/src/master/) repozitoriju.

Geslo za vse uporabnike aplikacije je `geslo123`.

Delaj na veji `test`, ali kreiraj svojo vejo (`dev-matej`, `dev-miha`, ...).

### Klient:
Klienta poženeš z: `ng serve` v konzoli, ali pa si naštimaš v WebStorm-u, da ti poganja takole:
* http://prntscr.com/jq8hbw
* http://prntscr.com/jq8hin
### Strežnik
Strežnik poženeš z: `npm start` v konzoli, ali pa si naštimaš v WebStorm-u, da ti poganja takole:
* http://prntscr.com/jz0gqm
### Dokumentacija:
* [link](https://github.com/matejbizjak/TrapIT/wiki/Dokumentacija)
* [server-dokumentacija](https://github.com/matejbizjak/TrapIT/wiki/Server-dokumentacija)
* [klient-dokumentacija](https://github.com/matejbizjak/TrapIT/wiki/Klient-dokumentacija)


### Viri:
* [Building RESTful Web APIs with Node.js, Express, MongoDB and TypeScript](https://itnext.io/building-restful-web-apis-with-node-js-express-mongodb-and-typescript-part-1-2-195bdaf129cf)
* [TypeORM](http://typeorm.io/#/)
* [Angular quickstart](https://angular.io/guide/quickstart)
* [Angular Security - Authentication With JSON Web Tokens (JWT)](https://blog.angular-university.io/angular-jwt-authentication/)
* [Angular Multi Language](https://github.com/ngx-translate/core)
* [Express MySQL Session](https://www.npmjs.com/package/express-mysql-session)