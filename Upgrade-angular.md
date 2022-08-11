# Actualitzar a Angular 14

Per defecte, la plantilla de Visual Studio crea un projecte amb Angular 13. Com que ja hi ha la versió 14, es millor actualtizar el projecte ara que està en el seu estat inicial.

```cmd
ng update @angular/core@14 @angular/cli@14
```

_package.json_:
```json
{
  "dependencies": {
    "@angular/animations": "^14.1.2",
    "@angular/common": "^14.1.2",
    "@angular/compiler": "^14.1.2",
    "@angular/core": "^14.1.2",
    "@angular/forms": "^14.1.2",
    "@angular/platform-browser": "^14.1.2",
    "@angular/platform-browser-dynamic": "^14.1.2",
    "@angular/router": "^14.1.2",
    ...
  },
  "devDependencies": {
    "@angular-devkit/build-angular": "^14.1.2",
    "@angular/cli": "^14.1.2",
    "@angular/compiler-cli": "^14.1.2",
    "typescript": "~4.6.2"
    ...
  }
}
```