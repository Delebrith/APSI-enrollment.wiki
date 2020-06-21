# Opis komponentów systemu
System składa się z trzech komponentów: aplikacji frond-end, aplikacji back-end oraz bazy danych. Poniżej przedstawiono dokładny opis konstrukcji poszczególnych komponentów.

## Aplikacja back-end
Aplikacja back-end powstała przy użyciu języka Java 8 i bazuje na frameworku Springboot 2.2.5.RELEASE. Oprócz tego wykorzystuje różne biblioteki pozwalające na realizację funkcjonalności - są to między innymi Hibernate, Liquibase, Lombok, Jjwt czy Zxing. Aplikacja wykorzystuje również bibliotekę Swagger do tworzenia dokumentacji wystawianych usług.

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

### Moduł logowania

Moduł logowania wyświetla prosty formularz login, hasło, który pozwala użytkownikowi aplikacji na zalogowanie się do swojej strony.

### Moduł użytkownika

Moduł użytkownika składa się z kilku widoków pozwalających użytkownikowi na przeglądanie, zapisywanie się, tworzenie i opłacanie wydarzeń oraz na pobieranie niektórych z tych informacji w formacie raportu pdf.

### Widok tworzenia wydarzenia

Pozwala na stworzenie nowego wydarzenia. Ustawienie jego nazwy, opisu, typu, limitu uczestników, kosztu zapisu oraz wszystkich spotkań wraz z datami rozpoczęcia i zakończenia, salami, w których odbędą się spotkania i osobami, które będą prowadzić dane spotkania.

### Widok szczegółów wydarzenia

Jest to widok pomocniczy, używany przez inne widoki jako modal.
Pozwala na przeglądanie szczegółów wydarzenia wraz z powiązanymi z nim spotkaniami.
Pozwala też na zapisane się na wydarzenie i opłacenie go przez przekierowanie
do serwisu PayU. 

### Widok płatności

Pozwala użytkownikowi na przejrzenie wszystkich jego płatności. Zarówno oczekujących jak i już wykonanych.

### Widok obecności

Pozwala użytkownikowi na przejrzenie jego statusu obecności na zapisane wydarzenia. Pozwala również
na pobranie danych o obecnościach danego użytkownika w formacie raportu pdf.

### Widok wszystkich wydarzeń

Pozwala na przeglądanie wszystkich wydarzeń. Przez użycie widoku szczegółów wydarzenia
pozwala na zapisywanie się i opłacanie dowolnego wydarzenia.

### Widok wydarzeń użytkownika

Wyświetla 3 tabele przedstawiające kolejno:
- wydarzenia, na które użytkownik jest zapisany,
- wydarzenia, na których użytkownik jest prowadzącym,
- wydarzenia, których użytkownik jest organizatorem. 

Dodatkowo pozawala na pobranie listy wydarzeń, na które użytkownik jest zapisany
w formacie raportu PDF.

### Widok szczegółów wydarzenia
Pozwala na podgląd szczegółów wydarzenia wraz z listami obecności dla meetingów wchodzących w skłąd danego wydarzenia. Możliwy jest eksport list obecności dla danego meetingu do pliku PDF. Możliwe jest także sprawdzenie obecności przez zeskanowanie kodu QR.

## Baza danych

Wspierane bazy danych to PostgreSQL (zalecana na środowisku produkcyjnym) oraz H2 (środowisko deweloperskie).

Schemat bazy danych jest ściśle związany z modelem dziedziny przedstawionym na stronie [Model](https://github.com/Delebrith/APSI-enrollment/wiki/Model). Schemat ilustruje rysunek poniżej. Na schemacie nie uwzględniono tabel wykorzystywanych przez Liquibase (wersjonowanie) i Quartz (chron job) które znajdują się w bazie.

![db-scheme](https://i.imgur.com/zYnrXbn.png)