# Opis komponentów systemu
System składa się z trzech komponentów: aplikacji frond-end, aplikacji back-end oraz bazy danych. Poniżej przedstawiono dokładny opis konstrukcji poszczególnych komponentów.

## Aplikacja back-end
Aplikacja back-end powstała przy użyciu języka Java 8 i bazuje na frameworku Springboot 2.2.5.RELEASE. Oprócz tego wykorzystuje różne biblioteki pozwalające na realizację funkcjonalności - są to między innymi Hibernate, Liquibase, Lombok, Jjwt czy Zxing. Aplikacja wykorzystuje również bibliotekę Swagger do tworzenia dokumentacji wystawianych usług.

### Moduł użytkownika
### Moduł wydarzeń
### Moduł zapisów
### Moduł obecności

## Aplikacja front-end
// TODO technologie i moduły

## Baza danych
Wspierane bazy danych to PostgreSQL (zalecana na środowisku produkcyjnym) oraz H2 (środowisko deweloperskie).

Schemat bazy danych jest ściśle związany z modelem dziedziny przedstawionym na stronie [Model](https://github.com/Delebrith/APSI-enrollment/wiki/Model). 