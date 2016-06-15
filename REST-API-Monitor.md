# API Monitora
Adres serwera: https://boiling-refuge-92080.herokuapp.com

## GET /hello
https://boiling-refuge-92080.herokuapp.com/hello

Welcome message :+1: . Test czy rest-service dziala


## GET /hosts
https://boiling-refuge-92080.herokuapp.com/hosts

Zwraca Hosty i ich sensoryId podpiete do monitora

Przykladowy Response:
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

## GET /sensors
https://boiling-refuge-92080.herokuapp.com/sensors

Zwraca sensory podpiete do monitora

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
[
{"id":"sensor4","sysName":"sensor4name","sysVendor":"vendor4","sysVersion":"v1","systemArch":"arch","cpu":"core3","cpuVendor":"intel","cpuCoreCount":"3","hostName":"host1","Dns":"dns1","CreatedOn":"2000000000"},
{"id":"sensor5","sysName":"sensor5name","sysVendor":"vendor5","sysVersion":"v1","systemArch":"arch","cpu":"core3","cpuVendor":"intel","cpuCoreCount":"3","hostName":"host1","Dns":"dns1","CreatedOn":"3000000000"}
]

```

## GET /sensors/:sensorId/metrics
https://boiling-refuge-92080.herokuapp.com/sensors/sensor6/metrics

Zwraca metryki dla podanego sensora

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
[
  {"id":"metricId","description":"metric desc","metricType":"metric type","measure":"metric measure","userId":"user id","interval":100,"windowSize":230},
  {"id":"metricId","description":"metric desc","metricType":"metric type","measure":"metric measure","userId":"user id","interval":100,"windowSize":230}
]
```

## POST /sensors/:sensorId/metrics
https://boiling-refuge-92080.herokuapp.com/sensors/sensor6/metrics

Dodaje metryki dla podanego sensora

Przykladowy payload:
```
HTTP/1.1 200 OK
Content-Type: application/ json
Accept: application/json

{"id":"metricId","description":"metric desc","metricType":"metric type","measure":"metric measure","userId":"user id","interval":100,"windowSize":230}
```

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
{"id":"metricId","description":"metric desc","metricType":"metric type","measure":"metric measure","userId":"user id","interval":100,"windowSize":230}
```

## GET /sensors/:sensorId/metrics/:metricId
https://boiling-refuge-92080.herokuapp.com/sensors/sensor6/metrics/1

Zwraca metryke sensora

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
{"id":"metricId","description":"metric desc","metricType":"metric type","measure":"metric measure","userId":"user id","interval":100,"windowSize":230}
```

## DELETE /sensors/:sensorId/metrics/:metricId
https://boiling-refuge-92080.herokuapp.com/sensors/sensor6/metrics/1

Usuwa metryke sensora

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: text/plain
Deleted sensor6 sensor's 1 metric
```

## GET /sensors/:sensorId/metrics/:metricsId/measurements
https://boiling-refuge-92080.herokuapp.com/sensors/sensor6/metrics/1/measurements

Zwraca wyniki dla metryki sensora

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
[9171592763895402180,7568567626381907751,14234874661850116,750264327483252040,4532790275586805972,2952501478004670765,1985115244300861905]
```

## GET /last_measurements 
https://boiling-refuge-92080.herokuapp.com/last_measurements 

Zwraca ostatnie wyniki metryk

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
[9171592763895402180,7568567626381907751,14234874661850116,750264327483252040,4532790275586805972,2952501478004670765,1985115244300861905]
```


## GET /sensors/{sensorId}
https://boiling-refuge-92080.herokuapp.com/sensors/sensor6

Metadane dotyczace danego sensora.

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
{
  "SensorId": "sensor6",
  "Name": "sensor6name",
  "Vendor": "vendor6",
  "Version": "v1",
  "Architecture": "arch",
  "CpuModel": "core 3",
  "CpuVendor": "intel",
  "CpuCores": "3",
  "CpuCache": "cache1",
  "Hostname": "host1",
  "Dns": "dns1",
  "CreatedOn": "4000000000"
}
```


## GET /sensorDetails?SensorId=<sensorId>&Measurement=<measure>&MaxCount=<count>&StartTime=<starttime>&EndTime=<endtime>
https://boiling-refuge-92080.herokuapp.com/sensorDetails/simple?SensorId=sensor6&Measurement=CPU&MaxCount=100&StartTime=0&EndTime=100000000000

Proste pomiary danego sensora. 
StartDate i EndDate opcjonalne (jezeli null to przyjmowany jest odpowiednio 0 lub akutalna data), podawane sa w postaci timestampu.
MaxCount - limit danych, opcjonalne, jezeli null to pobiera wszystkie pomiary.
Measurement - wymagany, mozliwe wartosci "CPU", "Network", "Memory".

Przykladowy response:
```
HTTP/1.1 200 OK
Content-Type: application/ json
{
  "values": [ 100, 200, 300, 400 ]
}
```


## POST /sensorDetails/complex
https://boiling-refuge-92080.herokuapp.com/sensorDetails/complex

Zlozone pomiary sensorow.

Przykladowy payload:
```
HTTP/1.1 200 OK
Content-Type: application/ json
{
  "Operation" : "Summary",
  "Measure" : "CPU",
  "StartTime": 0,
  "EndTime" : 100000000000,
  "sensors" : [ 
    { "id" : "sensor6", "name" : "myname"},
     { "id" : "sensor4", "name" : "myname"}
  ]
}
```

Mozliwe operacje: Summary, Average, Min, Max.
Mozliwe measure: CPU, Memory, Network.
StartTime, EndTime opcjonalne, w postaci timestampu, jezeli null to przjmowane sa odpowienio 0 lub akutalna data.
sensors - lista sensorow ktora ma podlegac zlozonej operacji.
Wyniki wszystkich sensorow w danym czasie sa przetwarzane zgodnie z operacja i zwracany jest wynik.

Przykladowy resultat:
```
{
  "Value": 100
}
```


***