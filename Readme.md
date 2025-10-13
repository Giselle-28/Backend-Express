# Proyecto APIRest Express

## Estructura base

>  este proyecto esta separado en capas (router,controller,service,model)

* **router**:...

* **controller**: ...

---

### Patrones
![Patrón layeres](img/img.png)

---

## Proyecto complementario a Frontend React

[Frontend React](https://github.com/Giselle-28/E-commerce-React)

---
## Autores

1. usuario 1
2. usuario 2
3. usuario 3

---
## CORS

``` js
const corsOptions = {
    origin: ["http://localhost:5173"],
    methods:["GET","PUT","POST","DELETE"], //no bloquea directamente sino que es lo que responde al tirar el options
    allowedHeaders: ["Content-Type"]
}

```

> se permite unicamente las peticiones del frente

> se requiere que tengan el header Content-Type

>[!WARNING]
> Es necesario crear un .env con las siguientes configuraciones:

``` js
PORT=
MONGOURL=
MONGOURLEXT=

```