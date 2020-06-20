# Aplikacja w środowisku produkcyjnym
## Wymagania
* Java 8
* Instancja bazy PostgreSQL

## Uruchamianie systemu
Przed uruchomieniem należy ustawić odpowiednie zmienne środowiskowe:
* DB_URL - powinna zawierać adres bazy danych
* DB_USERNAME - nazwa użytkownika bazy danych
* DB_PASSWORD - hasło użytkownika bazy danych
* JWT_SECRET - ciąg znaków używany do podpisywania tokenów JWT używanych w autoryzacji

Do bazy danych należy wgrać dane użytkowników - nazwy, hasła (zakodowane poprzez BCrypt o sile 10), imiona, nazwiska oraz uprawnienia. Dane powinny znaleźć się w tabelach USER_ oraz USER_ROLES. Baza powinna także zawierać dane o dostępnych miejscach na wydarzenia (tabela PLACE).

Aby uruchomić system należy użyć przygotowanego wcześniej pliku .jar. System uruchamiany jest z poziomu konsoli za pomocą polecenia:

`java -jar nazwa_pliku.jar -Dspring.profiles.active=prod`

Aplikacja domyślnie uruchamiania jest na porcie 8080. Aby zmienić port do powyższego polecenia należy dodać flagę `-Dserver.port=twój_port`.
