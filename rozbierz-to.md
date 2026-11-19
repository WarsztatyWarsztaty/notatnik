Zadanie 3.4 – Rozbierz to
1. Timer i dostęp do interfejsu użytkownika

Błąd w przykładowym kodzie:

System.Timers.Timer wykonuje zdarzenie na osobnym wątku. Bezpośrednia zmiana elementu interfejsu użytkownika z tego wątku może spowodować wyjątek.

Rodzaj halucynacji: istniejący element użyty nieprawidłowo.

Kiedy ujawnia się: podczas działania aplikacji, po wywołaniu zdarzenia timera.

Jak sprawdzić: uruchomić aplikację, odczekać minutę i obserwować zmianę statusu.

Czy ten sam błąd występuje w moim notatniku?

Nie. W pliku MainWindow.xaml.cs nie ma timera System.Timers.Timer ani zdarzenia Elapsed. Aplikacja nie wykorzystuje tego mechanizmu, dlatego opisany problem nie występuje w sprawdzonym kodzie.

2. Nadpisywanie danych

Błąd w przykładowym kodzie:

Metoda File.WriteAllText nadpisuje całą zawartość wskazanego pliku. Może to doprowadzić do utraty wcześniejszych danych.

Rodzaj halucynacji: istniejący element użyty niezgodnie z założeniami.

Kiedy ujawnia się: podczas zapisywania danych do pliku, który zawiera już wcześniejsze informacje.

Jak sprawdzić: przygotować plik z kilkoma notatkami, wykonać zapis i porównać zawartość pliku przed i po operacji.

Czy ten sam błąd występuje w moim notatniku?

Tak. W pierwotnej wersji MainWindow.xaml.cs metoda OnSaveClicked wykorzystywała File.WriteAllText bezpośrednio na pliku repozytorium. Mogło to uszkodzić strukturę JSON i spowodować utratę zapisanych notatek. Problem został poprawiony przez zastosowanie metody _repository.SaveOrUpdate(note).

3. Nieprawidłowa obsługa błędów zapisu

Błąd w przykładowym kodzie:

Komentarz informuje o obsłudze błędów, ale w metodzie nie ma odpowiedniego mechanizmu.

Rodzaj halucynacji: nieprawdziwe zdanie o kodzie.

Kiedy ujawnia się: podczas analizy kodu lub przy wystąpieniu błędu zapisu.

Jak sprawdzić: otworzyć metodę i sprawdzić, czy rzeczywiście obsługuje wyjątki.

Czy podobny problem występuje w moim notatniku?

Tak. W pierwotnej wersji metody OnSaveClicked wyjątek z File.WriteAllText był przechwytywany, ale program mógł kontynuować wykonywanie instrukcji i wyświetlić komunikat o zapisaniu notatki, mimo że zapis się nie powiódł. Problem został poprawiony. Obecnie błąd zapisu jest obsługiwany, a formularz nie jest czyszczony po nieudanej operacji.

4. Wynik analizy

W projekcie znaleziono problemy związane z bezpośrednim nadpisywaniem pliku JSON, nieprawidłową obsługą błędów oraz odwołaniem do nieistniejącej kontrolki statusu.

Po poprawkach projekt kompiluje się poprawnie. Testy ręczne potwierdziły prawidłowe dodawanie, edytowanie, zapisywanie i usuwanie notatek.