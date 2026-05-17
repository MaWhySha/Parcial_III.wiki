Objetivo

Desarrollar un sistema de auditoría de registros utilizando estructuras de repetición y sentencias de control de flujo para detectar registros corruptos y amenazas de seguridad.

---

Herramientas utilizadas

- for
- range()
- if
- continue
- break
- Operador %
- f-string

---

Funcionamiento del programa

El programa recorre una secuencia de registros desde el número 1 hasta el 50 utilizando un bucle for.

Durante el recorrido, el sistema identifica registros corruptos simulados mediante números múltiplos de 3. Cuando esto ocurre, se utiliza la sentencia continue para omitir el registro sin imprimir información.

Además, el programa implementa un protocolo de seguridad que detecta una amenaza cuando el número del registro es igual a 42. En ese caso, se utiliza break para detener inmediatamente todo el proceso.

Para cualquier otro registro válido, el sistema imprime un mensaje indicando que el registro está siendo procesado.

---

Explicación del código

Recorrido de registros

for num in range(1, 51):

La función range(1, 51) permite recorrer los números desde 1 hasta 50.

---

Detección de amenaza de seguridad

if num == 42:

El programa verifica si el registro actual corresponde al número 42.

---

Detención del sistema

break

La sentencia break finaliza inmediatamente el bucle cuando se detecta una amenaza de seguridad.

---

Identificación de registros corruptos

if num % 3 == 0:

El operador % permite verificar si un número es múltiplo de 3.

---

Omisión de registros

continue

La sentencia continue omite el registro corrupto y continúa con la siguiente iteración del bucle.

---

Procesamiento de registros válidos

print(f"Procesando registro ID: {num}")

Se utiliza un f-string para mostrar dinámicamente el identificador del registro procesado.

---

Código fuente

# Ejercicio 4 Parcial 3

for num in range(1, 51):

    if num == 42:
        print("Alerta de seguridad detectada")
        break

    if num % 3 == 0:
        continue

    print(f"Procesando registro ID: {num}")

#MaWhySha

---

Ejemplo de ejecución

Salida

Procesando registro ID: 1

Procesando registro ID: 2

Procesando registro ID: 4

Procesando registro ID: 5

Procesando registro ID: 7

...

Alerta de seguridad detectada