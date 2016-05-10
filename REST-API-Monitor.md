# API Monitora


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
