# Opis komponentów systemu
System składa się z trzech komponentów: aplikacji frond-end, aplikacji back-end oraz bazy danych. Poniżej przedstawiono dokładny opis konstrukcji poszczególnych komponentów.

## Aplikacja back-end
Aplikacja back-end powstała przy użyciu języka Java 8 i bazuje na frameworku Springboot 2.2.5.RELEASE. Oprócz tego wykorzystuje różne biblioteki pozwalające na realizację funkcjonalności - są to między innymi Hibernate, Liquibase, Quartz, Lombok, Jjwt czy Zxing. Aplikacja wykorzystuje również bibliotekę Swagger do tworzenia dokumentacji wystawianych usług.

### Moduł użytkownika
Pozwala na zalogowanie przy użyciu loginu i hasła oraz odświeżenie tokenu autoryzacyjnego. Dostarcza też informacji o dostępności użytkowników, którzy mogliby poprowadzić wydarzenia.

### Moduł wydarzeń
Dostarcza informacji o dostępnych wydarzeniach na które można się zapisać, o uprawnieniach do tworzenia wydarzeń oraz o wydarzeniach w których użytkownik bierze udział w określonej funkcji (organizator, prowadzący lub uczestnik). Umożliwia zarejestrowanie nowego wydarzenia. 

### Moduł zapisów
Pozwala zapisać się na wydarzenie oraz uzyskać informację o historii zapisów danego użytkownika.

### Moduł miejsc
Pozwala uzyskać informacje o dostępności miejsc na wydarzenie o konkretnej dacie i liczbie uczestników.

### Moduł obecności
Umożliwia uzyskanie listy obecności użytkowników na spotkaniach danego wydarzenia, uzyskanie historii obecności danego użytkownika na wydarzeniach. Dostarcza możliwość uzyskania kodu QR stanowiącego wejściówkę na wydarzenie oraz możliwość sprawdzenia wejściówki (tożsamego ze sprawdzeniem obecności).

### Moduł płatności
Umożliwia zarejestrowanie nowej płatności użytkownika oraz odczytanie historii jego płatności. Dostarcza również usługę finalizacji płatności, z której korzysta zewnętrzny dostawca - PayU.

### Moduł kodów QR
Pozwala na generację kodu QR w zadanym rozmiarze kodującego określony tekst.

## Aplikacja front-end
// TODO technologie i moduły

Do stworzenia aplikacji zastosowane zostały następujące technologie: 
 - [Angular 9](https://angular.io/) - framework przeznaczony do rworzenia aplikacji webowych
 - [Clarity Design](https://clarity.design) - pakiet komponentów UI/UX dla frameworku Angular
 - [ngx-translate](https://github.com/ngx-translate/core) - pakiet lokalizacji (i18n) dla frameworku Angular
 - [jsPDF](https://github.com/MrRio/jsPDF) - biblioteka pozwalająca na generowanie plikow PDF z kodu JS

## Baza danych
Wspierane bazy danych to PostgreSQL (zalecana na środowisku produkcyjnym) oraz H2 (środowisko deweloperskie).

Schemat bazy danych jest ściśle związany z modelem dziedziny przedstawionym na stronie [Model](https://github.com/Delebrith/APSI-enrollment/wiki/Model). Schemat bazy danych przedstawia rysunek poniżej. Poza tabelami na schemacie w bazie znajdują się też tabele generowane przez Liquibase oraz Quartz.
![db scheme](https://imgur.com/a/QNfHH6e)