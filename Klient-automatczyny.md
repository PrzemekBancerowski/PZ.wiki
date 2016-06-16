### 1. Niezbędne library do kompilacji klienta
https://www.dropbox.com/s/varw4zstwh2hghm/lib.zip?dl=0

lub wykonywalny jar:

https://www.dropbox.com/s/70v6sjytaenfs8v/AutomatedClient.jar?dl=0



### 2. Zasada działania

○ Klient sprawdza plik `C:\hosts.dat` w celu zaczytania listy adresów monitorów

○ Pobiera dwa argumenty wejściowe:

   * "CPU" / "Memory" / "Network"

   * Ilość wyświetlanych posortowanych danych z każdego hosta (jak polecenie top) w postaci integer'a

○ Atakuje zaczytane adresy requestem RESTowym oczekując na odpowiedź 

○ Co 5 sekund odświeża wyświetlane dane

○ Klient automatyczny sprawdza czy nie został podłączony nowy sensor - aktualizuje wyświetlane dane



### 3. Odpalanie pod Windowsem
`PZ/AutomaticClient/startAutomatedClient.bat`

**Wymóg:**
Wykonywalny jar powinien znajdować się w lokacji, z której odpalamy wsadówkę.
