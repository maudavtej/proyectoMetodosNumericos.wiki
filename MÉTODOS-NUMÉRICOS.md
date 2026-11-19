# **UNIDAD 1**

# Método de bisección:
Método para encontrar raíces de funciones basado en el teorema del valor intermedio. Requiere un intervalo inicial [a,b] donde f(a)·f(b) < 0. En cada iteración divide el intervalo a la mitad (xr = (a+b)/2) y selecciona el subintervalo donde ocurre el cambio de signo. Converge lentamente pero de forma segura.

## INTERFAZ
1. Seleccione el ejemplo que desee y oprima "Seleccionar"
<img width="899" height="575" alt="Captura de pantalla 2026-11-19 a la(s) 4 10 34 pm" src="https://github.com/user-attachments/assets/742baaf8-c0a5-40d8-8671-12af405e8218" />

2.Deberá ingresar dos valores iniciales (Ojo, debe existir un cambio de signo al evaluar la función en esos valores). Con el botón "calcular", el programa le mostrará la solución del ejercicio

<img width="872" height="580" alt="Captura de pantalla 2026-11-19 a la(s) 4 27 10 pm" src="https://github.com/user-attachments/assets/f022f28c-5249-41c2-989d-8be6fc113eab" />

## NOTA: Si desea elegir otro ejercicio, oprima el botón "Borrar" y repita el proceso


##  Método de Newton

Método para aproximar raíces usando la recta tangente a la curva. Requiere un valor inicial cercano a la raíz y la derivada de la función. Fórmula iterativa: Xn+1 = Xn - f(Xn)/f'(Xn). Convergencia rápida (cuadrática) pero puede divergir si el valor inicial es malo o f'(Xn) ≈ 0.

## INTERFAZ
1.Al igual que en el método de bisección, se utiliza un botón "Seleccionar" para elegir el ejemplo deseado
<img width="877" height="317" alt="Captura de pantalla 2026-11-19 a la(s) 4 54 53 pm" src="https://github.com/user-attachments/assets/67a8f2a7-0f81-4e0a-9e08-7bca7a0a9eb8" />


2.Deberá proponer un valor inicial. Con el botón "Calcular" el programa le mostrará la solución

<img width="878" height="655" alt="Captura de pantalla 2026-11-19 a la(s) 4 54 13 pm" src="https://github.com/user-attachments/assets/49bb5026-44bb-4a6d-bb60-5612aa44b257" />


## NOTA: Si desea elegir otro ejemplo, oprima el botón "Borrar"y repita el proceso

## Método de la Secante

Similar a Newton, pero no requiere calcular la derivada. Usa dos aproximaciones iniciales X0 y X1 para construir una recta secante y estimar la pendiente. Fórmula: Xn+1 = Xn - f(Xn)·(Xn - Xn-1)/(f(Xn) - f(Xn-1)). Convergencia superlineal, más lento que Newton pero sin necesidad de derivadas.

## INTERFAZ

1.Seleccione un ejemplo a resolver.

<img width="861" height="286" alt="Captura de pantalla 2026-11-19 a la(s) 4 59 12 pm" src="https://github.com/user-attachments/assets/9573340d-c6d2-45a3-b9a4-e6eae746c142" />

2.Deberá proponer los valores iniciales

<img width="863" height="557" alt="Captura de pantalla 2026-11-19 a la(s) 5 00 41 pm" src="https://github.com/user-attachments/assets/cebba15c-f03f-4aa1-a001-c42e7baa5e72" />

## Método de Eliminación de Gauss

Método directo para resolver sistemas de ecuaciones lineales. Transforma la matriz aumentada en una matriz triangular superior mediante operaciones elementales de fila (intercambio, multiplicación y suma de filas). Una vez triangulada, se resuelve por sustitución hacia atrás. Proporciona la solución exacta (salvo errores de redondeo).

## INTERFAZ

1.El programa mostrará por defecto el máximo de ecuaciones que puede resolver. Con las flechas de navegación ("<" y ">") podrá cambiar el tamaño del sistema de ecuaciones.

<img width="786" height="582" alt="Captura de pantalla 2026-11-19 a la(s) 5 02 27 pm" src="https://github.com/user-attachments/assets/75c3ffb6-1b0e-4d30-a611-44dda69f0be8" />
<img width="695" height="429" alt="Captura de pantalla 2026-11-19 a la(s) 5 05 10 pm" src="https://github.com/user-attachments/assets/d84c0d3a-cc87-4481-9389-851b1ac7a742" />

2.Ingrese el sistema de ecuaciones que desea resolver y oprima el botón de "Calcular". El programa le mostrará la aproximación de las soluciones o bien la solución exacta.

<img width="743" height="566" alt="Captura de pantalla 2026-11-19 a la(s) 5 07 33 pm" src="https://github.com/user-attachments/assets/c099f43e-2fc7-40a0-8805-0df653aa7a11" />


