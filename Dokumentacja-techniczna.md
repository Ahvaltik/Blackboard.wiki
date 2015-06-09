# Wizja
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

W systemie występują dwa rodzaje przesyłanych struktur danych:
* Wiadomość czatu
* Kształt należący do rysunku

# Opis implementacji
## Implementacja serwera
Serwer został stworzony w języku Java, dziedziczy on po klasie HttpServlet i dostarcza kod klienta do przeglądarki użytkownika oraz odpowiada na zapytania klienta.

## Implementacja klienta
Kod klienta stworzony z użyciem Html oraz JavaScript stanowi UI aplikacji. Tylko klient rozpoczyna komunikację i to na jej podstawie wykonywane są operacje na serwerze.

## Komunikacja
Komunikacja realizowana jest za pomocą AJAX.
Klient posiada 4 rodzaje zapytań:
* pobranie danych rysunku
* przesłanie danych rysunku oraz ich pobranie
* pobranie wiadomości czatu
* przesłąnie wiadomości do czatu oraz ich pobranie

Te zapytania realizowane są w postaci kodu XML postaci np.  

`    <request>`  
`        <shape>  
`            <type>elipse</type>`  
`            <x1>0</x1>`  
`            <y1>0</y1>`  
`            <x2>100</x2>`  
`            <y2>100</y2>`  
`        </shape>`  
`    </request>`  