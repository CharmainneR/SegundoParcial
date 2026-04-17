# Examen Parcial - Estructuras de Datos

## Información del Estudiante
- **Nombre:** Karen Charmainne Rodas Equité
- **Carné:** 202504327
- **Curso:** Estructuras de Datos
- **Catedrático:** Ing. Brandon Chitay

---

## Descripción del Proyecto

Una **Lista Doblemente Enlazada Circular** es una estructura de datos en la que cada nodo contiene tres campos: un dato entero, una referencia al nodo anterior y una referencia al nodo siguiente. A diferencia de una lista doblemente enlazada convencional, en la versión circular el último nodo apunta de regreso al primer nodo (a través de `siguiente`) y el primer nodo apunta al último nodo (a través de `anterior`), formando un ciclo cerrado.

Este proyecto implementa dicha estructura en Java con las siguientes operaciones:
- Insertar al inicio
- Insertar al final
- Eliminar al inicio
- Eliminar al final
- Buscar un elemento
- Imprimir/recorrer la lista
- Menú interactivo

---

## Video Explicativo

[https://drive.google.com/file/d/1tlBaehp6-zsFCBsCYJ3Pq23zj4Bq2pz2/view?usp=sharing]

---

## Instrucciones de Compilación y Ejecución

```bash
javac Nodo.java ListaDobleCircular.java Main.java
java Main
```

---

## Resultados

[Microsoft Windows [Versión 10.0.26200.8117]
(c) Microsoft Corporation. Todos los derechos reservados.

C:\Users\Karen>cd C:\ListaCircular

C:\ListaCircular>javac Nodo.java ListaDobleCircular.java Main.java

C:\ListaCircular>java Main
========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 1
Ingrese el dato a insertar al inicio: 10
Elemento 10 insertado al inicio.
Lista: 10 <-> (circular -> 10)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 1
Ingrese el dato a insertar al inicio: 20
Elemento 20 insertado al inicio.
Lista: 20 <-> 10 <-> (circular -> 20)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 1
Ingrese el dato a insertar al inicio: 30
Elemento 30 insertado al inicio.
Lista: 30 <-> 20 <-> 10 <-> (circular -> 30)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 2
Ingrese el dato a insertar al final: 40
Elemento 40 insertado al final.
Lista: 30 <-> 20 <-> 10 <-> 40 <-> (circular -> 30)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 2
Ingrese el dato a insertar al final: 50
Elemento 50 insertado al final.
Lista: 30 <-> 20 <-> 10 <-> 40 <-> 50 <-> (circular -> 30)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 6
Lista: 30 <-> 20 <-> 10 <-> 40 <-> 50 <-> (circular -> 30)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 5
Ingrese el elemento a buscar: 40
Resultado: Encontrado

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 5
Ingrese el elemento a buscar: 33
Resultado: No encontrado

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 3
Elemento eliminado al inicio.
Lista: 20 <-> 10 <-> 40 <-> 50 <-> (circular -> 20)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 10
Opción no válida. Intente de nuevo.

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 6
Lista: 20 <-> 10 <-> 40 <-> 50 <-> (circular -> 20)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 4
Elemento eliminado al final.
Lista: 20 <-> 10 <-> 40 <-> (circular -> 20)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 40
Opción no válida. Intente de nuevo.

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 6
Lista: 20 <-> 10 <-> 40 <-> (circular -> 20)

========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción:]

Ejemplo de ejecución esperada:
```
========================================
   LISTA DOBLEMENTE ENLAZADA CIRCULAR
========================================
1. Insertar al inicio
2. Insertar al final
3. Eliminar al inicio
4. Eliminar al final
5. Buscar elemento
6. Imprimir lista
7. Salir
========================================
Seleccione una opción: 1
Ingrese el dato a insertar al inicio: 10
Elemento 10 insertado al inicio.
Lista: 10 <-> (circular -> 10)

Seleccione una opción: 2
Ingrese el dato a insertar al final: 20
Elemento 20 insertado al final.
Lista: 10 <-> 20 <-> (circular -> 10)

Seleccione una opción: 5
Ingrese el elemento a buscar: 10
Resultado: Encontrado
```

---

## Estructura del Proyecto

| Archivo | Descripción |
|---------|-------------|
| Nodo.java | Clase del nodo con campos: dato, anterior, siguiente |
| ListaDobleCircular.java | Clase principal con todas las operaciones de la lista |
| Main.java | Menú interactivo para probar las operaciones |
| README.md | Documentación del proyecto |
