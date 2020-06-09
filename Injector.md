Injector está pensado para usar de forma sencilla la infraestructura y que aún así sea testeable. Sólo es necesario inicializarlo en cada proyecto y luego se puede obtener la infraestructura requerida.

Ejemplo:

```golang
injector.Initialize()
db := injector.GetDB("users") // Cuidado, esto es tipo Database, dentro tiene su mock y sqlx
```