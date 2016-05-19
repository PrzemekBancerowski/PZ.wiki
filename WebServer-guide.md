## Instalacja aplikacji - środowisko developerskie

1.Zainstalować najnowszą wersję mavena zgodnie z instrukcją: **https://maven.apache.org/install.html** (nie zapomnijcie dodać wpisu w **PATH**)

2.Pobrać źródła.

3.Zainstalować PostgreSQL w najnowszej wersji, utworzyć schemat main:
`CREATE SCHEMA main;`

4.Na bazie, na schemacie main(!!!) wykonać skrypt **scripts/create-db.sql**. 

5.Pobrać źródła i wykonać w katalogu głównym:

`mvn clean install`

6.Jeśli wszystko przebiegnie pomyślnie można uruchomić aplikację:

`mvn spring-boot:run`

Domyślnie aplikacja działa na porcie **7755**. Aby zmienić port należy wyedytować plik **src/main/resources/application.yml** i zmienić pozycję server:port.

## Uruchomienie testów

Aby uruchomić testy należy wykonać w katalogu głównym polecenie:
`mvn test`