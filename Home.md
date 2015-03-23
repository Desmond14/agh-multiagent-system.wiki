# Symulacja zachowań uczestników ruchu drogowego na skrzyżowaniu

## Wizja systemu

### Wstęp
Celem projektu jest stworzenie systemu umożliwiającego symulowanie zachowań uczestników ruchu drogowego na prostym skrzyżowaniu z uwzględnieniem różnych profili uczestników.
Projekt oprócz elementu badawczego zakłada stworzenie prostego interfejsu graficznego obrazującego zachowanie poruszających się po skrzyżowaniu.

### Założenia
* Zakładamy, że jeden uczestnik ruchu drogowego porusza się tylko w jednym kierunku jednowymiarowej przestrzeni (nie ma możliwości cofania się).
* Istnieją dwie przecinające się przestrzenie jednowymiarowe (proste lub dla uproszczenia odcinki), po których poruszają się uczestnicy ruchu drogowego - co ma być prostą reprezentacją skrzyżowania.
* Przestrzeń jest ciągła, czas dyskretny.
* Każdy z uczestników ruchu drogowego posiada pewną długość (nie jest jedynie punktem).
* W każdej jednostce czasu każdy uczestnik ruchu drogowego podejmuje decyzje na podstawie analizy zachowania 
pozostałych uczestników o tym, o ile porusza się do przodu (i czy w ogóle). Decyzja taka ma zależeć także od przypisanego uczestnikowi ruchu zachowania.
* Poruszanie się po przestrzeni powinno przyblizać faktyczny ruch samochodowy, tzn. każdy uczestnik ma przypisaną pewną prędkość; w danej jednostce czasu, uczestnik zmienia swoją pozycję o odległość zbliżoną do tej wynikającej z jego prędkości.
* Uczestnicy ruchu drogowego podejmują decyzję o zmianie prędkości na podstawie wiedzy o swojej aktualnej pozycji i prędkości oraz pozycji i prędkości pozostałych uczestników ruchu drogowego.
* Każdy z uczestników ruchu drogowego powinien mieć wyspecyfikowany poprzez pewne parametry profil (przykładowo: kierowca jadący bardziej agresywnie, kierowca zawsze ustępujący na skrzyżowaniu).
* Żaden z uczestników ruchu drogowego nie powinien posiadać wiedzy o profilu innego kierowcy.
* Każdy uczestnik ruchu podejmuje samodzielne decyzje.

### Założenia technologiczne
System powinien zostać zrealizowany w oparciu o JAVA Agent DEvelopment Framework. Interfejs graficzny powinien zostać zrealizowany w oparciu o technologię Java FX. Każdy uczestnik ruchu drogowego powinien odpowiadać jednemu agentowi (obiektowi klasy rozszerzajacej jade.core.Agent).

### Planowane funkcjonalności:
* Możliwość tworzenia profili uczestników ruchu drogowego w oparciu o predefiniowane parametry.
* Możliwość wyboru procentowej ilości uczestników ruchu drogowego spośród predefiniowanych profili oraz profili stworzonych przez użytkownika systemu.
* Możliwość ustalania ogólnej liczby uczestników ruchu drogowego
* Dostarczenie wizualizacji ruchu drogowego dla zdefiniowanej puli uczestników.
* Możliwość zbierania statystyk do pliku tekstowego

### Harmonogram prac
1. Hello World w technologii Jade, prosta animacja skrzyżowania bez połączenia z backendem. (19.03-26.03)
2. Stworzenie prostych agentów (stała prędkość, brak rozróżnienia na profile), przeniesienie symulacji ruchu do interfejsu graficznego. (27.03-09.04)
3. Prosta parametryzacja agentów (różna prędkość), prymitywne rozwiązanie kolizji (np. zawsze ustępuje kierunek wschód-zachód).
4. Implementacja profili agentów, dodanie parametru (parametrów?) informujących o stopniu agresji jazdy agenta.
5. Implementacja modułu zbierania i analizy statystyk przy różnych profilach kierowców.
6. ?
7. ?
8. [Opcjonalnie] Dodanie dodatkowego pasa ruchu na każdym kierunku, możliwość zmiany pasa.
9. [Opcjonalnie] Implementacja skrętu w prawo
10. [Opcjonalnie] Implementacja skręt


## Notatki ze spotkań

### Spotkanie 19.03.2015
Poniżej znajduje się prosty rysunek przedstawiający skrzyżowanie, do którego zbliżają się dwa pojazdy - agenci. Ponieważ ustaliliśmy, że czas jest dyskretny, a przestrzeń ciągła oznacza to, że pojazd wykonując ruch w danej jednostce czasu zajmuje miejsce od punktu początkowego, w jakim ruch rozpoczął do punktu końcowego. Jeśli miejsca zajmowanego przez samochody naniosą się na siebie, oznacza to, że dojdzie do kolizji.
![Rysunek poglądowy](http://i.imgur.com/VVifRU0.png)

Do wykonania:
* zapoznanie się z technologią JADE
* utworzenie dwóch agentów z ustalonymi profilami zachowania (agresywny, ostrożny, itp.)
* utworzenie struktury danych opisującej sieć ulic - początkowo proste skrzyżowanie
* silnik, który będzie uzyskiwał komunikaty od agentów, by ich narysować oraz zmieniać ich położenie, wyświetlać animację oznaczającą kolizję
* rodzaj superwizera, który będzie śledził, czy ktoś w kogoś wjechał