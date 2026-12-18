# Python Course — APPROVED

Uczeń zatwierdził program 2026-12-18 (D-006). Kolejność 00–15. Moduł 99 jest dostępny na żądanie. Kryteria uzupełniają [zasady nauki](LEARNING_RULES.md).

**Cel kursu** — samodzielnie czytać, pisać, testować i rozwijać kod w różnych projektach w Pythonie. Przykłady z elektroniki i embedded przeplatamy zadaniami z innych dziedzin. Sprawdzamy, czy uczeń potrafi zastosować poznany mechanizm w nowym kontekście.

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

## 01 — Environment & Tooling

**Cel** — odtwarzać środowisko na macOS.  
**Wymagania wstępne** — 00.

- 01.01 — Interpreter, PATH i wersje
- 01.02 — venv, pip i VS Code
- 01.03 — Diagnostyka środowiska

**Teoria** — Aktywacja venv zmienia sposób wyszukiwania poleceń w powłoce. Edytor może niezależnie wybrać interpreter.  
**Przykład** — różne interpretery w terminalu i edytorze.  
**Ćwiczenie EX-01.02-01** — porównaj ścieżki interpreterów projektu.  
**Kryterium ukończenia** — terminal i debugger używają wybranego środowiska.  
**Weryfikacja T-01.03-01** — Jak ustalisz, do którego środowiska trafił pakiet?  
**Podsumowanie** — powiązanie narzędzi z interpreterem.

## 02 — Python Fundamentals

**Cel** — przewidywać efekty przypisania.  
**Wymagania wstępne** — 01.

- 02.01 — Nazwy, obiekty i dynamic typing
- 02.02 — Liczby, tekst, mutability i operatory
- 02.03 — Identity a equality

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
- 03.02 — for, while, range i break
- 03.03 — Loop else i match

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
- 04.02 — dict, set i hashing
- 04.03 — Comprehensions i koszt operacji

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
- 05.02 — LEGB, closures i nonlocal
- 05.03 — Funkcje wyższego rzędu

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
- 06.02 — dataclass, properties i kompozycja
- 06.03 — Dziedziczenie, super i MRO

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
- 07.02 — CPython, bytecode i dis
- 07.03 — Reference counting, cykle i GC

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
- 08.02 — yield i delegacja iteracji
- 08.03 — Dekoratory i context managers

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
- 09.02 — Układ src i pyproject.toml
- 09.03 — Publiczne API i uruchamianie modułów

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
- 13.02 — pytest, fixtures i parametryzacja
- 13.03 — Breakpointy, traceback i logging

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
