# Ekran logowania

Po wejściu na stronę widoczny jest ekran logowania.

![login screen](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/login-screen.png)

Po lewej stronie ekranu jest panel gdzie użytkownik może wprowadzić login i hasło aby się zalogować

Po zalogowaniu widoczny użytkownik przekierowywany jest do ekranu głównego.

# Ekran główny

Większość ekranu zajmuje obecny widok. Po jego lewej stronie jest rozwijany pasek menu a nad nim jest pasek z nazwą aplikacji i adresem email obecnego użytkownika.

## Menu
![menu view](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/menu-view.png)

Nawigacja między widokami odbywa się przy użyciu menu po lewej stronie ekranu. Rozwinięcie menu pozwala zobaczyć nazwy stron.

## Wylogowanie

Na górze ekranu, po prawej stronie, jest widoczny adres email obecnie zalogowanego użytkownika.

![main screen with logout](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/main-screen-logout.png)

Kliknięcie na niego wyświetla możliwość wylogowania się z aplikacji.

# Widok wszysktich wydarzeń

Pozycja _All events_ z menu pozwala wyświetlić listę wszystkich wydarzeń.

![all events](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/all-events-view.png)

Wydarzenia są wyświetlane w tabelce. Na stronę wyświetlanych jest 10, 20, 50 albo 100 pozycji. Liczbę wyświetlanych pozycji można ustawić na dole tabelki.

W tabelce widoczna jest nazwa, opis, typ wydarzenia i czas w którym się odbywają spotkania. Wydarzenia można sortować i filtrować zarówno po nazwie jak i opisie.

Kliknięcie na nazwę wydarzenia wyświetla jego szczegóły.

## Szczegółowy widok wydarzenia

![event details](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/event-details-view.png)
![event details](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/event-details-view-signed-up.png)
![event details](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/event-details-owner.png)

Okno szczegółów wydarzenia pokazuje jego nazwę, opis, typ, limit uczestników i koszt. Wylistowane są również spotkania odbywające się w ramach tego wydarzenia, wraz z ich opisem, czasem rozpoczęcia i zakończenia, miejscem gdzie się odbywa oraz mówcami.

Widok ten pozwala również na zapisanie się na wydarzenie. Jeżeli to wydarzenie jest płatne, użytkownik zostaje przekierowany na zewnętrzną stronę w celu uiszczenia płatności.

Jeżeli szczegóły wydarzenia został otwarte z widoku utworzonych wydarzeń albo z widoku wydarzeń na których użytkownik jest mówcą, możliwe jest sprawdzenie obecności oraz pobranie listy obecności dla danego spotkania.

## Sprawdzanie obecności

![scan qr](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/scan-qr.png)
![scan qr](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/scan-qr-app.png)
![scan qr](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/scan-qr-ok.png)

Sprawdzanie obecności odbywa się przy użyciu aplikacji [Barcode scanner](https://play.google.com/store/apps/details?id=com.google.zxing.client.android). Jeżeli obecność była sprawdzana, na godzinę po zakończeniu spotkania wszyscy uczestnicy co nie mieli jej sprawdzonej mają ustawiony status obecności na nieobecny.

# Widok obecności

Pozycja _My attendances_ z menu pozwala wyświetlić listę obecności na spotkaniach.

![attendances view](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/my-attendances-view.png)

Wyświetlane są spotkania (nazwa wydarzenia, opis i czas trwania spotkania) wraz ze statusem obecności, jednym z
* Unchecked
* Present
* Absent

W celu sprawdzenia obecności, z tego widoku uzytkownik może wyświetlić QR code dla danego spotkania:

![attendances view](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/my-attendances-qr.png)

Widok obecności pozwala również pobrać listę obecności użytkownika w postaci pliku pdf:

![attendances pdf](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/my-attendances-pdf.png)

# Widok własnych wydarzeń

Pozycja _My events_ z menu pozwala wydarzenia z którymi użytkownik jest związany.

![my events](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/my-events.png)

Widok składa się z trzech tabel. Pierwsza pokazuje wydarzenia na które użytkownik jest zapisany. Druga pokazuje wydarzenia na których użytkownik został wskazany jako mówca. Trzecia pokazuje wydarzenia które użytkownik utrworzył.

Szczegółowy widok wydarzeń na których użytkownik jest mówcą albo które użytkownik utworzył pozwala sprawdzić obecność.

Listę wydarzeń na które użytkownik jest zapisany można pobrać w formacie pdf:

![my enrollments pdf](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/my-enrollments.png)

# Formularz tworzenia wydarzenia

Pozycja _New event_ z menu pozwala utworzyć nowe wydarzenie.

![my events view](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/new-event-view.png)

Początkowe pola formularza pozwalają użytkownikowi ustawić szczegóły wydarzenia. Poniżej można dodać spotkania (konieczne jest przynajmniej jedno), dla których ustawia się opis, miejsce, czas rozpoczęcia i zakończenia oraz mówców (tutaj również, przynajmniej jednego). Aplikacja dba o to, aby w jednym miejscu w tym samym czasie odbywało się wyłącznie jedno spotkanie oraz aby każdy mówca był w tym samym czasie na tylko jednym spotkaniu. Wybór typu wydarzenia jest ograniczony i zależy od roli użytkownika.

Aby zapisać wydarzenie wszystkie wymagane pola formularza muszą być wypełnione.

# Widok historii płatności

Pozycja _My payments_ z menu pozwala wyświetlić historię płatności.

![payments](https://github.com/Delebrith/APSI-enrollment/blob/wiki-screens/wiki/my-payments-view.png)

Dla każdej płatności są pokazywane jej identyfikatory, status oraz wydarzenie którego dotyczy. Klinięcie na wydarzenie pozwala wyświetlić jego szczegółowy opis.
