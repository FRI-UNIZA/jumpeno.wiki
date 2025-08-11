# Jumpeno Wiki

<span dir="">![1](https://user-images.githubusercontent.com/48646883/177000588-5bb1fa16-4971-40c9-b2dd-3bfbd24e0f91.png)</span>

## Krátky popis

<span dir="">Aplikácia Jumpeno je 2D webová hra na spôsob battle-royale. Hráči ovládajú svoje postavičky, pohyb do strán a skok, pričom ich cieľom je skočiť na iného hráča zvrchu. Pokiaľ sa tak stane je hráč, na ktorého sa skočilo, vyradený z hry. Hra má časové obmedzenie.</span>

## Štruktúra aplikácie

Aplikácia sa skladá z troch hlavných častí

* [Server](Server)
* [Client](Client)
* [Shared](Shared)

## [Spustenie aplikácie](Startup)

<span dir="">Pre spustenie aplikácie jumpeno je potrebné spustiť server cez command line, pomocou príkazu "dotnet watch run" v cieľovom umiestení projektu. Po spustení sa klienti na server pripájajú prostredníctvom načítanej webovej stránky v prehliadači.</span>

<span dir="">![2](https://user-images.githubusercontent.com/48646883/177000595-97753096-a7ce-4dc3-b548-c47e383bf73c.png)</span>

## [Komunikácia medzi klientom a serverom](Communication)

<span dir="">Aplikácia Jumpeno je hostovaná Blazor WebAssembly aplikácia (lientská aplikácia využíva back-end (server) aplikáciu pre poskytovanie svojich súborov). Hostovaná Blazor WebAssembly </span>[<span dir="">klient</span>](/jumpeno/jumpeno/-/wikis/Client)<span dir=""> aplikácia komunikuje s back-end </span>[<span dir="">server</span>](/jumpeno/jumpeno/-/wikis/Server)<span dir=""> aplikáciou hostovanou na </span>[<span dir="">ASP.NET</span>](http://ASP.NET)<span dir=""> Core cez sieť pomocou volaní webových rozhraní API alebo SignalR</span>.

![3](https://user-images.githubusercontent.com/48646883/177000603-c8350497-dcec-4b97-990b-2edf7a9e5c21.png)

### Volania webových rozhraní

Klientská časť posiela http volania (get, post, push) pomocou servicov na serverovú časť. Server tieto volania zachytáva pomocou controllerov a spracováva požiadavky. Následne posiela klientovi informáciu o úspešnosti spracovania. Jumpeno využíva volania webových rozhraní pri autentifikácii používateľa, alebo vytváraní hry.

### SignalR

SignalR zabezpečuje komunikáciu v reálnom čase medzi klientom a serverom. Klient pomocou razor stránok posiela žiadosti na server s využítím SignalR, ktorý pošle žiadosť na zadanú URL adresu získanú z časti [shared](/jumpeno/jumpeno/-/wikis/Shared). Server túto žiadosť zaregistruje, spracuje a následne výsledok rozpošle všetkým zúčastneným klientom. Jumpeno využíva SignalR pri zadávaní vstupu pre pohyb postavičky a pri komunikácii medzi hráčmi v globálnom a lobby chate.

## [Typy možných užívateľov](Users)

### Návštevník

Užívateľ, ktorý načítal úvodnú stránku aplikácie ale zatiaľ nevykonal žiadnu inú akciu.

### Spectator

Návštevník, ktorý nevstupuje do deja hry, môže jedine sledovať jej priebeh.

### Anonym

Užívateľ<span dir="">, ktorý sa prihlásil pod anonymným účtom. Anonymnému účtu je pridelené náhodné meno a avatar. Účet je dočasný, nie je dlhodobo ukladaný v databáze</span>. Anonym môže vytvárať nové hry, spravovať lobby a pripájať sa do existujúcich hier.

![4](https://user-images.githubusercontent.com/48646883/177000613-372d0f2d-ca09-4a79-a076-c68fa9a8b4a5.png)

### Hráč

<span dir="">Užívateľ, ktorý má na stránke vytvorený účet s unikátnym menom, dlhodobo ukladaný v databáze.</span> Má rovnaké práva ako anonym a navyše môže spravovať svoj profil (meniť heslo a avatara, stiahnuť údaje profilu, zmazať profil)

![5](https://user-images.githubusercontent.com/48646883/177000617-fd00bb32-e198-4399-9c37-edd6c4f88b30.png)

### Admin

<span dir="">Užívateľ, ktorý má najväčšie práva v celej aplikácií. Na rozdiel od ostatných hráčov môže vytvárať, upravovať a mazať mapy.</span>

![6](https://user-images.githubusercontent.com/48646883/177000619-8ae043d9-0245-40af-a585-68ee2ada036e.png)

## [Scenáre aplikácie](Scenarios)

### <span dir="">Navštívenie stránky užívateľom</span>

Návštevník má po načítaní stránky na výber z možností prihlásenia, registrácie a vytvorenie anonymného účtu.

![7](https://user-images.githubusercontent.com/48646883/177000640-06b805ce-3198-490e-b394-41d8fdbcc131.png)

### Vytvorenie hry užívateľom

Užívateľ má po navštívení stránky možnosť prihlásiť sa pomocou registrovaného alebo anonymného účtu. Prihlásený užívateľ môže následne vytvoriť hru Jumpeno.

![8](https://user-images.githubusercontent.com/48646883/177000644-ef8a73e0-d2fa-4a56-afb8-a3ceb02bb6b5.png)

### Pripojenie do hry užívateľom

Užívateľ má možnosť pripojiť sa do už vytvorenej hry buď ako hráč, kedy je vyzvaný k prihláseniu, alebo ako spectator bez potreby prihlasovania.

![9](https://user-images.githubusercontent.com/48646883/177000647-65355139-cdd9-4044-a61b-76f348d095d1.png)