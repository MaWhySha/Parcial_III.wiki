Objetivo

Desarrollar un sistema de cobro seguro utilizando estructuras de repetición, manejo de excepciones y la clase Decimal para garantizar precisión en operaciones monetarias.

---

Herramientas utilizadas

- while
- try-except
- Decimal
- InvalidOperation
- f-string
- input()

---

Funcionamiento del programa

El programa solicita al usuario ingresar precios de productos de manera indefinida.

Cada monto ingresado es procesado utilizando la clase Decimal para evitar errores de precisión asociados al uso de float en operaciones financieras.

El sistema implementa un bloque try-except para detectar entradas inválidas como texto o caracteres no numéricos, evitando que el programa finalice inesperadamente.

El programa continúa solicitando precios hasta que el usuario ingresa el valor 0, momento en el cual se detiene el bucle y se muestra el total acumulado.

---

Explicación del código

Importación de módulos

from decimal import Decimal, InvalidOperation

Se importan las herramientas necesarias para trabajar con números decimales precisos y manejar errores de conversión.

---

Inicialización del acumulador

total = Decimal("0")

Se crea una variable acumuladora utilizando Decimal para almacenar el total de forma precisa.

---

Bucle principal

while True:

El bucle permite solicitar montos indefinidamente hasta que el usuario decida finalizar el programa.

---

Manejo de errores

try:

Se intenta convertir el dato ingresado a Decimal.

---

Captura de excepciones

except InvalidOperation:

Si el usuario ingresa texto o caracteres inválidos, el programa muestra un mensaje de error sin detener la ejecución.

---

Condición de salida

if monto == 0:
    break

Cuando el usuario ingresa 0, el programa finaliza el bucle principal.

---

Acumulación de montos

total += monto

Cada monto válido es sumado al total acumulado.

---

Impresión del resultado final

print(f"Total acumulado: {total}")

Se utiliza un f-string para mostrar el resultado final de forma dinámica.

---

Código fuente

# Ejercicio 2 Parcial 3

from decimal import Decimal, InvalidOperation

total = Decimal("0")

while True:

    try:

        monto = Decimal(input("Ingrese el precio del producto. Pulse 0 para salir: "))

        if monto == 0:
            break

        total += monto

    except InvalidOperation:
        print("Error: debe ingresar un número válido")

print(f"Total acumulado: {total}")

#MaWhySha

---

Ejemplo de ejecución

Entrada

25.50
10
hola
7.25
0

Salida

Error: debe ingresar un número válido

Total acumulado: 42.75