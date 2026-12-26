# Práctica de grafos: laberintos con Dijkstra

Programa en Java que genera laberintos aleatorios y encuentra el camino más corto entre la entrada y la salida con el algoritmo de **Dijkstra**.

## En qué se basa

1. [`Laberinto`](practica.laberinto/src/main/java/com/practica/laberinto/base/controller/dataStruct/graphs/Laberinto/Laberinto.java) parte de una cuadrícula llena de paredes y abre pasillos desde una celda aleatoria, como en el algoritmo de Prim.
2. Las celdas transitables se convierten en los vértices de un [grafo no dirigido etiquetado](practica.laberinto/src/main/java/com/practica/laberinto/base/controller/dataStruct/graphs/UndirectedLabelGraph.java), y las celdas vecinas quedan unidas por aristas.
3. [`Dijkstra`](practica.laberinto/src/main/java/com/practica/laberinto/base/controller/dataStruct/graphs/Laberinto/Dijkstra.java) calcula las distancias desde la entrada y el camino se reconstruye hacia atrás desde la salida.
4. [`VisualizadorLaberinto`](practica.laberinto/src/main/java/com/practica/laberinto/base/controller/dataStruct/graphs/Laberinto/VisualizadorLaberinto.java) dibuja el resultado en una ventana.

Los grafos usan una [lista enlazada](practica.laberinto/src/main/java/com/practica/laberinto/base/controller/dataStruct/list/LinkedList.java) propia en lugar de las colecciones de Java.

| Símbolo | Significado |
|---|---|
| `S` | Entrada |
| `E` | Salida |
| `*` | Camino más corto |
| `1` | Pasillo |
| `0` | Pared |

## Ejecución

Necesitas un JDK 17 o superior. El laberinto no depende de la aplicación web, así que se puede compilar por separado:

```bash
git clone https://github.com/Aree17/PracticaGrafos.git
cd PracticaGrafos/practica.laberinto/src/main/java
javac -encoding UTF-8 -d ../../../target/laberinto com/practica/laberinto/base/controller/dataStruct/graphs/Laberinto/*.java
```

Para abrir la ventana, que pide entre 30 y 100 filas y columnas:

```bash
java -cp ../../../target/laberinto com.practica.laberinto.base.controller.dataStruct.graphs.Laberinto.VisualizadorLaberinto
```

Para ver en la consola un laberinto de 20 × 20:

```bash
java -cp ../../../target/laberinto com.practica.laberinto.base.controller.dataStruct.graphs.Laberinto.Laberinto
```

El resto de `practica.laberinto` es la plantilla de Spring Boot y Vaadin con la que se creó el proyecto.

## Participantes

- Arelys Ajila
- Carlos Granda
