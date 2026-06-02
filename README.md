# Árbol Binario de Búsqueda (BST) en Java

## Descripción del proyecto

Este proyecto consiste en la implementación manual de un Árbol Binario de Búsqueda (BST - Binary Search Tree) utilizando Java, sin hacer uso de librerías como `java.util`.

El objetivo principal es aplicar conceptos fundamentales de:

- Recursividad
- Estructuras enlazadas
- Árboles binarios
- Recorridos DFS y BFS
- Manipulación de nodos
- Validación y análisis de estructuras BST

El proyecto fue desarrollado como parte de una tarea académica orientada al análisis y manipulación de árboles binarios de búsqueda.

---

# Tecnologías utilizadas

- Java
- Maven
- Programación Orientada a Objetos (POO)

---

# Estructura del proyecto

```text
src/
 └── main/
     └── java/
         └── umg/
             └── edu/
                 └── progra/
                     └── arboles/
                         ├── Nodo.java
                         ├── ArbolBinarioBusqueda.java
                         └── Principal.java
```

---

# Funcionalidades base implementadas

El proyecto incluye las siguientes funcionalidades principales del BST:

- Inserción de nodos
- Eliminación de nodos
- Búsqueda de valores
- Recorrido InOrden
- Recorrido PreOrden
- Recorrido PostOrden
- Recorrido por niveles (BFS manual)
- Impresión visual del árbol
- Obtención de altura
- Obtención de tamaño
- Obtención de valor mínimo y máximo
- Conteo de hojas

---

# Ejercicios obligatorios implementados

## 1. contarNodos()

Devuelve la cantidad total de nodos del árbol utilizando recursividad, sin usar el atributo `tamanio`.

### Lógica utilizada

Se realiza un recorrido recursivo sumando:

```text
1 + nodos izquierda + nodos derecha
```

---

## 2. esBalanceado()

Verifica si el árbol está balanceado.

Un árbol se considera balanceado cuando la diferencia entre las alturas de los subárboles izquierdo y derecho no supera 1 en cada nodo.

### Lógica utilizada

- Calcular altura izquierda
- Calcular altura derecha
- Verificar diferencia absoluta
- Validar recursivamente ambos subárboles

---

## 3. esBSTValido()

Verifica si el árbol cumple correctamente las propiedades de un Árbol Binario de Búsqueda.

### Propiedades verificadas

- Todo nodo izquierdo debe ser menor
- Todo nodo derecho debe ser mayor

### Lógica utilizada

Se utilizan límites mínimos y máximos recursivos para validar cada nodo.

---

## 4. ancestroComunMasBajo()

Encuentra el Ancestro Común Más Bajo (LCA) entre dos nodos del árbol.

### Lógica utilizada

- Si ambos valores son menores → recorrer izquierda
- Si ambos valores son mayores → recorrer derecha
- Si se separan → el nodo actual es el ancestro común

---

## 5. invertir()

Invierte el árbol convirtiéndolo en su versión espejo.

### Lógica utilizada

Se intercambian recursivamente los hijos izquierdos y derechos de cada nodo.

---

# Ejercicios extra implementados

## E1. kEsimoMenor(int k)

Obtiene el k-ésimo valor más pequeño del árbol utilizando recorrido InOrden.

### Ejemplo

```text
1er menor: 10
3er menor: 30
5to menor: 50
```

---

## E2. imprimirRangoOrdenado(int min, int max)

Imprime todos los valores dentro de un rango dado.

### Características

- Recorre únicamente ramas necesarias
- Aprovecha la propiedad BST para optimizar

### Ejemplo

```text
Valores entre 25 y 65:
30 40 50 60
```

---

## E3. diametro()

Calcula el diámetro del árbol.

### Definición

El diámetro corresponde al camino más largo entre dos nodos cualesquiera del árbol.

### Resultado obtenido

```text
Diametro del arbol: 5
```

---

## E4. Construcción del BST usando args

Permite construir el árbol recibiendo valores desde consola.

### Ejemplo de ejecución

```bash
mvn exec:java -Dexec.mainClass="umg.edu.progra.arboles.Principal" -Dexec.args="50 30 70 20 40 60 80 10"
```

---

# Ejemplo de salida del programa

```text
===== Arbol Binario de Busqueda =====

Tamanio: 8
Altura: 3
Minimo: 10
Maximo: 80
Hojas: 4

InOrden:
10 20 30 40 50 60 70 80

El arbol esta balanceado? true

El arbol es un BST valido? true

Ancestro comun mas bajo entre 10 y 40: 30

Diametro del arbol: 5
```

---

# Cómo ejecutar el proyecto

## Compilar

```bash
mvn compile
```

## Ejecutar

```bash
mvn exec:java -Dexec.mainClass="umg.edu.progra.arboles.Principal"
```

## Ejecutar usando argumentos por consola

```bash
mvn exec:java -Dexec.mainClass="umg.edu.progra.arboles.Principal" -Dexec.args="50 30 70 20 40 60 80 10"
```
