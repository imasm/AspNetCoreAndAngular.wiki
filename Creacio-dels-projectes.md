# Creació dels projectes

## ASP.NET Core 6 Web Api

### Creació del projecte

Obriu Visual Studio 2022 i crea un projecte __ASP.NET Core Web Api__  nou. 
- Escull el nom del projecte: __WebBackend__
- Tria la ubicació on vulguis guardar el projecte.
- Escull un nom per la solució: __AspNetAndAngular__

![CreateWebApi01](images/CreateWebApi01.png)

- Framework: __.NET 6.0__
- Autentificació: __Cap__
- Configurar per HTTPS: [x]
- Utilitzar Controladors: [x]
- Compatibilitat amb OpenApi: [x]

![CreateWebApi02](images/CreateWebApi02.png)

### Canvis en el projecte
Obre el fitxer _Properties\launchSettings.json_ i canvia els ports que hi ha per defecte deixant la connexió https amb el port 5001 i el 5000 per la http.

![CreateWebApi03](images/CreateWebApi03.png)

### Execució
Executa el projecte i comprova que s'obre la pàgina de swagger mostrant les crides de l'API 

![CreateWebApi04](images/CreateWebApi04.png)


## Angular App

### Creació del projecte

Dins la mateixa solució, afegeix un projecte nou del tipus __Standalone Typescript Angular Project__

- Nom del projecte: __AngularApp__
- Add integration for Empty ASP.NET Web API Project : [X]

![CreateAngular01](images/CreateAngular01.png)

![CreateAngular02](images/CreateAngular02.png)

## Més informació

Per mes informació, consulta la documentació de Microsoft a la pàgina 
[Tutorial: Create an ASP.NET Core app with Angular in Visual Studio](https://docs.microsoft.com/en-us/visualstudio/javascript/tutorial-asp-net-core-with-angular?view=vs-2022)