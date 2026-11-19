Dziennik weryfikacji
Wpis 1 – wsteczna weryfikacja budowy 2
Sprawdzone: pierwotny kod metody OnSaveClicked.
Wynik: wykryto bezpośrednie nadpisywanie pliku repozytorium za pomocą File.WriteAllText.
Sprawdzone: obsługa wyjątków podczas zapisywania.
Wynik: wykryto możliwość kontynuowania operacji po nieudanym zapisie.
Nie sprawdzono wcześniej: czy plik JSON zachowuje prawidłową strukturę po zapisaniu kolejnych notatek.
Wniosek: część kodu została przyjęta bez dokładnego sprawdzenia sposobu zapisywania danych.
Wpis 2 – bieżąca weryfikacja
Budowanie projektu
Sprawdzone: dotnet build.
Wynik: kompilacja zakończona powodzeniem. Projekty notatnik oraz notatnik.Tests zostały poprawnie zbudowane.
Uruchomienie aplikacji
Sprawdzone: uruchomienie aplikacji i korzystanie z interfejsu.
Wynik: aplikacja uruchamia się poprawnie.
Zapisywanie i edytowanie
Sprawdzone: dodawanie dwóch notatek oraz edycja pierwszej.
Wynik: notatki zostały zapisane, a zmieniona treść pierwszej notatki została zachowana po ponownym uruchomieniu aplikacji.
Usuwanie
Sprawdzone: usuwanie zaznaczonej notatki.
Wynik: notatka została usunięta.
Nie wiadomo
Nie sprawdzono jeszcze zachowania aplikacji przy jednoczesnym dostępie do pliku notes.json z innego programu.
Nie wykonano testu przy braku uprawnień do zapisu pliku.

Sprawdzenie dokumentacji
Nazwa: ObservableCollection<T>.
Miejsce w projekcie: MainWindow.xaml.cs.
Dokumentacja: https://learn.microsoft.com/pl-pl/dotnet/api/system.collections.objectmodel.observablecollection-1
Data odczytania: 19.11.2026.
Co robi: ObservableCollection<T> przechowuje kolekcję obiektów i powiadamia interfejs użytkownika o dodaniu, usunięciu lub zmianie elementów kolekcji.
Wynik: klasę znaleziono w oficjalnej dokumentacji Microsoft.