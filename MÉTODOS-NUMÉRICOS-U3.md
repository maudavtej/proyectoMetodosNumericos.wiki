# UNIDAD 3: SOLUCIÓN DE SISTEMAS DE ECUACIONES LINEALES
## Método de Eliminación de Gauss

Método directo para resolver sistemas de ecuaciones lineales. Transforma la matriz aumentada en una matriz triangular superior mediante operaciones elementales de fila (intercambio, multiplicación y suma de filas). Una vez triangulada, se resuelve por sustitución hacia atrás. Proporciona la solución exacta (salvo errores de redondeo).

## Interfaz Eliminación de Gauss

1.El programa mostrará por defecto el máximo de ecuaciones que puede resolver. Con las flechas de navegación ("<" y ">") podrá cambiar el tamaño del sistema de ecuaciones.

<img width="786" height="582" alt="Captura de pantalla 2026-11-19 a la(s) 5 02 27 pm" src="https://github.com/user-attachments/assets/75c3ffb6-1b0e-4d30-a611-44dda69f0be8" />
<img width="695" height="429" alt="Captura de pantalla 2026-11-19 a la(s) 5 05 10 pm" src="https://github.com/user-attachments/assets/d84c0d3a-cc87-4481-9389-851b1ac7a742" />

2.Ingrese el sistema de ecuaciones que desea resolver y oprima el botón de "Calcular". El programa le mostrará la aproximación de las soluciones o bien la solución exacta.

<img width="743" height="566" alt="Captura de pantalla 2026-11-19 a la(s) 5 07 33 pm" src="https://github.com/user-attachments/assets/c099f43e-2fc7-40a0-8805-0df653aa7a11" />




## Método de Gauss-Seidel

Método iterativo para sistemas lineales. Despeja cada variable y calcula nuevas aproximaciones usando inmediatamente los valores recién calculados dentro de la misma iteración. Requiere que la matriz sea estrictamente diagonal dominante para garantizar convergencia. Converge más rápido que Jacobi.

## Interfaz Gauss-Seidel

1.Seleccione un ejemplo a resolver y con el botón "Seleccionar", el programa le mostrará la solución.

<img width="873" height="279" alt="Captura de pantalla 2026-11-19 a la(s) 5 10 20 pm" src="https://github.com/user-attachments/assets/141250b4-241d-4bad-b1ff-fcb2744faa72" />

<img width="857" height="558" alt="Captura de pantalla 2026-11-19 a la(s) 5 13 39 pm" src="https://github.com/user-attachments/assets/8d3ee0c1-9b21-4049-98c0-504d8818c1b4" />

## NOTA: Si desea revisar otro ejemplo, oprima el botón "Borrar" y repita el proceso.

##  Método de Jacobi

Método iterativo para sistemas lineales. A diferencia de Gauss-Seidel, usa exclusivamente los valores de la iteración anterior para calcular todas las nuevas aproximaciones (no actualiza en el momento). También requiere matriz estrictamente diagonal dominante. Es más simple de paralelizar pero converge más lento que Gauss-Seidel.

## Interfaz Jacobi

1.El método de Jacobi funciona de manera similar al método de Gauss-Seidel. Se selecciona un ejemplo y se usa el botón "Calcular" para obtener el resultado.

<img width="867" height="569" alt="Captura de pantalla 2026-11-19 a la(s) 5 18 21 pm" src="https://github.com/user-attachments/assets/c2af5143-952d-45de-8cc8-029376e9c74d" />

