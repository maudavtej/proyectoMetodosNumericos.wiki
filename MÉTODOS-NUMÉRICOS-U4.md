# UNIDAD 4: FACTORIZACIÓN LU

## Método de Doolittle

Es un método de factorización LU donde la matriz A = LU, con L triangular inferior con unos en la diagonal y U triangular superior. Se resuelve primero Lv = b (sustitución hacia adelante) y luego Ux = v (sustitución hacia atrás). Útil para resolver múltiples sistemas con la misma matriz A.

## Interfaz Doolittle

1. El programa muestra pantalla siguiente, donde se puede ingresar el sistema de ecuaciones.

<img width="874" height="570" alt="Captura de pantalla 2026-11-19 a la(s) 7 30 27 pm" src="https://github.com/user-attachments/assets/a375aba3-1f42-4a84-831b-751d8049a084" />

2. Con las teclas de navegación (< >), el usuario puede reducir el tamaño de la matriz (máximo 5x5)

<img width="602" height="432" alt="Captura de pantalla 2026-11-19 a la(s) 7 32 06 pm" src="https://github.com/user-attachments/assets/57664af3-8fd7-4f09-adda-8c0289457652" />

3. Con la tecla "Calcular", el usuario obtendrá la solución del sistema y tendrá la opción de ver las matríces LU a través del botón "Mostrar LU".

<img width="823" height="556" alt="Captura de pantalla 2026-11-19 a la(s) 7 33 56 pm" src="https://github.com/user-attachments/assets/157fac1b-4d12-4bb5-a90f-d73023e14237" />

<img width="579" height="516" alt="Captura de pantalla 2026-11-19 a la(s) 7 35 32 pm" src="https://github.com/user-attachments/assets/4bb849ba-58e5-4594-9227-ff338c880127" />


## Método de Crout
Es otra variante de factorización LU donde A = LU, pero ahora U es triangular superior con unos en la diagonal (a diferencia de Doolittle, donde los unos están en L). El procedimiento de resolución es idéntico: Lv = b y luego Ux = v.

## Interfaz Crout

1. Al igual que en Doolittle, el programa mostrará la siguiente interfaz para ingresar el sistema de ecuaciones y sigue la misma dinámica.

<img width="824" height="520" alt="Captura de pantalla 2026-11-19 a la(s) 7 37 52 pm" src="https://github.com/user-attachments/assets/ecf94d3b-42cc-43f6-8c7f-31eedb7fc271" />


<img width="813" height="595" alt="Captura de pantalla 2026-11-19 a la(s) 7 39 12 pm" src="https://github.com/user-attachments/assets/87531d19-2374-4f32-9513-3809df14eab6" />


<img width="543" height="559" alt="Captura de pantalla 2026-11-19 a la(s) 7 39 48 pm" src="https://github.com/user-attachments/assets/26e144e8-1aef-4d78-b28f-3c42d395a20f" />


