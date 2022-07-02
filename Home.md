# Jumpeno Wiki

<span dir="">![](![image](https://user-images.githubusercontent.com/48646883/177000462-cc6b2770-ab4b-4eab-83aa-bcb7fbc1665a.png))</span>

## Krátky popis

<span dir="">Aplikácia Jumpeno je 2D webová hra na spôsob battle-royale. Hráči ovládajú svoje postavičky, pohyb do strán a skok, pričom ich cieľom je skočiť na iného hráča zvrchu. Pokiaľ sa tak stane je hráč, na ktorého sa skočilo, vyradený z hry. Hra má časové obmedzenie.</span>

## Štruktúra aplikácie

Aplikácia sa skladá z troch hlavných častí

* [Server](Server)
* [Client](Client)
* [Shared](Shared)

## [Spustenie aplikácie](Startup)

<span dir="">Pre spustenie aplikácie jumpeno je potrebné spustiť server cez command line, pomocou príkazu "dotnet watch run" v cieľovom umiestení projektu. Po spustení sa klienti na server pripájajú prostredníctvom načítanej webovej stránky v prehliadači.</span>

<span dir="">![](![image](https://user-images.githubusercontent.com/48646883/177000470-019bca7a-34f5-44b6-9002-02d5f22cd791.png))</span>

## [Komunikácia medzi klientom a serverom](Communication)

<span dir="">Aplikácia Jumpeno je hostovaná Blazor WebAssembly aplikácia (lientská aplikácia využíva back-end (server) aplikáciu pre poskytovanie svojich súborov). Hostovaná Blazor WebAssembly </span>[<span dir="">klient</span>](/jumpeno/jumpeno/-/wikis/Client)<span dir=""> aplikácia komunikuje s back-end </span>[<span dir="">server</span>](/jumpeno/jumpeno/-/wikis/Server)<span dir=""> aplikáciou hostovanou na </span>[<span dir="">ASP.NET</span>](http://ASP.NET)<span dir=""> Core cez sieť pomocou volaní webových rozhraní API alebo SignalR</span>.

![komunikacia](![image](https://user-images.githubusercontent.com/48646883/177000476-5d1607c7-f444-4d68-9a76-a9831348e2f2.png))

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

![image](![image](https://user-images.githubusercontent.com/48646883/177000486-07a10fdd-c224-4cf2-a069-7be45fd898de.png))

### Hráč

<span dir="">Užívateľ, ktorý má na stránke vytvorený účet s unikátnym menom, dlhodobo ukladaný v databáze.</span> Má rovnaké práva ako anonym a navyše môže spravovať svoj profil (meniť heslo a avatara, stiahnuť údaje profilu, zmazať profil)

![image](![image](https://user-images.githubusercontent.com/48646883/177000494-4cf7074d-6237-4355-9d30-afc7f7b73e53.png))

### Admin

<span dir="">Užívateľ, ktorý má najväčšie práva v celej aplikácií. Na rozdiel od ostatných hráčov môže vytvárať, upravovať a mazať mapy.</span>

![image](![image](https://user-images.githubusercontent.com/48646883/177000499-7deaf34c-c8eb-42a2-9fc0-40ea9544d8cc.png))

## [Scenáre aplikácie](Scenarios)

### <span dir="">Navštívenie stránky užívateľom</span>

Návštevník má po načítaní stránky na výber z možností prihlásenia, registrácie a vytvorenie anonymného účtu.

<span dir="">![](![image](https://user-images.githubusercontent.com/48646883/177000504-16c0ea77-8ff2-411f-b0ae-c20899e54900.png))</span>

### Vytvorenie hry užívateľom

Užívateľ má po navštívení stránky možnosť prihlásiť sa pomocou registrovaného alebo anonymného účtu. Prihlásený užívateľ môže následne vytvoriť hru Jumpeno.

<span dir="">![](![image](https://user-images.githubusercontent.com/48646883/177000509-c6de37ac-f502-47d9-bf97-565da140af2b.png))</span>

### Pripojenie do hry užívateľom

Užívateľ má možnosť pripojiť sa do už vytvorenej hry buď ako hráč, kedy je vyzvaný k prihláseniu, alebo ako spectator bez potreby prihlasovania.

<span dir="">![](![image](https://user-images.githubusercontent.com/48646883/177000510-9dcae88c-e3a7-4bd5-8064-39477924d123.png))</span>