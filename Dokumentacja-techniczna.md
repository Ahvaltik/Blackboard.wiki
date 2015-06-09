# Wizja
## Słownik
tablica - obszar wirtualny stanowiący cel projektu, zawierający elementy które można zobrazować na dwu wymiarowej powierzchni
## Opis projektu
Celem projektu jest stworzenie aplikacji typu web service, zapewniającej współdzielenie informacji pod postacią rysunku przez wielu użytkowników. Serwis posiada także funkcję czatu, a co za tym idzie jest możliwość identyfikacji użytkownika.
## Wymagania
### Wymagania funkcjonalne
* System powinien zapewniać współdzielenie informacji dotyczącej rysunków pomiędzy użytkownikami
* System przechowywać informację o rysunkach
* System pozwala na dodawanie nowych elementów rysunku
* System zapewnia komunikację pomiędzy użytkownikami
* Możliwe jest stworzenie trzech różnych elementów rysunku linii, elipsy oraz prostokąta

### Wymagania niefunkcjonalne
#### Użyte technologie i języki programowania
* Java 8
* Html 5
* JavaScript
* AJAX
* Apache Tomcat
* XML

# Architektura systemu

Architektura systemu, tak jak architektura każdego web service składa się z warstwy klienta i serwera. Serwer swoją implementacją dostarcza kod klienta oraz odpowiada na jego zapytania. Serwer jest w stanie serializować swoje dane.

Klient posiada 2 "stany":
* stronę logowania
Jest ona wysyłana do przeglądarki, kiedy nazwy użytkownika nie ma wśród parametrów. Służy identyfikacji użytkownika dla czatu oraz tablicy.
* stronę z tablicą
Wysyłana do przeglądarki użytkowinika ze znaną nazwą. Zawiera obszar do rysowania oraz czat.

W systemie występują dwa rodzaje przesyłanych struktur danych:
* Wiadomość czatu
* Kształt należący do rysunku

# Opis implementacji
## Implementacja serwera
Serwer został stworzony w języku Java, dziedziczy on po klasie HttpServlet i dostarcza kod klienta do przeglądarki użytkownika oraz odpowiada na zapytania klienta.

## Implementacja klienta
Kod klienta stworzony z użyciem Html oraz JavaScript stanowi UI aplikacji. Tylko klient rozpoczyna komunikację i to na jej podstawie wykonywane są operacje na serwerze. Klient rozpoczyna pracę od strony logowania.

## Komunikacja
Komunikacja serwera z klientem przebiega w następujący sposób:

1. Serwer wysyła html strony logowania do klienta  
2. Klient (strona logowania) wysyła nazwę użytkownika, a serwer odbiera i zapamiętuje ją do dalszej współpracy  
3. Serwer wysyła html strony z tablicą  
4. Klient jest w stanie wysyłać zapytania http do serwera:  
Komunikacja realizowana jest za pomocą AJAX. Wykorzystywany jest do tego obiekt javascript XMLHttpRequest.
Klient posiada 4 rodzaje zapytań:
  * pobranie danych rysunku
  * przesłanie danych rysunku oraz ich pobranie
  * pobranie wiadomości czatu
  * przesłąnie wiadomości do czatu oraz ich pobranie

Podczas każdego z zapytań wysyłane są dane w postaci kodu XML zawierającego zmiany stanu tablicy zawierającej wybrane struktury, w tym wypadku będącym listą dodanych elementów, po stronie odpowiednio serwera i klienta.  
5. Klient kończy pracę i wysyła informację o zakończeniu pracy.