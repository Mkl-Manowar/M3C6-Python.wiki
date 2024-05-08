## ¿Que es?
Un método mágico o método dunder, llamados así porque son definidos con una doble barra baja (double underscore) tanto al principio como al final del nombre, son métodos predefinidos de python que proporcionan maneras de definir comportamientos específicos para funcionalidades u operaciones integradas. 

Para definir un método dunder tienes que hacerlo con doble barra baja tanto al principio como al final. 

Un ejemplo sería el método __add__ que se usa de forma automática en las operaciones matemáticas o el método __init__ que es llamado cuando se crea un objeto dentro de una clase. 

## Ejemplos

Cuando escribimos esto: 

`5 + 3 `

Python internamente ejecuta el siguiente codigo sin que podamos verlo: 

`(5).__add__(3) `

 

Otro ejemplo seria el metodo __str__, que transforma un objeto en un bloque de texto legible, como podemos observar en el siguiente ejemplo: 
```+
class Persona: 

  def __init__(self, nombre, edad): 

      self.nombre = nombre 

      self.edad = edad 


  def __str__(self): 

      return f"Me llamo {self.nombre}, y tengo {self.edad} años." 


print(Persona("Mikel", 30)) 
```