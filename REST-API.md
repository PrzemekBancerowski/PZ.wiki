## POST users/create
Tworzy nowego użytkownika w bazie, nadając mu unikalny token.  
URL zasobu:
```
    http://localhost:8080/HostMonitor/api/users/create
```
Parametry:
* email – adres e-mailowy użytkownika rejestrującego się w serwisie będący jednocześnie jego loginem.
* password – zaszyfrowane hasło zdefiniowane przez użytkownika

Przykładowe zapytanie:
```
    {  
      "email":"user@example.com",  
      "password":"1a1dc91c907325c69271ddf0c944bc72"  
    }  
```

Przykładowa odpowiedź:
```
 HTTP/1.1 201 Created  
 Content-Type: application/ json  
  
 {  
   "userId": "bbb7618f-f59b-4a9d-b60f-7f2a50f9685b",  
   "token": "350f33d0-0704-4cc2-98ed-b407fbaf17a8"  
 } 
``` 

## POST users/login
Logowanie użytkownika.
URL zasobu:
```
    http://localhost:8080/HostMonitor/api/users/login
```
Parametry:
* email – adres e-mailowy użytkownika logującego się w serwisie.
* password – zaszyfrowane hasło zdefiniowane przez użytkownika

Przykładowe zapytanie:
```
    {  
      "email":"user@example.com",  
      "password":"1a1dc91c907325c69271ddf0c944bc72"  
    }  
```

Przykładowa odpowiedź:
```
 HTTP/1.1 200 OK
 Content-Type: application/ json  
  
 {  
   "userId": "bbb7618f-f59b-4a9d-b60f-7f2a50f9685b",  
   "token": "350f33d0-0704-4cc2-98ed-b407fbaf17a8"  
 } 
``` 
 
## GET /users/{token}/measurements
Pobiera wszystkie podstawowe informacje (nazwa, id oraz parametry bez wartości) o pomiarach prostych i złożonych zdefiniowanych przez użytkownika o podanym tokenie.  

URL zasobu:
```
    http://localhost:8080/HostMonitor/api/users/{token}/measurements 
```

Parametry:
* brak

Przykładowe zapytanie:
```
    http://localhost:8080/HostMonitor/api/users/350f33d0-0704-4cc2-98ed-b407fbaf17a8/measurements 
```

Przykładowa odpowiedź:
```
HTTP/1.1 200 OK
Content-Type: application/ json

[
    {
        "measId":1,
        "measName": “pomiar A”
    },
    {
        "measId":7,
        "measName": “pomiar B”
    }
]
```
## GET /users/{token}/measurements/{id}
Pobiera pełne informacje na temat pomiaru o podanym id. Zwraca poprawne dane tylko wtedy jeśli właściciel tokenu jest również właścicielem żądanego pomiaru.

URL zasobu:
```
http://localhost:8080/HostMonitor/api/users/{token}/measurements/{id}
```

Parametry:
* brak

Przykładowe zapytanie:
```
http://localhost:8080/HostMonitor/api/users/350f33d0-0704-4cc2-98ed-b407fbaf17a8/measurements 
```

Przykładowa odpowiedź:
```
HTTP/1.1 200 OK
Content-Type: application/ json

[
    {
        "measId":1,
        "measName": “pomiar A”
    },
    {
        "measId":7,
        "measName": “pomiar B”
    }
]
```

 
## POST /measurements
Tworzy nowy pomiar w bazie. W ciele wiadomości musi przesłany być token, który służy do poprawnego przypisana nowego pomiaru do aktualnie zalogowanego użytkownika.

## PUT /measurements/{id}
Aktualizuje pomiar o {id}. Aby operacja się powiodła, w ciele wiadomości musi zostać wysłany token użytkownika, który jest “właścicielem” zdefiniowanego pomiaru.

## DELETE /measurements/{id}
Usuwa pomiar o {id}. Aby operacja się powiodła, w ciele wiadomości musi zostać wysłany token użytkownika, który jest “właścicielem” zdefiniowanego pomiaru.

## GET /sensors
Pobiera informacje o hostach i ich zasobach. Domyślnie pobierane jest 10 ostatnich pomiarów z sensora.  
Przykłady użycia:
```
/sensors/?name=’*zeus*’&last=100
```
100 ostatnich pomiarów tylko dla hostów mających w nazwie “zeus”
```
/sensors/?fromDate=’2016-03-01’&dueDate=’2016-03-14’
```
Pomiary z wybranego okresu czasu dla wszystkich hostów

## GET /sensors/{id}
Pobiera informacje o hoście i jego zasobach. Domyślnie pobierane jest 10 ostatnich pomiarów z sensora.  
Przykłady użycia:
```
/sensors/5/?last=100
```
100 ostatnich pomiarów dla hosta o id = 5.
```
/sensors/16/?fromDate=’2016-03-01’&dueDate=’2016-03-14’
```
Pomiary z wybranego okresu czasu dla hosta o id=16.
