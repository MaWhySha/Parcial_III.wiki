Objetivo

Desarrollar un sistema de transformación de nombres utilizando listas, slicing y estructuras repetitivas anidadas para cumplir con una simulación de privacidad de datos.

---

Herramientas utilizadas

- input()
- split()
- Slicing
- for
- for anidado
- end="."

---

Funcionamiento del programa

El programa solicita al usuario ingresar su nombre completo.

Posteriormente, la cadena de texto es dividida en una lista utilizando el método split().

Luego, se utiliza slicing con paso negativo para invertir el orden de las palabras, permitiendo que el apellido aparezca antes que el nombre.

Finalmente, el programa implementa un for anidado para recorrer cada palabra y posteriormente cada letra de manera individual, mostrando las letras separadas por puntos para generar un formato visual más estructurado.

---

Explicación del código

Solicitud del nombre

nombre = input("Ingrese su nombre completo: ")

El programa solicita al usuario ingresar su nombre y apellido.

---

Conversión de texto a lista

lista = nombre.split()

El método split() divide el texto utilizando los espacios como separadores y almacena cada palabra dentro de una lista.

Ejemplo:

Juan Sorto

Resultado:

["Juan", "Sorto"]

---

Inversión de la lista

invertido = lista[::-1]

El slicing con paso negativo permite invertir el orden de los elementos de la lista.

Resultado:

["Sorto", "Juan"]

---

Primer bucle for

for palabra in invertido:

El primer bucle recorre cada palabra de la lista invertida.

---

Segundo bucle for

for letra in palabra:

El segundo bucle recorre cada letra de la palabra actual.

---

Formato con puntos

print(letra, end=".")

La propiedad end="." evita el salto de línea y agrega un punto después de cada letra.

---

Salto de línea

print()

Permite separar visualmente cada palabra procesada.

---

Código fuente

# Ejercicio 5 Parcial 3

nombre = input("Ingrese su nombre completo: ")

lista = nombre.split()

invertido = lista[::-1]

for palabra in invertido:

    for letra in palabra:

        print(letra, end=".")

    print()

#MaWhySha

---

Ejemplo de ejecución

Entrada

Juan Sorto

Salida

S.o.r.t.o.

J.u.a.n.