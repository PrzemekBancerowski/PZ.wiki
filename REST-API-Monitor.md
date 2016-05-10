# API Monitora

## GET /measurements
Pobiera wszystkie podstawowe informacje (nazwa, id oraz parametry bez wartości) o pomiarach prostych i złożonych zdefiniowanych przez użytkownika o podanym tokenie. Token przesyłany jest w nagłówku zapytania.

### URL zasobu:
```
    http://localhost:8080/HostMonitor/api/measurements 
```

### Parametry:
* brak

### Przykładowe zapytanie:
```
    curl http://localhost:8080/HostMonitor/api/measurements \
        -H "Content-Type: application/json;charset=UTF-8" \
        -H "Token: 350f33d0-0704-4cc2-98ed-b407fbaf17a8"
```

### Przykładowa odpowiedź:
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
## GET /measurements/{id}
Pobiera pełne informacje na temat pomiaru o podanym id. Zwraca poprawne dane tylko wtedy jeśli właściciel tokenu jest również właścicielem żądanego pomiaru. Token przesyłany jest w nagłówku zapytania.

### URL zasobu:
```
http://localhost:8080/HostMonitor/api/measurements/{id}

```

### Parametry:
* brak

### Przykładowe zapytanie:
```
curl http://localhost:8080/HostMonitor/api/measurements/8 \
    -H "Content-Type: application/json;charset=UTF-8" \
    -H "Token: 350f33d0-0704-4cc2-98ed-b407fbaf17a8"
```

### Przykładowa odpowiedź:
```
HTTP/1.1 200 OK
Content-Type: application/ json

    {
        "measName": “moj pomiar”,
        "fromDate": "2016-04-15",
        "toDate": "2016-04-20",
        "interval": 500,
        "sensors": [
			{
				"sensorName": "sensor1",
				 "dataToBeMeasured": {
					 "RAM": 1,
					 "CPU": 1,
					  ...
					  ...
					 "HDD": 0,
				 }
			},
			{
				"sensorName": "sensor2",
				 "dataToBeMeasured": {
					 "RAM": 0,
					 "CPU": 1,
					  ...
					  ...
					 "HDD": 1,
				 }
			}
		]
    }
```

 
## POST /measurements
Tworzy nowy pomiar w bazie. W nagłówku zapytania musi przesłany być token, który służy do poprawnego przypisana nowego pomiaru do aktualnie zalogowanego użytkownika.

### URL zasobu:
```
http://localhost:8080/HostMonitor/api/measurements/

```

### Parametry:
<table>
<tr>
<td valign="top"><b>measName</b><br><i>required</i></td>
<td>Nazwa pomiaru złożonego<br><br><i>Przykład: Pomiar1</i></td>
</tr>
<tr>
<td valign="top"><b>monitorId</b><br><i>required</i></td>
<td>Id monitora do którego należy pomiar złożony<br><br><i>Przykład: 5</i></td>
</tr>
<tr>
<td valign="top"><b>fromDate</b><br><i>required</i></td>
<td>Data od której pobrane będą pomiary<br><br><i>Przykład: 2016-04-15</i></td>
</tr>
<tr>
<td valign="top"><b>toDate</b><br><i>required</i></td>
<td>Data do której pobierane będą pomiary<br><br><i>Przykład: 2016-04-20</i></td>
</tr>
<tr>
<td valign="top"><b>interval</b><br><i>required</i></td>
<td>Przerwa pomiędzy kolejnymi pomiarami pobranymi z bazy podawana w sekundach<br><br><i>Przykład: 500</i></td>
</tr>
<tr>
<td valign="top"><b>sensors</b><br><i>required</i></td>
<td>Tablica obiektów typu "sensor", każdy element zawiera id sensora z którego pobierane będą pomiary oraz strukturę dataToBeMeasured zawierająca informację o tym które podzespoły będą brane pod uwagę podczas pobierania pomiarów (0 - nie brany pod uwagę; 1 - brany pod uwagę)<br><br><i></i></td>
</tr>
</table>

### Przykładowe zapytanie:
```
curl http://localhost:8080/HostMonitor/api/measurements/ \
    -H "Content-Type: application/json;charset=UTF-8" \
    -H "Token: 350f33d0-0704-4cc2-98ed-b407fbaf17a8" \
    -d {
        "measName": “moj pomiar”,
        "monitorId": 5
        "fromDate": "2016-04-15",
        "toDate": "2016-04-20",
        "interval": 500,
        "sensors": [
			{
				"sensorId": 1,
				 "dataToBeMeasured": {
					 "RAM": 1,
					 "CPU": 1,
					  ...
					  ...
					 "HDD": 0,
				 }
			},
			{
				"sensorId": 2,
				 "dataToBeMeasured": {
					 "RAM": 0,
					 "CPU": 1,
					  ...
					  ...
					 "HDD": 1,
				 }
			}
		]
    }
```

### Przykładowa odpowiedź:
```
HTTP/1.1 201 Created
Content-Type: application/ json

    {
        "measName": “moj pomiar”,
        "monitorId": 5
        "fromDate": "2016-04-15",
        "toDate": "2016-04-20",
        "interval": "500",
        "sensors": [
			{
				"sensorId": 1,
				 "dataToBeMeasured": {
					 "RAM": 1,
					 "CPU": 1,
					  ...
					  ...
					 "HDD": 0,
				 }
			},
			{
				"sensorId": 2,
				 "dataToBeMeasured": {
					 "RAM": 0,
					 "CPU": 1,
					  ...
					  ...
					 "HDD": 1,
				 }
			}
		]
    }
```


## PUT /measurements/{id}
Aktualizuje pomiar o {id}. Aby operacja się powiodła, w nagłówku wiadomości musi zostać wysłany token użytkownika, który jest “właścicielem” zdefiniowanego pomiaru.

## DELETE /measurements/{id}
Usuwa pomiar o {id}. Aby operacja się powiodła, w ciele wiadomości musi zostać wysłany token użytkownika, który jest “właścicielem” zdefiniowanego pomiaru.

## GET /measurements/{id}/data
Dla istniejącego pomiaru złożonego o {id}, pobiera wszystkie pomiary dla zdefiniowanych sensorów z podanego okresu itd. Aby operacja się powiodła, w ciele wiadomości musi zostać wysłany token użytkownika, który jest “właścicielem” zdefiniowanego pomiaru.

## GET /hosts
Pobiera informacje o hostach i ich zasobach. Domyślnie pobierane jest 10 ostatnich pomiarów z sensora.  
Przykłady użycia:
```
/hosts/?name=’*zeus*’&last=100
```
100 ostatnich pomiarów tylko dla hostów mających w nazwie “zeus”
```
/hosts/?fromDate=’2016-03-01’&dueDate=’2016-03-14’
```
Pomiary z wybranego okresu czasu dla wszystkich hostów

## GET /hosts/{id}
Pobiera informacje o hoście i jego zasobach. Domyślnie pobierane jest 10 ostatnich pomiarów z sensora.  
Przykłady użycia:
```
/hosts/5/?last=100
```
100 ostatnich pomiarów dla hosta o id = 5.
```
/hosts/16/?fromDate=’2016-03-01’&dueDate=’2016-03-14’
```
Pomiary z wybranego okresu czasu dla hosta o id=16.



***
# API WebServera (autoryzacja użytkownika)

**Generalnie sugeruje tutaj wykorzystanie podstawowej metody autoryzacji opisanej tutaj:**
**https://templth.wordpress.com/2015/01/05/implementing-authentication-with-tokens-for-restful-applications/**

Oczywiscie można też wykorzystać autoryzację OAuth2
http://www.ibm.com/developerworks/library/se-oauthjavapt2/

http://stackoverflow.com/questions/15051712/how-to-do-authentication-with-a-rest-api-right-browser-native-clients

Alternatywą może być zrobienie również restowego API do autoryzacji jak poniżej, ale wydaje się że ma to mniejszy sens, gdyż dr Baliś napisał:

> Zasób /users jest niepotrzebny:
> - Nie ma potrzeby zarządzania użytkownikami z poziomu REST API
> - Tożsamość użytkownika (a więc i jego uprawnienia) będzie znana na
> podstawie uwierzytelnienia: user najpierw się loguje, a kolejne
> requesty zawierają uwierzytelnienie (np. w formie tokenów [1])


## POST users/
Tworzy nowego użytkownika w bazie, nadając mu unikalny token.  
URL zasobu:
```
    http://localhost:8080/HostMonitor/api/users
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
   "userId": "3",  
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
 