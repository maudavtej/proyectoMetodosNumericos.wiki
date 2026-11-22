# UNIDAD 5: CÁLCULO DE VALORES Y VECTORES PROPIOS

## Método de la Potencia

Método iterativo para encontrar el valor propio dominante (el de mayor valor absoluto) de una matriz y su vector propio asociado. Consiste en multiplicar repetidamente la matriz por un vector inicial y normalizar el resultado en cada iteración. Útil para matrices grandes donde no se quieren calcular todos los valores propios.

## Interfaz Potencia

1. El programa mostrará la siguiente interfaz, donde el usuario podrá colocar el tamaño de la matriz y proponer un vector inicial

<img width="903" height="576" alt="Captura de pantalla 2026-11-19 a la(s) 7 57 01 pm" src="https://github.com/user-attachments/assets/c1440647-2b02-4704-a4b2-639e71ca9eec" />

2. Con el botón "Calcular" el programa mostrará la solución aproximada y el número de iteraciones utilizadas. 

<img width="811" height="583" alt="Captura de pantalla 2026-11-19 a la(s) 7 58 33 pm" src="https://github.com/user-attachments/assets/e1a654fc-4bc2-4248-803e-94e095455126" />

## Método de la Potencia Inversa

Variante del método de la potencia que encuentra el valor propio de menor magnitud (el más cercano a cero). En lugar de multiplicar por A, resuelve el sistema A·y^(k+1) = x^k en cada iteración (equivalente a multiplicar por A^-1 sin calcular la inversa explícitamente). Requiere que la matriz sea invertible.

## Interfaz Potencia Inversa

1. Este método tiene la misma interfaz que el método de la potencia

<img width="655" height="572" alt="Captura de pantalla 2026-11-19 a la(s) 8 01 57 pm" src="https://github.com/user-attachments/assets/62c23889-c739-4021-acca-d3ff32da085c" />

