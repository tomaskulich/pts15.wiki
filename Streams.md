Stream sujeasynchronna primitiva podobna Promises (Futures). Kym vsak Promises obaluju jednu hodnotu (ziskanu v buducnosti), Stream reprezentuje sled hodnot (ziskavanych postupne v buducnosti). Typicke pripady streamu su
- Stream klikov (mysi) pouzivatela
- Stream dat ziskanych zo socketu (suboru)
- Stream 'casovac', do ktoreho periodicky pribudaju hodnoty 

venujte 20 minut studiu kniznice bacon.js (jedna z mnohych implementacii Stream pre JS):
https://baconjs.github.io/

Specialne, tento tutorial (prvy z nich) je velmi poucny:
https://baconjs.github.io/tutorials.html#content/tutorials/1_Registration_Form

Zamyslite sa, v com su Streamy lepsie ako callbacks. Hint: ako by ste dosiahli efekt funkcii ako bacon.debounce alebo bacon.map pomocou callbacks?