## Użyte technologie:
1. PostgreSQL 9.4.8
2. JDBC Java
3. Spring 1.2.5 
4. Maven
5. Jetty
6. Jackson Java 2.0
7. Jersey Java


### PostgreSQL 
PostgreSQL jest to opensource'owa relacyjno-obiektowa baza danych, wolna zarówna na użytek własny, jak i komercyjny. 
Podstawowymi klauzulami SQL, dzięki którym będzie można już współpracować z bazą danych, są: CREATE TABLE, SELECT, INSERT, UPDATE, DELETE.
Na potrzeby naszego projektu w Monitorze zostały stworzone dwie poniższe tabele :

`CREATE TABLE SENSOR_DETAILS (
 id serial primary key,
 sensorId text,
 cpu_value integer,
 cpu_unit text,
 network_value integer,
 network_unit text,
 memory_value integer,
 memory_unit text,
 procRunning integer,
 procSleeping integer,
 procStopped integer,
 threads integer,
 zombie integer
);`

`CREATE TABLE SENSOR_METADATA (
 id serial primary key,
 sensorId text,
 name text,
 vendor text,
 version text,
 architecture text,
 cpu_model text,
 cpu_vendor text,
 cpu_cores text,
 cpu_cache text,
 hostname text,
 dns text
);`

### JDBC Java
JDBC (Java Database Conectiviti) jest interfejsem pozwalającym połączyć aplikację Javy z zewnętrzną bazą danych za pomocą odpowiednich sterowników. Dużą zaletą JDBC jest łatwość przejścia na inny system bazodanowy, co najczęściej odbywa się bez zmian w kodzie aplikacji lub ze znikomą ich ilością. Polega to zazwyczaj na zmianie sterownika JDBC na taki, który współpracuje z systemem bazodanowym do którego chcemy mieć dostęp w aplikacji.
W projekcie wykorzystaliśmy PostgreSQL JDBC. Stworzony przez nas Monitor łączy się z poniższą bazą danych:

>**Host :** ec2-54-235-120-118.compute-1.amazonaws.com `<br />`
>**Database :** dd5fmjf2ek3hib `<br />`
>**User :** wpzvaplckvrdhi `<br />`
>**Port :** 5432 `<br />`
>**Password :** NcZlco3bj1ilgSws42m_uwG1Nk

### Spring 1.2.5
Spring Java jest frameworkiem stworzonym dla platformy Java Platform Enterprise Edition. Spring nie jest ściśle związany z jednym językiem programowania i może być zastosowany także na platformie .NET. Architektura Spring obejmuje wszystkie warstwy aplikacji i podsuwa rozwiązania, które mogą być stosowane zarówno w warstwie prezentacji, jak i w warstwie integracji i warstwie danych.
W Monitorze wykorzystaliśmy framework Spring do stworzenia aplikacji Listenera. 
Za pomocą Listenera nasłuchujemy na odpowiednim porcie UDP wiadomości, które będą rozsyłać Sensory. Odebrane wiadomości będą obiektami JSON.

### Maven
Maven jest narzędziem bardzo ułatwiającym budowę oprogramowania na platformie Java. Dzięki temu frameworkowi z łatwością możemy zarządzać bibliotekami, ponieważ narzędzie samo ściąga i pakuje wszystko, co jest potrzebne do uruchomienia aplikacji. 

### Jetty
Jetty jest darmowym serwerem www oraz kontenerem serwletów Javy. Jest on w całości napisany w Javie i rozpowszechniany na licencji Apache 2.0. Rozwój projektu rozpoczął się w 1995 roku. Jego głównymi zaletami są efektywność oraz duża skalowalność. Dodatkowo zapewnia nam interfejs HTTP. Jetty jest jednym z najszybszych dostępnych kontenerów serwletów, dzięki czemu znajduje tak duże zastosowanie w wielu dużych projektach, m.in. AliceBot, BugKill, JIRA.

### Jackson Java 2.0
Jackson Java jest to bardzo popularna i wydajna biblioteka Javy do serializowania i mapowania obiektów Javy na obiekty w formacie JSON oraz na odwrót.
JSON (JavaScript Object Notation) – jest jednym z nieformalnych sposobów wymiany danych komputerowych. JSON jest formatem tekstowym i niezależnym od języków programowania, ale używa konwencji które są znane w takich językach jak : C, C++, C#, Java, JavaScript, Perl, Python – dzięki temu JSON jest idealnym narzędziem do wymianę danych. 
JSON powstał w oparciu o dwie struktury:
Zbiór par nazwa/wartość. W różnych językach jest to implementowane jako obiekt, rekord, struktura, słownik, tabela hash, lista z kluczem, albo tabela asocjacyjna. 
Uporządkowana lista wartości. W większości języków implementuje się to za pomocą tabeli, wektora, listy, lub sekwencji.
W naszym projekcie tabele baz danych przedstawione w punkcie 1 są dla nas klasami Javy. Dlatego każdy rekord tabeli będzie traktowany jako nowy obiekt Javy. Za pomocą Jackson Java będziemy tak stworzone obiekty mapować na JSON.

### Jersey Java
Jersey jest opensource'owym frameworkiem do tworzenia RESTful webserwerów. RESTful WEB Api jest usługą sieciową która bazuje na protokole HTTP i wzorcu REST.

## Jak odpalić REST-service monitora (wymagany zainstalowany Maven i JDK8):
1. `cd ${GIT_ROOT}/Monitor/Webservice`
2. `mvn clean compile exec:java`

## Jak odpalic listener-service monitora (wymagany zainstalowany Maven i JDK8):
1. `cd ${GIT_ROOT}/Monitor/Listener`
2. `mvn clean install -Pprod`
3. `cd target`
4. `java -jar listener-core-1.2.5.RELEASE.jar`
