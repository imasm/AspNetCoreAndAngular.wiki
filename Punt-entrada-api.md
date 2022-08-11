# Canviar el punt d'entrada a la WebApi
Per facilitar la feina, l'accés a l'API es farà des de la URL ```/api/*```

## Backend 

Canvia la ruta del controller:

__Controllers/WeatherForecastController.cs__

```csharp
[ApiController]
[Route("api/[controller]")]
public class WeatherForecastController : ControllerBase
{
    //...
}
```

## Client Api

Canvia la coniguració del proxy per redirigir totes les peticions a /api

__src/proxy.conf.js__
```js
const PROXY_CONFIG = [
  {
    context: [
      "/api",
    ],
    target: "https://localhost:5001",
    secure: false
  }
]

module.exports = PROXY_CONFIG;
```


Canvia la URL on es fa la crida a la api

__src/app/app.component.ts__
```ts
export class AppComponent {
  public forecasts?: WeatherForecast[];

  constructor(http: HttpClient) {
    http.get<WeatherForecast[]>('/api/weatherforecast').subscribe(result => {
      this.forecasts = result;
    }, error => console.error(error));
  }
  
  //....
} 

```