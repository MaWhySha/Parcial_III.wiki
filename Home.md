Bienvenido a la documentación del Parcial III de Programación

Ejercicio 1 - Clasificación de Paquetes

Objetivo

Desarrollar un sistema de clasificación de paquetes para una empresa de envíos utilizando validación de datos, slicing y operador ternario en Python.

---

Herramientas utilizadas

- input()
- if
- Validación de datos
- Slicing
- Operador ternario
- f-string

---

Funcionamiento del programa

El programa solicita al usuario un código de rastreo con el siguiente formato:

AÑO-CATEGORIA-PAIS

Ejemplo:

2024-TECNOLOGIA-SV

Posteriormente, el sistema realiza una validación para verificar que la entrada no esté vacía.

Si la información ingresada es válida, se utiliza slicing para extraer la categoría del paquete desde la cadena de texto.

Además, mediante un operador ternario, el programa determina si el paquete pertenece a una ruta local o internacional dependiendo de las siglas del país ingresado.

---

Explicación del código

Solicitud de datos

codigo = input("Ingrese el código en formato AÑO-CATEGORIA-PAIS: ")

Se solicita al usuario ingresar el código de rastreo.

---

Validación de seguridad

if codigo and codigo != "":

La condición verifica que la entrada no esté vacía antes de procesarla.

---

Extracción de categoría con slicing

categoria = codigo[5:-3]

Se utiliza slicing para extraer únicamente la categoría del código ingresado.

Ejemplo:

2024-TECNOLOGIA-SV

Resultado:

TECNOLOGIA

---

Evaluación de ruta con operador ternario

ruta = "Ruta Local" if codigo[-2:] == "SV" else "Ruta Internacional"

El operador ternario permite evaluar si las siglas del país corresponden a "SV".

Si el código termina en "SV":
Ruta Local

En cualquier otro caso:
Ruta Internacional

---

Código fuente

# Ejercicio 1 Parcial 3

codigo = input("Ingrese el código en formato AÑO-CATEGORIA-PAIS: ")

if codigo and codigo != "":

    categoria = codigo[5:-3]

    print(f"Categoría: {categoria}")

    ruta = "Ruta Local" if codigo[-2:] == "SV" else "Ruta Internacional"

    print(ruta)

else:
    print("Error: entrada inválida")

#MaWhySha

---

Ejemplo de ejecución

Entrada

2024-TECNOLOGIA-SV

Salida

Categoría: TECNOLOGIA

Ruta Local