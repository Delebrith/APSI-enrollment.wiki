## Zadanie 1. Zapisy
Zadaniem modułu jest umożliwienie zapisywania się w sposób elektroniczny na zajęcia i wydarzenia. Uwierzytelnienie studenta będzie opierać sięna systemie dziekanatowym i systemie pojedynczego logowania (SSO). System będzie pozwalał na definiowanie zajęć i wydarzeń przez organizatorów:
* projekty, laboratoria, itp.zajęcie – przez prowadzących,
* konsultacje – przez prowadzących,
* seminaria –przez sekretarzy,
* szkolenia, kursy, warsztaty – przez organizatorów,
* konferencje, spotkania – przez organizatorów.

Każde wydarzenie ma określone parametry, w szczególności:
* datę (cykl),
* miejsce,
* osoby prowadzące,
* liczbę uczestników,
* warunki wstępne dla uczestników,
* płatność.

System powinien weryfikować tworzenie wydarzeń: dostępność w danym terminie miejsca (sala, obiekt) oraz prowadzących. Przy zapisach musi następować weryfikacja zapisujących się względem spełnienia warunków (na podstawie danych z systemu dziekanatowego i/lub deklaracji) oraz dostępności miejsc. Dla zajęć płatnych system powinien pozwalać na dokonanie płatności w formie elektronicznej. System powinien pozwalać na sprawdzanie wejściówek w sytuacjach, gdy jest to wymagane. Powinny być one tworzone w postaci kodów QR i dostępne na urządzeniach mobilnych lub w formie drukowanej. System będzie zintegrowany z modułem weryfikacji obecności, który na podstawie sprawdzanych wejściówek lub w inny sposób będzie rejestrować faktyczną obecność osób na zajęciach / wydarzeniach. 

System powinien przechowywaćhistorię zapisów i obecności każdej osoby. Historia ta powinna pozwalać na generowanie i drukowanie listy odbytych zajęć, kursów, szkoleń, itp.

## Ustalenia dodatkowe
* logowanie SSO zostaje zastąpione logowaniem przez login i hasło
* konfiguracja ról w systemie jest uproszczona i znajduje się w kodzie programu