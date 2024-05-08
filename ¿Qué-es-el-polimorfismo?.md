# Polimorfismo

## Que es?
La palabra polimorfismo significa “muchas formas”. En programación, polimorfismo se refiere a poder usar funciones o métodos con el mismo nombre que pueden usarse en varios objetos o clases y que darán un resultado distinto. 


## Polimorfismo en clases
Python permite asignar un método con el mismo nombre a clases diferentes, en el siguiente ejemplo veremos como las clases, que serán distintos modelos de coche, usarán el mismo método velocidad_maxima() 

```
class Toyota:  
    def velocidad_maxima(self):  

        print("La velocidad maxima es de 240")    

class BMW:  
    def velocidad_maxima(self):  

        print("La velocidad maxima es de 280")    

class Mercedes:  
    def velocidad_maxima(self):  

        print("La velocidad maxima es de 320")  

toyota = Toyota()  

bmw = BMW()   

mercedes = Mercedes()     

for coche in (toyota, bmw, mercedes):  

    coche.velocidad_maxima() 

 

Lo que nos dara el siguiente resultado:
La velocidad maxima es de 240
La velocidad maxima es de 280
La velocidad maxima es de 320
```
## Polimorfismo en clases con herencia

Tambien podemos usar la “herencia” para hacer que las subclases hereden metodos de la clase principal, pero puedan sobreescribirlos para darnos otro valor. 

En el siguiente ejemplo creamos coche como clase principal, en la que colocaremos modelo y color como atributos, despues crearemos las subclases Toyota, BMW y Ferrari y usaremos la herencia para imprimir esos atributos, junto con la velocidad máxima de cada uno.

```
class Coche:
  def __init__(self, modelo, color,):
    self.modelo = modelo
    self.color = color
  
  def max_speed(self):
        pass

class Toyota(Coche):
    def max_speed(self):
        return "La velocidad maxima es 240 Km/h"

class BMW(Coche):
    def max_speed(self):
        return "La velocidad maxima es 280 Km/h"

class Ferrari(Coche):
    def max_speed(self):
        return "La velocidad maxima es 320 Km/h"

toyota = Toyota("Corolla", "Blanco")
bmw = BMW("Serie 3","Azul")
ferrari = Ferrari("F240","Rojo")

for x in (toyota, bmw, ferrari):
  print(x.modelo)
  print(x.color)
  print(x.max_speed())

Lo que dara el siguiente resultado:
Corolla
Blanco
La velocidad maxima es de 240
Serie 3
Azul
La velocidad maxima es de 280
F240
Rojo
La velocidad maxima es de 320
```

## Más información

Puedes aprender más sobre el polimorfismo  [aqui.](https://ellibrodepython.com/polimorfismo-en-programacion)