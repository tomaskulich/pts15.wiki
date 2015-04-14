Precitajte si, ako funguju Promises v Node.js. Dobre linky (bluebird implementacia):

[https://www.npmjs.com/package/bluebird](https://www.npmjs.com/package/bluebird)

[https://github.com/petkaantonov/bluebird/blob/master/API.md](https://github.com/petkaantonov/bluebird/blob/master/API.md)

pripadne si vygooglite nieco, co sa vam bude najlepsie citat.

1. Implementujte Promises v jazyku Python. Konkretne, implementujte funkcie v subore async/du.py, okrem zakladnych konstruktov (konstruktor Promise, then), treba naimplementovat dve metody na vytvaranie specifickych Promises (delayed, readfile) a dve utility funkcie: all a foreach. 

2. V subore najdete dalej 6 testov, pozor, testy zatial nic neassertuju, treba odskusat, ci test robi to co ma. Prepiste testy tak, aby naozaj poriadne assertovali, ze Promises funguju dobre. Pozor, toto je nelahka pracicka, nakolko standardna unittest library nie velmi rata s testovanim asynchronneho kodu.

3. (Nesuvisi s Promises) Zefektivnite moju implementaciu Event Loopu tak, aby efektivne zvladal timer-eventy. Efektivne znamena, ze pre ucely cakania vytvorime dokopy max. jeden Thread v ktorom budeme volat sleep (a nie jeden Thread na kazdy 'wait' call). Hint: okamihy vsetkych potrebnych prebudeni drzte v halde a v jednom zaspatom Thread vzdy cakajte iba na najblizsiu udalost. 

poznamky:

1. Kontruktor Promise, ma mat analogicku syntax ako ma Bluebird resp. Promises v Node.js vo vseobecnosti. Promise teda dostava do konstruktora funkciu 'resolver', ktora ma dva argumenty: funckie 'resolve' a 'reject'. Ten kto vytvara Promise ma za ulohu zavolat 'resolve(value)' ked ziska chcenu hodnotu Promise a 'reject(error)' ked nastane chyba. Moznost 'reject' nas ale zatial netrapi, vid. dalsi bod.

2. Budeme predpokladat, ze Promise nikdy neskonci s chybou. Tuto cast kodu teda nemusite vobec implementovat.

3. Defaultne pouzivame jednoduchy EventLoop z prednasky, pokial vam z hociakych dovodov nevyhovuje mozte pouzit aj iny.

4. Chceme aby platilo: pokial sa nic nerobi, CPU nie je vytazene (teda, ziadne nezmyselne nekonecne cykly, ktore checkuju ci sa nahodou niekde nieco nestalo, poprosim).

