# Wizja
## Opis projektu
Celem projektu jest stworzenie aplikacji typu web service, zapewniającej współdzielenie informacji pod postacią rysunku przez wielu użytkowników.
## Opis użytkownika
Użytkownik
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