# API WebServera

# Typy wyliczeniowe
## Measure TODO

## MetricType 
Rodzaj metryki. Dostępne wartości:
<br><b>SIMPLE</b>  - metryka prosta
<br><b>COMPLEX</b> - metryka złożona

# Modele

## MetricModel
Model metryki (zarówno prostej jak i złożonej)

<table>
<tr>
<td valign="top"><b>nazwa pola</b></td>
<td valign="top"><b>typ pola</b></td>
<td>Opis</td>
</tr>
<tr>
<td valign="top"><b>id</b></td>
<td valign="top"><b>String</b></td>
<td>Id metryki</td>
</tr>
<tr>
<td valign="top"><b>description</b></td>
<td valign="top"><b>String</b></td>
<td>Opis metryki<br><br></td>
</tr>
<tr>
<td valign="top"><b>metricType</b></td>
<td valign="top"><b>MetricType</b></td>
<td>Rodzaj metryki</i></td>
</tr>
<tr>
<td valign="top"><b>measure</b></td>
<td valign="top"><b>Measure </b></td>
<td>Mierzony parametr</td>
</tr>
<tr>
<td valign="top"><b>userId</b></td>
<td valign="top"><b>String</b></td>
<td>Id właściciela pomiaru</td>
</tr>
<tr>
<td valign="top"><b>interval</b></td>
<td valign="top"><b>Integer</b></td>
<td>Interwał czasowy pomiaru złożonego</td>
</tr>
<tr>
<td valign="top"><b>windowSize</b></td>
<td valign="top"><b>Integer</b></td>
<td>Okno czasowe pomiaru złożonego</td>
</tr>
</table>

## MonitorModel
Model monitora

<table>
<tr>
<td valign="top"><b>nazwa pola</b></td>
<td valign="top"><b>typ pola</b></td>
<td>Opis</td>
</tr>
<tr>
<td valign="top"><b>id</b></td>
<td valign="top"><b>String</b></td>
<td>Id monitora</td>
</tr>
<tr>
<td valign="top"><b>name</b></td>
<td valign="top"><b>String</b></td>
<td>Nazwa monitora<br><br></td>
</tr>
<tr>
<td valign="top"><b>address</b></td>
<td valign="top"><b>String</b></td>
<td>Adres monitora</i></td>
</tr>
</table>

## SensorModel 
Model sensor

<table>
<tr>
<td valign="top"><b>nazwa pola</b></td>
<td valign="top"><b>typ pola</b></td>
<td>Opis</td>
</tr>
<tr>
<td valign="top"><b>id</b></td>
<td valign="top"><b>String</b></td>
<td>Id sensora</td>
</tr>
<tr>
<td valign="top"><b>hostName</b></td>
<td valign="top"><b>String</b></td>
<td>Nazwa hosta</td>
</tr>
<tr>
<td valign="top"><b>cpu</b></td>
<td valign="top"><b>String</b></td>
<td>Model procesora</i></td>
</tr>
<tr>
<td valign="top"><b>cpuVendor</b></td>
<td valign="top"><b>String</b></td>
<td>Producent procesora</i></td>
</tr>
<tr>
<td valign="top"><b>cpuCoreCount</b></td>
<td valign="top"><b>Integer</b></td>
<td>Ilość rdzeni procesora</i></td>
</tr>
<tr>
<td valign="top"><b>memorySize</b></td>
<td valign="top"><b>BigInteger </b></td>
<td>Rozmiar pamięci</i></td>
</tr>
<tr>
<td valign="top"><b>systemName</b></td>
<td valign="top"><b>String</b></td>
<td>Nazwa systemu</i></td>
</tr>
<tr>
<td valign="top"><b>systemArch</b></td>
<td valign="top"><b>String</b></td>
<td>Architektura systemu</i></td>
</tr>
<tr>
<td valign="top"><b>systemVendor</b></td>
<td valign="top"><b>String</b></td>
<td>Producent systemu</i></td>
</tr>
<tr>
<td valign="top"><b>systemVersion</b></td>
<td valign="top"><b>String</b></td>
<td>Werja systemu</i></td>
</tr>
</table>

## UserModel
Model użytkownika

<table>
<tr>
<td valign="top"><b>nazwa pola</b></td>
<td valign="top"><b>typ pola</b></td>
<td>Opis</td>
</tr>
<tr>
<td valign="top"><b>id</b></td>
<td valign="top"><b>Integer</b></td>
<td>Id użytkownika</td>
</tr>
<tr>
<td valign="top"><b>email</b></td>
<td valign="top"><b>String</b></td>
<td>Email użytkownika</td>
</tr>
<tr>
<td valign="top"><b>password</b></td>
<td valign="top"><b>String</b></td>
<td>Hasło użytkownika</i></td>
</tr>
</table>

# API
## GET /monitors
Pobiera listę wszystkich dostępnych monitorów.

### Response
Body: `List<MonitorModel>`
<br>Status: `200 OK`

## GET /monitors/{monitorId}/sensors
Pobiera listę wszystkich sensorów podpiętych do monitora o id `monitorId`. 

### Response
Body: `List<SensorModel>`
<br>Status: `200 OK`

## GET /monitors/{monitorId}/sensors/{sensorId}/metrics
Pobiera wszystkie metryki zdefiniowane na monitorze dla danego sensora.

### Response
Body: `List<MetricModel>`
<br>Status: `200 OK`

## GET /monitors/{monitorId}/sensors/{sensorId}/metrics/{metricId}
Pobiera definicję metryki o id `metricId`.

### Response
Body: `MetricModel`
<br>Status: `200 OK`

## POST /monitors/{monitorId}/sensors/{sensorId}/metrics
Tworzy nową metrykę na monitorze o id `monitorId `dla sensora o id równym `sensorId`

### Request
Body: `MetricModel`

### Response
Body: `MetricModel`
<br>Status: `201 CREATED`

## DELETE /monitors/{monitorId}/sensors/{sensorId}/metrics/{metricId}
Usuwa definicję metryki o id `metricId`.

### Response
Body: `null`
<br>Status: `200 OK`


## GET /monitors/{monitorId}/sensors/{sensorId}/metrics/{metricId}/measurements

Parametry opcjonalne:
<br> `Long fromTime` - moment od którego pobierane są pomiary
<br> `Long toTime` - moment do którego pobierane są pomiary

Pobiera wartości pomiarów dla metryki o id `metricId`

### Response
Body: `List<BigDecimal>`
<br>Status: `200 OK`


## POST /users/create
Tworzy nowego użytkownika

### Request
Body: `UserModel`

### Response
Body: `UserModel`
<br>Status: `201 CREATED`

## POST /users/login
Metoda służąca do logowania się użytkownika

### Request
Body: `UserModel`

### Response
Body: `null`
<br>Status: `200 OK`


### GET /users/logout

Metoda służąca do wylogowania się użytkownika.

### Response
Body: `null`
<br>Status: `200 OK`
