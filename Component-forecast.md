# Creacio d'un component per mostrar els valors de Forecast

## Crea un component nou

Crea el compoent Forecast des del terminal:
```cmd
ng generate component Forecast
```

o de forma abreviada

```cmd
ng g c Forecast
```

## Passa el contingut de app.component.ts a forecast.component.ts

__forecast.components.ts__
```ts
import { HttpClient } from '@angular/common/http';
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-forecast',
  templateUrl: './forecast.component.html',
  styleUrls: ['./forecast.component.css']
})
export class ForecastComponent implements OnInit {
  public forecasts?: WeatherForecast[];

  constructor(private http: HttpClient) { }

  ngOnInit(): void {
    this.getForecast();
  }

  private getForecast() {
    this.http.get<WeatherForecast[]>('/api/weatherforecast').subscribe(result => {
      this.forecasts = result;
    }, error => console.error(error));
  }
}

interface WeatherForecast {
  date: string;
  temperatureC: number;
  temperatureF: number;
  summary: string;
}

```

__forecast.components.html__
```html
<h1 id="tableLabel">Weather forecast</h1>

<p>This component demonstrates fetching data from the server.</p>

<p *ngIf="!forecasts">
    <em>Loading... Please refresh once the ASP.NET backend has started. See <a href="https://aka.ms/jspsintegrationangular">https://aka.ms/jspsintegrationangular</a> for more details.</em>
</p>

<table *ngIf="forecasts">
    <thead>
        <tr>
            <th>Date</th>
            <th>Temp. (C)</th>
            <th>Temp. (F)</th>
            <th>Summary</th>
        </tr>
    </thead>
    <tbody>
        <tr *ngFor="let forecast of forecasts">
            <td>{{ forecast.date }}</td>
            <td>{{ forecast.temperatureC }}</td>
            <td>{{ forecast.temperatureF }}</td>
            <td>{{ forecast.summary }}</td>
        </tr>
    </tbody>
</table>
```

Afegeix el component a app.component.html

__app.component.html__
```html
<app-forecast></app-forecast>
```
