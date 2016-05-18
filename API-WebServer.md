# API WebServera

W nagłówkach wszystkich zapytań oprócz /users/login i /users/create musi przychodzić token, zwracany przez webserver podczas logowania.

## Monitory
### GET /monitors
Pobiera listę wszystkich dostępnych monitorów.

Przykładowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
{
  "monitors": [
    {
      "id":1,
      "name":"monitor1",
      "address":"http://monitor1.address"
    },
    {
      "id":2,
      "name":"monitor2",
      "address":"http://monitor2.address"
    }
  ]
}
```
### GET /monitors/{id}
Pobiera informacje na temat danego monitora

Przykładowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
{
  "id": 1,
  "name": "monitor1",
  "address": "http://monitor1.address",
  "hosts": {
    "host1": [
      "sensor6",
      "sensor5",
      "sensor4"
    ],
    "host2": [
      "sensor8",
      "sensor7",
      "sensor9"
    ]
  }
}
```

## Pomiary 

Aktualnie model pomiaru złożonego wygląda następująco:

<table>
<tr>
<td valign="top"><b>nazwa pola</b><br></td>
<td valign="top"><b>typ pola</b><br></td>
<td>Opis<br><br></td>
</tr>
<tr>
<td valign="top"><b>id</b><br><i>required</i></td>
<td valign="top"><b>int</b><br></td>
<td>Id pomiaru złożonego<br><br></td>
</tr>
<tr>
<td valign="top"><b>measurementName</b><br><i>required</i></td>
<td valign="top"><b>string</b><br></td>
<td>Nazwa pomiaru złożonego<br><br></td>
</tr>
<tr>
<td valign="top"><b>operation</b><br><i>required</i></td>
<td valign="top"><b>string</b><br></td>
<td>Operacja, którą obsługuje pomiar złożony.<br><br><i>Możliwe wartości: AVERAGE, MAX, MIN, SUMMARY</i></td>
</tr>
<tr>
<td valign="top"><b>measure</b><br><i>required</i></td>
<td valign="top"><b>string</b><br></td>
<td>Mierzony parametr<br><br><i>Możliwe wartości: CPU, MEMORY, NETWORK</i></td>
</tr>
<tr>
<td valign="top"><b>startTime</b><br><i>required</i></td>
<td valign="top"><b>long</b><br></td>
<td>Czas startu pomiaru w ms<br><br></td>
</tr>
<tr>
<td valign="top"><b>endTime</b><br><i>required</i></td>
<td valign="top"><b>long</b><br></td>
<td>Czas końca pomiaru w ms<br><br></td>
</tr>
<tr>
<td valign="top"><b>sensors</b><br><i>required</i></td>
<td valign="top"><b>date</b><br></td>
<td>Tablica obiektów typu "sensor", których ma dotyczyć pomiar złożony<br><br><i></i></td>
</tr>
</table>


### GET /measurements
Pobiera pełne informacje o pomiarach **złożonych** zdefiniowanych przez danego użytkownika.

Response: Kolekcja pomiarów złożonych, wg modelu zdefiniowanego wyżej.

### GET /measurements/{id}
Pobiera pełne informacje na temat pomiaru złożonego o podanym id. Zwraca poprawne dane tylko wtedy jeśli właściciel tokenu jest również właścicielem żądanego pomiaru. 

Response: Pomiar złożony, wg modelu zdefiniowanego wyżej.
 
### POST /measurements
Tworzy nowy pomiar złożony w bazie danych. W ciele zapytania musi znaleźć się pomiar złożony, wg modelu.

Response: Pomiar złożony z nadanym id.

### DELETE /measurements/{id}
Usuwa pomiar złożony z bazy.

Response: brak / jeśli nie uda się usunąć zasobu poleci wyjątek.

### PUT /measurements/{id}
Aktualizuje pomiar o podanym id. W ciele zapytania powinien znajdować się uaktualniony model pomiaru złożonego.

Response: Zaktualizowany pomiar złożony wg w/w modelu.

### GET /measurement/simple?SensorId=&Measurement=&StartTime=&EndTime=&MaxCount=
Dokonuje pomiaru prostego dla zadanych parametrów.

Request:
<table>
<tr>
<td valign="top"><b>nazwa pola</b><br></td>
<td valign="top"><b>typ pola</b><br></td>
<td>Opis<br><br></td>
</tr>
<tr>
<td valign="top"><b>SensorId</b><br><i>optional</i></td>
<td valign="top"><b>string</b><br></td>
<td>Id sensora. Jeśli null - pobiera z wszystkich dostępnych.<br><br></td>
</tr>
<tr>
<td valign="top"><b>Measurement</b><br><i>required</i></td>
<td valign="top"><b>string</b><br></td>
<td>Rodzaj pomiaru <br><br><i>Możliwe wartości: CPU, MEMORY, NETWORK</i></td>
</tr>
<tr>
<td valign="top"><b>StartTime</b><br><i>optional</i></td>
<td valign="top"><b>long</b><br></td>
<td>Czas startu pomiaru w ms.</td>
</tr>
<tr>
<td valign="top"><b>EndTime</b><br><i>optional</i></td>
<td valign="top"><b>long</b><br></td>
<td>Czas końca pomiaru w ms</td>
</tr>
<tr>
<td valign="top"><b>MaxCount</b><br><i>optional</i></td>
<td valign="top"><b>int</b><br></td>
<td>Limit danych. Jeżeli null - pobiera wszystkie pomiary<br><br></td>
</tr>
</table>

Response:
Kolekcja wartości zadanego pomiaru.

### GET /measurement/complex/{id}
Wykonuje pomiar złożony o podanym id.

Response:
Wartość wynikowa pomiaru.


### GET /hosts
Pobiera wszystkie dostęne hosty.

Response:
Mapa hostów, z informacją o podpiętych sensorach. Przykładowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
{
  "hosts": {
    "host1": [
      "sensor6",
      "sensor5",
      "sensor4"
    ],
    "host2": [
      "sensor8",
      "sensor7",
      "sensor9"
    ]
  }
}
```

### GET /hosts/{monitorId}
Pobiera wszystkie dostęne hosty dla monitora o id monitorId.

Response j/w.

## Autoryzacja użytkownika

### POST /users
Tworzy nowego użytkownika w bazie, nadając mu unikalny token. 

Request:
<table>
<tr>
<td valign="top"><b>nazwa pola</b><br></td>
<td valign="top"><b>typ pola</b><br></td>
<td>Opis<br><br></td>
</tr>
<tr>
<td valign="top"><b>email</b><br><i>required</i></td>
<td valign="top"><b>string</b><br></td>
<td>Email użytkownika<br><br></td>
</tr>
<tr>
<td valign="top"><b>password</b><br><i>required</i></td>
<td valign="top"><b>string</b><br></td>
<td>Hasło użytkownika użytkownika<br><br></td>
</tr>
<tr>
</table>

Response:
<table>
<tr>
<td valign="top"><b>nazwa pola</b><br></td>
<td valign="top"><b>typ pola</b><br></td>
<td>Opis<br><br></td>
</tr>
<tr>
<td valign="top"><b>token</b><br></td>
<td valign="top"><b>string</b><br></td>
<td>Token zarejestrowanego użytkownika<br><br></td>
</tr>
<tr>
</table>

### POST /users/login

Metoda służąca do logowania się użytkownika. Request i response analogicznie jak wyżej.

### GET /users/logout

Metoda służąca do wylogowania się użytkownika.