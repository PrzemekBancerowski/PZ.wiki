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
 