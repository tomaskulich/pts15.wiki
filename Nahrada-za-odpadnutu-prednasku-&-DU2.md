* Pozrite si video z poslednej prednasky: https://www.youtube.com/watch?v=rI8tNMsozo0
* Precitajte si navod, ako pisat testovatelny kod: http://misko.hevery.com/attachments/Guide-Writing%20Testable%20Code.pdf Dajte tomu cas, je to tazke citanie. Pokial nieco nepochopite / nezda sa vam to, pokojne dany priklad preskocte, mozte sa "chytit" dalej.
* Nastudujte si, ako funguje DI v Java pomocou kniznice Google Guice https://github.com/google/guice/wiki 
* Prepiste di/di_real.py do Java pseudocode a zrefaktorujte ho pomocou Guice. Spravte architekturu, kde pomocou Guice injektujete do triedy IncidentChecker vsetkych kolaborantov
* Napiste testy, ktore otestuju business logiku metody triedy IncidentChecker (teda, metodu can_perform_action), pricom IncidentChecker dostane vsetkych svojich kolaborantov mockovanych (teda, namiesto realnych implementacii dostane testovacie implementacie)

