# Jumpeno Wiki

<span dir="">![](/jumpeno/jumpeno/-/wikis/uploads/6c68b23342e7dbbb6d0d5498d329594e/image.png)</span>

## Krátky popis

<span dir="">Aplikácia Jumpeno je 2D webová hra na spôsob battle-royale. Hráči ovládajú svoje postavičky, pohyb do strán a skok, pričom ich cieľom je skočiť na iného hráča zvrchu. Pokiaľ sa tak stane je hráč, na ktorého sa skočilo, vyradený z hry. Hra má časové obmedzenie.</span>

## Štruktúra aplikácie

Aplikácia sa skladá z troch hlavných častí

* [Server](Server)
* [Client](Client)
* [Shared](Shared)

## [Spustenie aplikácie](Startup)

<span dir="">Pre spustenie aplikácie jumpeno je potrebné spustiť server cez command line, pomocou príkazu "dotnet watch run" v cieľovom umiestení projektu. Po spustení sa klienti na server pripájajú prostredníctvom načítanej webovej stránky v prehliadači.</span>

<span dir="">![](/jumpeno/jumpeno/-/wikis/uploads/814474efc165b112418ea9973e32c7a4/image.png)</span>

## [Komunikácia medzi klientom a serverom](Communication)

<span dir="">Aplikácia Jumpeno je hostovaná Blazor WebAssembly aplikácia (lientská aplikácia využíva back-end (server) aplikáciu pre poskytovanie svojich súborov). Hostovaná Blazor WebAssembly </span>[<span dir="">klient</span>](/jumpeno/jumpeno/-/wikis/Client)<span dir=""> aplikácia komunikuje s back-end </span>[<span dir="">server</span>](/jumpeno/jumpeno/-/wikis/Server)<span dir=""> aplikáciou hostovanou na </span>[<span dir="">ASP.NET</span>](http://ASP.NET)<span dir=""> Core cez sieť pomocou volaní webových rozhraní API alebo SignalR</span>.

![komunikacia](uploads/c5519d55566b750df68297a5c83eb88d/komunikacia.png)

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

![image](uploads/f4b1d5e64770b4aaa7f3c0f933f85cd7/image.png)

### Hráč

<span dir="">Užívateľ, ktorý má na stránke vytvorený účet s unikátnym menom, dlhodobo ukladaný v databáze.</span> Má rovnaké práva ako anonym a navyše môže spravovať svoj profil (meniť heslo a avatara, stiahnuť údaje profilu, zmazať profil)

![image](uploads/46d4b5b4a813f003a757d3a1aa9aba08/image.png)

### Admin

<span dir="">Užívateľ, ktorý má najväčšie práva v celej aplikácií. Na rozdiel od ostatných hráčov môže vytvárať, upravovať a mazať mapy.</span>

![image](uploads/f6a5a770d137e55b1a5d2ea8e70c6ac5/image.png)

## [Scenáre aplikácie](Scenarios)

### <span dir="">Navštívenie stránky užívateľom</span>

Návštevník má po načítaní stránky na výber z možností prihlásenia, registrácie a vytvorenie anonymného účtu.

<span dir="">![](/jumpeno/jumpeno/-/wikis/uploads/29f80caa66da8ed878ed5f3778f52a6c/image.png)</span>

### Vytvorenie hry užívateľom

Užívateľ má po navštívení stránky možnosť prihlásiť sa pomocou registrovaného alebo anonymného účtu. Prihlásený užívateľ môže následne vytvoriť hru Jumpeno.

<span dir="">![](/jumpeno/jumpeno/-/wikis/uploads/af6c592928e8ece5c18a2483aad71fed/image.png)</span>

### Pripojenie do hry užívateľom

Užívateľ má možnosť pripojiť sa do už vytvorenej hry buď ako hráč, kedy je vyzvaný k prihláseniu, alebo ako spectator bez potreby prihlasovania.

<span dir="">![](/jumpeno/jumpeno/-/wikis/uploads/00df2f3c236ba5b7fe141be9cc787693/image.png)</span>