# Matoneador de matrices

# Propósito

Hacer operaciones basicas de matrices como:
1. Suma de matrices
2. Resta de matrices
3. Multiplicación por un escalar
4. Cálculo de determinante de matriz 2x2

# Metas y Objetivos

* Dar a los estudiantes de la UCB una app que funcione sin internet y que haga calculos primitivos entre matrices
* Facil acceso y descarga
* Codigo libre a modificaciones y mejoras

# Configuración

* No requiere de ninguna configuracion adicional.

# Forma de funcionamiento

Por medio de arrays bidimensionales logramos iterar y calcular la operaciones basicas de matrices como la suma, resta, o la multiplicacion por un escalar. Iterando primero las filas y despues las columnas

```
for (int i = 0; i < filas; i++){
        for(int j = 0; j < columnas; j++){
            cout << "Elemento " << "[" << i + 1 << "]" << "[" << j + 1 << "]:";
            cin >> matriz[i][j];
        }
     }  cout << "\n";
```

# Distribución del programa

El programa esta dividido en funciones primarias para su una mejor organización del codigo y entendimiento del mismo.

```
void suma();
void resta();
void multiplicacion_escalar();
void determinante2x2();
```
# Nomenclatura de programacion aplicada
* Snake_case