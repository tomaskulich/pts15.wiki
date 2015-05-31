Naucte sa robit s gitom nasledovne:

- zakladna praca s repom (vytvorenie repo, nova branch, checkout, commit, praca so stage area)
- push-nite svoje repo na github a naucte sa synchronizovat zmeny (fetch, merge, pull, push, nastavenie upstream pre branch)
- naucte sa pracovat s git config, nastavte si rozumnu push.default strategy
- nastavte si rozumne shortcuts (aspon na caste a dlhe prikazy)
- customizujte si 'git log', aby sa vam v nom dobre orientovalo.
- nainstalujte si do vasho oblubeneho shellu (ja mam rad zsh) rozsirenie, ktore vam bude v status line zobrazovat zakladne informacie o repozitari v ktorom prave ste
- naucte sa robit komplikovanejsie operacie: rebase, interaktivny rebase (menenie commit messages, squash commitov), merge --squash, cherry pick

naklonujte si repo: https://github.com/facebook/immutable-js

- checkout 46fa90d (aby ste mali pred sebou rovnaku verziu ako ja)
- kto, kedy a co zmenil v commite 6274e6a ?
- Johny je prekvapeny. Pozera, sa na kus kodu (zacina na riadku 729 v subore src/Map.js):

        export function deepMerger(merger) {
          return (existing, value, key) =>
            existing && existing.mergeDeepWith && isIterable(value) ?
              existing.mergeDeepWith(merger, value) :
              merger ? merger(existing, value, key) : value;
        }

nepameta si vsak, ze by kedy navratova funkcia akceptovala argument 'key' (riadok 730). Pomozte Johnymu zistit, kto tento riadok naposledy menil, co dalsie obsahoval commit, ktory zaniesol do kodu tuto zmenu. Bol to slusny (atomicky) commit? Napisal autor kodu na novu funkcionalitu test?

- pozrite sa, co vsetko sa nachadza v .gitignore
- v priecinku 'dist' sa nachadzaju vykompilovane .js subory, ktore sa generuju na zaklade zdrojakov v 'src'. Mal alebo nemal by byt 'dist' v gitignore? Preco je/nie je? Urobili, resp. neurobili Facebook inzinieri chybu?
