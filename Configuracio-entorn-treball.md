# Configuració de l'entorn de treball

Per treballar de forma eficient, recomano editar la part d'angular amb __VS Code__ i executar el client des de la consola.

La part d'ASP.NET Core es pot editar i executar des del __Visual Studio__ o també fer servir __VS Code__ per editar i el terminal per executar.

En els dos casos, recomano treure el projecte d'Angular de la solució de Visual Studio.

![ConfigEntornTreball01](images/ConfigEntornTreball01.png)


## Executar la Web Api des del terminal

Obre un terminal dins el projecte de la Web Api i executa una de les següents comandes:

Iniciar la Web Api
```cmd
dotnet run
```

o Inciar la Web Api i comprovar si hi ha canvis en el codi 
```cmd
dotnet watch
```

![ConfigEntornTreball02](images/ConfigEntornTreball02.png)

## Executar l'aplicació angular

Obre un terminal dins el projecte de la Web Api i executa :

Instal·la els paquets necessaris:
```cmd
npm install
``` 

![ConfigEntornTreball03](images/ConfigEntornTreball03.png)

Executa l'aplicació:
```cmd
npm start
``` 
![ConfigEntornTreball04](images/ConfigEntornTreball04.png)

# Veure el resultat

Si tot és correcte, obrint en el navegador l'adreça https://localhost:4200/ veuràs el resultat.

![ConfigEntornTreball05](images/ConfigEntornTreball05.png) 
