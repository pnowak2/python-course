# Python Course — APPROVED

Uczeń zatwierdził program 2026-12-18 (D-006). Kolejność 00–15. Moduł 99 jest dostępny na żądanie. Kryteria uzupełniają [zasady nauki](LEARNING_RULES.md).

**Cel kursu** — samodzielnie czytać, pisać, testować i rozwijać kod w różnych projektach w Pythonie. Przykłady z elektroniki i embedded przeplatamy zadaniami z innych dziedzin. Sprawdzamy, czy uczeń potrafi zastosować poznany mechanizm w nowym kontekście.

W modułach 01–15 każdą pozycję oddzieloną strzałką omawiamy w osobnej krótkiej lekcji. Po każdej uczeń przewiduje wynik nowego przykładu i uzasadnia odpowiedź. Przed zamknięciem podmodułu sprawdzamy wszystkie przypisane ćwiczenia. Test modułu obejmuje też samodzielne zastosowanie poznanych mechanizmów na nowych danych.

## 00 — Course Management

**Cel** — zapewnić ciągłość nauki między agentami.  
**Wymagania wstępne** — profil i cele ucznia.

- 00.01 — Uzgodnienie programu
- 00.02 — Cykl sesji i rejestry
- 00.03 — Odtworzenie stanu

**Teoria** — Każdy rejestr odpowiada na inne pytanie. Stan sesji i dowody opanowania umiejętności aktualizujemy osobno.  
**Przykład** — zmiana agenta po review.  
**Ćwiczenie EX-00.02-01** — wskaż pliki potrzebne do wznowienia sesji.  
**Kryterium ukończenia** — program zatwierdzony i krok możliwy do odtworzenia.  
**Weryfikacja T-00.03-01** — Co rozstrzyga rozbieżność między rozmową a zapisem postępów?  
**Podsumowanie** — rola każdego rejestru.

## 01 — Running Python

**Cel** — uruchomić skrypt Python 3 i wyjaśnić jego zachowanie.

**Wymagania wstępne** — 00.

W 01.01 uzgodnimy konfigurację pytest i sprawdzimy wykrywanie oraz uruchamianie testów pierwszego ćwiczenia w panelu Testing w VS Code (D-010). W razie potrzeby uzgodnimy przygotowanie środowiska. PATH, venv i pip omawiamy tylko wtedy, gdy są potrzebne do uruchomienia kodu.

- 01.01 — Interpreter i skrypt
  - Lekcje — Rola interpretera → wykonanie pliku .py
  - **EX-01.01-01** — Uruchom skrypt z powitaniem. Zmień tekst i przewidź wynik ponownego uruchomienia.
- 01.02 — Instrukcje i kolejność wykonania
  - Lekcje — Wywołanie print() → kolejność instrukcji → komentarze
  - **EX-01.02-02** — Zakomentuj środkowe z trzech wywołań print(). Przewidź i sprawdź wynik.
- 01.03 — Błędy składni i wykonania
  - Lekcje — SyntaxError → wyjątek podczas wykonania → odczyt numeru linii i komunikatu
  - **EX-01.03-01** — W dwóch skryptach między powitaniem a pożegnaniem umieść kolejno niedomknięty nawias i dzielenie przez zero. Przewidź, które komunikaty wypisze każdy skrypt, i sprawdź wynik.

**Teoria** — Python sprawdza składnię całego skryptu przed wykonaniem pierwszej instrukcji. Nieobsłużony wyjątek w trakcie wykonania przerywa dalsze wykonywanie skryptu.

**Przykład** — dwa wywołania print() wypisujące początek i koniec pomiaru.

**Ćwiczenie EX-01.02-01** — Zamień kolejność dwóch wywołań print() i wyjaśnij zmianę wyniku.

**Kryterium ukończenia** — uczeń przewiduje kolejność komunikatów i odróżnia błąd składni od wyjątku podczas wykonania.

**Weryfikacja T-01.03-01** — Czy poprawna pierwsza instrukcja wykona się, jeśli ostatnia ma błąd składni? Dlaczego?

**Podsumowanie** — od kodu źródłowego do wyniku lub komunikatu błędu.

## 02 — Python Fundamentals

**Cel** — przewidywać efekty przypisania.  
**Wymagania wstępne** — 01.

- 02.01 — Nazwy, obiekty i dynamic typing
  - Lekcje — Wcięcia i komentarze → expressions a statements → nazwy i przypisania → typy obiektów, type i isinstance → None i NoneType → print i input
  - **EX-02.01-01** — Prześledź typ wartości przed konwersją i po niej. Odróżnij brak wartości od zera.
- 02.02 — Liczby, tekst, mutability i operatory
  - Lekcje — int, float, complex i bool → konwersje i funkcje matematyczne → priorytet operatorów i += → bin, oct, hex i operacje bitowe → tekst, indeksy i konkatenacja → escape sequences i raw strings → funkcje a metody tekstowe → str, repr i f-strings ze specyfikacją formatu
  - **EX-02.02-02** — Zbuduj konwerter temperatur z wejściem tekstowym. Sprawdź temperaturę ujemną i format do jednego miejsca po przecinku.
- 02.03 — Identity a equality
  - Lekcje — is a == → mutacja a ponowne przypisanie → += dla list i krotek → kopie płytkie i głębokie po wprowadzeniu kolekcji
  - **EX-02.03-01** — Przewidź, które nazwy pokażą zmianę po += dla listy i krotki. Zweryfikuj oba wyniki.

Przećwiczymy też przypisanie wielokrotne, unpacking z gwiazdką, współdzielenie obiektów oraz różnicę między kopią płytką i głęboką.

**Teoria** — Przypisanie wiąże nazwę z obiektem. Kilka nazw może wskazywać ten sam obiekt.  
**Przykład** — dwie nazwy jednej listy w Pythonie i JS.  
**Ćwiczenie EX-02.02-01** — prześledź zmianę wspólnego bufora.  
**Kryterium ukończenia** — poprawne przewidywania dla mutacji i ponownego przypisania.  
**Weryfikacja T-02.03-01** — Czy równe wartości muszą mieć tę samą tożsamość?  
**Podsumowanie** — różnica między nazwą a obiektem.

## 03 — Control Flow

**Cel** — sterować przepływem pomiarów.  
**Wymagania wstępne** — 02.

- 03.01 — Truthiness i short-circuit
  - Lekcje — Wcięcia bloków → porównania łańcuchowe → and, or, not → warunki i wyrażenie warunkowe
  - **EX-03.01-01** — Zaprojektuj wybór wartości domyślnej, który zachowa 0 i zastąpi None.
- 03.02 — for, while, range i break
  - Lekcje — Iteracja po tekście i kolekcjach → range i enumerate → while → break, continue i pass
  - **EX-03.02-02** — Narysuj wzór znakami w terminalu z kolejnych wierszy zer i jedynek. Obsłuż pusty wiersz.
- 03.03 — Loop else i match
  - Lekcje — Zakończenie pętli → przypisanie w wyrażeniu → match, wzorce i guards
  - **EX-03.03-01** — Rozpoznaj polecenie start lub stop, odrzuć nieznane polecenie i zgłoś brak dopasowania po przeszukaniu wejścia.

Uwzględnimy if/elif/else, wyrażenia warunkowe, :=, continue, pass, wzorce i guards oraz wbudowane enumerate, zip, any i all.

**Teoria** — Pętla for pobiera elementy z iteratora. Sposób zakończenia pętli decyduje o wykonaniu else.  
**Przykład** — zerowy odczyt a brak danych.  
**Ćwiczenie EX-03.02-01** — wyszukaj pierwszy pomiar poza zakresem.  
**Kryterium ukończenia** — obsłużono pusty strumień i brak przekroczeń.  
**Weryfikacja T-03.03-01** — Kiedy wykona się else pętli z break?  
**Podsumowanie** — warunki zakończenia iteracji.

## 04 — Data Structures

**Cel** — dobierać kolekcje do operacji.  
**Wymagania wstępne** — 03.

- 04.01 — Listy, krotki i slicing
  - Lekcje — Metody list i krotek → slicing z krokiem → unpacking → zagnieżdżone listy i macierze → współdzielenie wierszy → sorted, sort i key
  - **EX-04.01-01** — Utwórz macierz miejsc w sali. Rezerwacja jednego miejsca ma zmienić tylko jeden wiersz.
- 04.02 — dict, set i hashing
  - Lekcje — Klucze i kolejność wstawiania → metody i widoki dict → metody i algebra zbiorów → frozenset → hashability
  - **EX-04.02-02** — Zlicz powtórzenia nazw w kolejności pierwszego wystąpienia. Sprawdź pustą listę.
- 04.03 — Comprehensions i koszt operacji
  - Lekcje — List, set i dict comprehensions → filtrowanie i zagnieżdżanie → generator expressions → koszt pamięci i czasu
  - **EX-04.03-01** — Zbuduj indeks produktów i zbiór kategorii. Uzasadnij zachowanie przy powtórzonym kluczu.

**Teoria** — Wyszukiwanie w dict wykorzystuje hash i porównanie kluczy. Równe klucze muszą mieć równy hash.  
**Przykład** — indeks urządzeń według ID.  
**Ćwiczenie EX-04.02-01** — usuń duplikaty z zachowaniem kolejności.  
**Kryterium ukończenia** — wynik zachowuje pierwsze wystąpienia i ma uzasadniony koszt.  
**Weryfikacja T-04.03-01** — Jak zmiana klucza wpływa na wyszukiwanie w tablicy haszującej?  
**Podsumowanie** — kompromis między pamięcią a czasem.

## 05 — Functions & Scope

**Cel** — projektować przewidywalne API.  
**Wymagania wstępne** — 04.

- 05.01 — Parametry i wartości domyślne
  - Lekcje — def i docstrings → parametry a argumenty → return, domyślne None i wiele wyników → argumenty pozycyjne i nazwane → wartości domyślne → / i * → `*args` → `**kwargs` → unpacking i forwarding
  - **EX-05.01-01** — Zbuduj funkcję przekazującą argumenty do wskazanej funkcji. Sprawdź brak argumentów dodatkowych, kilka nazwanych i podwójne przypisanie parametru.
- 05.02 — LEGB, closures i nonlocal
  - Lekcje — LEGB → global i nonlocal → closures → late binding → rekurencja i warunek końca
  - **EX-05.02-02** — Utwórz trzy funkcje w pętli. Każda ma pamiętać inny mnożnik także po zakończeniu pętli.
- 05.03 — Funkcje wyższego rzędu
  - Lekcje — First-class functions → pure functions i skutki uboczne → kompozycja → lambda → map, filter, zip i functools.reduce → porównanie z comprehensions
  - **EX-05.03-01** — Policz sumę prawidłowych pozycji koszyka dwoma sposobami bez zmiany wejścia. Uwzględnij pusty koszyk.

W 05.01 osobno przećwiczymy argumenty pozycyjne i nazwane, ograniczenia / i *, zbieranie argumentów przez `*args` i `**kwargs` oraz rozpakowywanie `*iterable` i `**mapping` przy wywołaniu. Uwzględnimy brakujące i powtórzone argumenty oraz mutowalne wartości domyślne. W 05.02–05.03 omówimy też global, rekurencję, lambda, map i filter.

**Teoria** — Wyrażenia domyślne są obliczane podczas definiowania funkcji. Domknięcie może odczytywać zmienną z otaczającego zakresu podczas wywołania.  
**Przykład** — wiązanie zmiennej pętli w Pythonie i JS.  
**Ćwiczenie EX-05.02-01** — utwórz niezależne liczniki impulsów.  
**Kryterium ukończenia** — stan liczników pozostaje rozdzielony.  
**Weryfikacja T-05.03-01** — Kiedy powstaje domyślna wartość argumentu?  
**Podsumowanie** — czas wiązania i czas życia stanu.

## 06 — Object-Oriented Programming

**Cel** — modelować urządzenia przez kompozycję.  
**Wymagania wstępne** — 05.

- 06.01 — Klasy, instancje i self
  - Lekcje — Klasa i instancja → `__new__` i `__init__` → funkcja a metoda związana z instancją → self → atrybuty klasy i instancji → classmethod i staticmethod
  - **EX-06.01-01** — Zbuduj klasę z alternatywnym konstruktorem. Sprawdź niezależność stanu dwóch obiektów.
- 06.02 — dataclass, properties i kompozycja
  - Lekcje — Enkapsulacja i abstrakcja → publiczne API, _name i name mangling dla __name → property → dataclass i kompozycja
  - **EX-06.02-02** — Zaprojektuj licznik z właściwością tylko do odczytu. Wyjaśnij, co faktycznie ogranicza dostęp.
- 06.03 — Dziedziczenie, super i MRO
  - Lekcje — Dziedziczenie i overriding → polimorfizm → duck typing i ABC → dziedziczenie wielokrotne, mixins, super i MRO
  - **EX-06.03-01** — Przewidź kolejność wywołań w hierarchii diamentowej i sprawdź, czy wspólna metoda wykonała się raz.

Uwzględnimy atrybuty klasy i instancji, staticmethod, classmethod, duck typing, klasy abstrakcyjne i mixins.

**Teoria** — Metody wiążą funkcję z instancją. Kolejność wyszukiwania atrybutów zależy między innymi od rodzaju deskryptora.  
**Przykład** — czujnik z wymiennym źródłem danych.  
**Ćwiczenie EX-06.02-01** — zaprojektuj model napędu z limitem prędkości.  
**Kryterium ukończenia** — model chroni ograniczenia i izoluje stan instancji.  
**Weryfikacja T-06.03-01** — Kiedy atrybut klasy będzie współdzielony?  
**Podsumowanie** — odpowiedzialność obiektu.

## 07 — Python Internals

**Cel** — oddzielać semantykę języka od implementacji.  
**Wymagania wstępne** — 06.

- 07.01 — Data model, deskryptory i lookup
  - Lekcje — Introspekcja → metody specjalne i przeciążanie operatorów → deskryptory i lookup → __slots__ → metaklasy
  - **EX-07.01-01** — Rozszerz zachowanie listy lub własnej kolekcji przez metodę specjalną. Sprawdź pustą kolekcję.
- 07.02 — CPython, bytecode i dis
- 07.03 — Reference counting, cykle i GC

W ramach data model omówimy metody specjalne, przeciążanie operatorów, `__slots__`, introspekcję, dynamiczny dostęp do atrybutów i metaklasy.

**Teoria** — Bytecode CPython może się zmieniać między wersjami. Obserwacja instrukcji wymaga podania wersji interpretera.  
**Przykład** — odczyt `@property` w Pythonie i wywołanie gettera przy odczycie właściwości w TypeScript.\
**Ćwiczenie EX-07.02-01** — porównaj dis dla dwóch sposobów odczytu atrybutu.  
**Kryterium ukończenia** — raport podaje wersję i granice wniosków.  
**Weryfikacja T-07.03-01** — Dlaczego usunięcie nazwy nie gwarantuje zwolnienia obiektu?  
**Podsumowanie** — granice gwarancji języka.

## 08 — Advanced Python

**Cel** — budować leniwe potoki.  
**Wymagania wstępne** — 07.

- 08.01 — Iterable, iterator i generator
  - Lekcje — iter i next → StopIteration → własny iterator → porównanie z generatorem
  - **EX-08.01-01** — Zaimplementuj odliczanie. Sprawdź zero i kolejne wywołanie po wyczerpaniu.
- 08.02 — yield i delegacja iteracji
  - Lekcje — yield i stan generatora → yield from → send, throw i close → pomiar zużycia pamięci
  - **EX-08.02-02** — Wygeneruj pierwsze n liczb Fibonacciego. Porównaj pamięć przy iteracji i materializacji listy.
- 08.03 — Dekoratory i context managers
  - Lekcje — Opakowanie funkcji → functools.wraps → dekoratory z argumentami i kolejność → with, `__enter__` i `__exit__`
  - **EX-08.03-01** — Zbuduj dekorator zliczający wywołania. Zachowaj wynik, nazwę i obsługę argumentów nazwanych.

**Teoria** — Generator zachowuje stan między wznowieniami. Konsument decyduje, kiedy pobrać kolejną wartość.  
**Przykład** — strumień próbek z pliku.  
**Ćwiczenie EX-08.02-01** — zbuduj generator średniej kroczącej.  
**Kryterium ukończenia** — zużycie pamięci zależy od szerokości okna.  
**Weryfikacja T-08.03-01** — Co stanie się przy drugiej iteracji po wyczerpanym generatorze?  
**Podsumowanie** — stan iteratora i cykl życia zasobu.

## 09 — Modules & Packages

**Cel** — tworzyć instalowalny pakiet.  
**Wymagania wstępne** — 08.

- 09.01 — Importy, sys.path i cache
  - Lekcje — Moduł a pakiet → importy bezwzględne i względne → biblioteka standardowa a zależność zewnętrzna → cache
  - **EX-09.01-01** — Wyjaśnij, czemu lokalny plik o nazwie modułu standardowego może zmienić wynik importu.
- 09.02 — Układ src i pyproject.toml
- 09.03 — Publiczne API i uruchamianie modułów
  - Lekcje — `__name__` i `__main__` → python -m → argumenty CLI
  - **EX-09.03-01** — Przygotuj moduł z trybem pomocy. Sam import ma pozostać bez efektów ubocznych.

**Teoria** — Import może uruchomić kod modułu. Kolejne importy zwykle korzystają z obiektu zapisanego w sys.modules.  
**Przykład** — import biblioteki a start CLI.  
**Ćwiczenie EX-09.02-01** — wydziel przetwarzanie próbek do pakietu.  
**Kryterium ukończenia** — import działa poza katalogiem źródeł bez uruchamiania CLI.  
**Weryfikacja T-09.03-01** — Skąd może wynikać częściowa inicjalizacja modułu?  
**Podsumowanie** — granice pakietu i skutki importu.

## 10 — Error Handling

**Cel** — budować czytelne ścieżki błędów.  
**Wymagania wstępne** — 09.

- 10.01 — Hierarchia wyjątków i EAFP
- 10.02 — try, except, else i finally
- 10.03 — Chaining i wyjątki domenowe
  - Lekcje — Własne wyjątki → raise i raise from → assert → ExceptionGroup i except*
  - **EX-10.03-01** — Opakuj błąd konwersji w wyjątek domenowy. Sprawdź, czy zachował przyczynę.

**Teoria** — Wyjątek propaguje się do pasującego handlera. Łańcuch wyjątków pozwala zachować kontekst awarii.  
**Przykład** — błąd dekodowania ramki.  
**Ćwiczenie EX-10.02-01** — rozróżnij błędny format i niedostępność źródła.  
**Kryterium ukończenia** — zachowano przyczynę i nie ukryto innych błędów.  
**Weryfikacja T-10.03-01** — Gdzie przechwycić wyjątek, gdy tylko klient może ponowić próbę?  
**Podsumowanie** — odpowiedzialność za obsługę błędu.

## 11 — Files & Data Processing

**Cel** — przetwarzać dane pomiarowe porcjami.  
**Wymagania wstępne** — 10.

- 11.01 — pathlib, tekst, bytes i kodowanie
  - Lekcje — Ścieżki względne i bezwzględne → tryby otwarcia, with, read, seek i zapis → kodowanie → bytes, bytearray i memoryview
  - **EX-11.01-01** — Przepisz tekst z polskimi znakami do nowego pliku. Sprawdź także plik pusty.
- 11.02 — CSV, JSON i walidacja
- 11.03 — Strumieniowanie i raportowanie

**Teoria** — Dekodowanie zamienia bajty na tekst. Parser i walidator odpowiadają za kolejne poziomy interpretacji danych.  
**Przykład** — uszkodzony wiersz telemetrii.  
**Ćwiczenie EX-11.02-01** — przekształć CSV w JSON Lines.  
**Kryterium ukończenia** — raport wskazuje błędne rekordy i liczby zgodne z wejściem.  
**Weryfikacja T-11.03-01** — Jak obsłużysz plik większy niż RAM?  
**Podsumowanie** — granice walidacji danych.

## 12 — Type Hints & Code Quality

**Cel** — opisywać kontrakty i analizować kod statycznie.  
**Wymagania wstępne** — 11.

- 12.01 — Adnotacje a runtime w Pythonie i TS
- 12.02 — Generics, Protocol i narrowing
- 12.03 — Linting, formatowanie i type checking

Typowanie rozszerzymy o TypedDict, TypeVar, Literal, Final, Self, Callable, ParamSpec, TypeGuard, overload, structural typing oraz wariancję typów.

**Teoria** — Adnotacje opisują kontrakt dla narzędzi. Sam interpreter zwykle nie sprawdza zgodności argumentów z adnotacjami.  
**Przykład** — strukturalny interfejs portu.  
**Ćwiczenie EX-12.02-01** — opisz typami dwa źródła pomiarów.  
**Kryterium ukończenia** — analizator wykrywa niezgodną implementację.  
**Weryfikacja T-12.03-01** — Kiedy mimo poprawnych typów potrzebna jest walidacja?  
**Podsumowanie** — zakres kontroli statycznej.

## 13 — Testing & Debugging

**Cel** — odtwarzać i diagnozować regresje.  
**Wymagania wstępne** — 12.

- 13.01 — Testy jednostkowe i integracyjne
  - Lekcje — Przypadki testowe → unittest i asercje → uruchamianie zestawu → porównanie z pytest
  - **EX-13.01-01** — Napisz test konwertera dla zera i błędnego wejścia. Pokaż, który test wykrywa celową regresję.
- 13.02 — pytest, fixtures i parametryzacja
- 13.03 — Breakpointy, traceback i logging
  - Lekcje — Czytanie traceback → breakpointy i krokowanie → pdb → logging
  - **EX-13.03-01** — Znajdź pierwszą błędną wartość w pętli i odtwórz problem bez debuggera.

**Teoria** — Powtarzalny test kontroluje wejście i zależności. Debugger pozwala sprawdzić, gdzie stan odbiega od oczekiwań.  
**Przykład** — błąd na granicy progu alarmu.  
**Ćwiczenie EX-13.02-01** — odtwórz błąd testem i zlokalizuj przyczynę.  
**Kryterium ukończenia** — test wykazuje regresję i przechodzi po poprawce.  
**Weryfikacja T-13.03-01** — Jak odizolujesz test od zegara systemowego?  
**Podsumowanie** — dowód przyczyny i ochrona przed regresją.

## 14 — Concurrency & Async

**Cel** — dobierać model współbieżności.  
**Wymagania wstępne** — 13.

- 14.01 — I/O, CPU i GIL w CPython
- 14.02 — Wątki, procesy i synchronizacja
- 14.03 — asyncio, event loop i anulowanie

**Teoria** — Zadania asyncio współdzielą wątek pętli zdarzeń i przekazują sterowanie przy zawieszeniu.  
**Przykład** — zadanie asyncio a Promise w JS.  
**Ćwiczenie EX-14.02-01** — porównaj współbieżny i sekwencyjny odczyt symulatorów.  
**Kryterium ukończenia** — pomiar jest powtarzalny i uwzględnia timeout.  
**Weryfikacja T-14.03-01** — Co zablokuje event loop mimo użycia async def?  
**Podsumowanie** — koszt współbieżności i obsługa anulowania.

## 15 — Practical Projects

**Cel** — dostarczyć przetestowaną aplikację.  
**Wymagania wstępne** — 01–14.

- 15.01 — Wymagania i architektura
- 15.02 — Integracja CLI, symulatora i analizy
- 15.03 — Profilowanie, testy i dokumentacja

**Teoria** — Oddzielenie źródła danych od analizy pozwala testować algorytm na powtarzalnych przebiegach.  
**Przykład** — monitor telemetrii robota.  
**Ćwiczenie EX-15.02-01** — zbuduj narzędzie do wykrywania anomalii w danych symulowanych.  
**Kryterium ukończenia** — instrukcja pozwala powtórzyć testy i scenariusz awarii.  
**Weryfikacja T-15.03-01** — Jak zastąpisz symulator portem szeregowym bez zmiany analizy?  
**Podsumowanie** — uzasadnienie architektury i ograniczeń.

## 99 — Learning Technical Q&A

**Cel** — samodzielnie weryfikować hipotezy techniczne.  
**Wymagania wstępne** — pytanie z dowolnego etapu.

- 99.01 — Pytanie i hipoteza
- 99.02 — Minimalny eksperyment
- 99.03 — Wniosek i powrót do modułu

**Teoria** — Hipoteza powinna prowadzić do sprawdzalnej prognozy. Zmiana jednego czynnika ułatwia interpretację wyniku.  
**Przykład** — różnice wyników między interpreterami.  
**Ćwiczenie EX-99.02-01** — zaprojektuj próbę obalającą wybraną hipotezę.  
**Kryterium ukończenia** — odpowiedź wskazuje dowód i zakres obowiązywania.  
**Weryfikacja T-99.03-01** — Jaki wynik zmieniłby Twój wniosek?  
**Podsumowanie** — odpowiedź i odsyłacz do miejsca powrotu.
