## ¿Que es?
Un decorador en Python es una función que recibe otra función como parámetro, le añade algo y retorna una función diferente, de esta forma nos permite modificar su comportamiento sin modificarla permanentemente. 

Esto permite evitar duplicación de código, haciéndolo más legible y fácil de testear.

## Ejemplos
En el siguiente ejemplo, construiremos un decorador que transformara la primera letra del texto en mayuscula. Despues, llamaremos al decorador utilizando  el caracter @ seguido del nombre del decorador y la función que queramos transformar.

```
def decorador_mayus(func):
    def wrapper():
        result = func()
        return result.capitalize()
    return wrapper

@decorador_mayus
def saludo():
    return "hola, mundo!"


print(saludo())
```
Esto dará como resultado: 
`Hola, mundo!`

## Más información
Puedes aprender más sobre los decoradores [aqui.](https://python-intermedio.readthedocs.io/es/latest/decorators.html)