DU1 (13.3.)

Implementujte Dijkstru na grafovej štruktúre z prednášky, teda:

- graph(v) je iterable susedov vrchola v (funguje iterovanie, <em>in </em>operátor, funkcia <em>len</em>)

- graph(v)[u] je vzdialenosť z vrchola v do vrchola u (orientovane)

Napíšte nasledovné testy:

* test1: Spustenie na konkrétnom malom vstupe

* test2: pokiaľ ceny hrán sú 1, algoritmus dáva výsledky rovnaké ako BFS (pozor, treba domyslieť detaily)

* test3: poriadne otestujte memo decorator (bude vyžadovať cca 4 testy)

* test4: vytvorím si náhodný graf (použite memo): Vrcholy sú všetky celé čísla, vrchol i spojím s vrcholom j s pravdepodobnosťou 

    p**abs(i-j) if abs(i-j)<100 else 0

kde p je nejaký vhodne zvolený parameter, napr. 0.8; cena hrany je uniformne vybraté náhodné číslo z intervalu &lt;0,1). Nech P je najkratšia cesta medzi vrcholmi A a B. Potom,

- keď nejakú hranu z P zlacním o X, tak aj cena najkratšej cesty z A do B sa zlacní o X

- keď nejakú hranu mimo P zdražím o X, cena najkratšej cesty z A do B sa nezmení.

(pokiaľ sa v teste vyskytuje nejaká náhodnosť, pustite test mnohokrát, nech to využijete)

Pomocou takto spraveného Dijkstru vyriešte tento známy <a href="http://nrich.maths.org/5916"> problém </a>
