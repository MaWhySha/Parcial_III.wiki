Objetivo

Desarrollar un sistema de monitoreo de temperaturas para un sensor industrial utilizando listas, estructuras de repetición, manejo de excepciones, match-case y operador ternario.

---

Herramientas utilizadas

- list.append()
- for
- while
- try-except
- ValueError
- match-case
- Operador ternario
- input()

---

Funcionamiento del programa

El programa solicita al usuario ingresar 5 temperaturas enteras.

Cada temperatura es almacenada dentro de una lista utilizando append().

El sistema implementa validación de datos mediante try-except para evitar errores cuando el usuario ingresa texto o caracteres inválidos.

Posteriormente, se recorren todas las temperaturas almacenadas utilizando un bucle for y se clasifican mediante la estructura match-case.

El programa identifica casos especiales como el punto de congelación y el punto de ebullición.

Para cualquier otro valor, se utiliza un operador ternario para determinar si la temperatura se encuentra en un estado estable o crítico.

---

Explicación del código

Inicialización de la lista

temperaturas = []

Se crea una lista vacía para almacenar las temperaturas ingresadas por el usuario.

---

Solicitud de temperaturas

for i in range(5):

El bucle permite solicitar exactamente 5 temperaturas.

---

Validación de datos

while True:

Se utiliza un bucle infinito para seguir solicitando datos hasta recibir un número válido.

---

Manejo de excepciones

try:

Se intenta convertir la entrada del usuario a un número entero.

---

Captura de errores

except ValueError:

Si el usuario ingresa texto o caracteres inválidos, el programa muestra un mensaje de error sin finalizar la ejecución.

---

Almacenamiento de datos

temperaturas.append(valor)

Cada temperatura válida es almacenada dentro de la lista.

---

Recorrido de la lista

for temp in temperaturas:

El bucle recorre cada temperatura almacenada para evaluarla individualmente.

---

Evaluación de casos

match temp:

La estructura match-case permite clasificar las temperaturas según su valor.

---

Caso de congelación

case 0:

Muestra una alerta cuando la temperatura alcanza el punto de congelación.

---

Caso de ebullición

case 100:

Muestra una alerta cuando la temperatura alcanza el punto de ebullición.

---

Caso por defecto

case _:

El guion bajo representa cualquier otro valor no contemplado en los casos anteriores.

---

Evaluación con operador ternario

estado = "Estado: Estable" if 10 <= temp <= 30 else "Estado: Crítico"

El operador ternario determina si la temperatura se encuentra dentro del rango estable entre 10 y 30 grados.

---

Código fuente

# Ejercicio 3 Parcial 3

temperaturas = []

for i in range(5):

    while True:

        try:

            valor = int(input("Ingrese una temperatura: "))

            temperaturas.append(valor)

            break

        except ValueError:
            print("Error: debe ingresar un número entero")

for temp in temperaturas:

    match temp:

        case 0:
            print("Alerta: Punto de Congelación")

        case 100:
            print("Alerta: Punto de Ebullición")

        case _:

            estado = "Estado: Estable" if 10 <= temp <= 30 else "Estado: Crítico"

            print(estado)

#MaWhySha

---

Ejemplo de ejecución

Entrada

0
15
45
100
hola
25

Salida

Alerta: Punto de Congelación

Estado: Estable

Estado: Crítico

Alerta: Punto de Ebullición

Error: debe ingresar un número entero

Estado: Estable