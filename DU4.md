V jazyku Java implementujte svoj vlastny Executor.

- Chceme, aby executor pri starte vytvoril k worker threadov, na ktore bude schedulovat prichadzajuce tasky. Velkost thread poolu moze byt konstantna

- Executor by mal poskytovat .end() bokujuci call, ktory zablokuje, kym neskoncia vsetky tasky, ktore sme do executora naschedulovali. Po zavolani .end() uz executor odmietne akceptovat dalsie tasky

- Pokial do executora nic nenaschedulujeme, chceme aby nevytazoval procesor. Inymi slovami, ziadne nekonecne slucky kontrolujuce, ci pribudol nejaky task

- Pozor na poriadnu synchronizaciu pri vkladani / vyberani tasks z executor queue.

Napiste testy, ktore otestuju:

- executor s k threadmi zacne prvych k taskov naozaj vykonavat naraz, k+1 a dalsie musia cakat
- kazdy task, ktory sa do executora nascheduluje sa aj naozaj spusti
- N taskov, z ktorych kazdy trva M milisekund a nijako nevytazuje procesor, by mali dokopy trvat zhruba N*M/k milisekund
- executor vytvara k threadov a nie viac