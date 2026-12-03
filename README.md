<div align="center">

# Optimización de Centros de Distribución

**Trabajo Práctico Obligatorio — Programación III**

Determinación del subconjunto óptimo de centros de distribución a construir para minimizar el costo anual total de logística, transporte y operación.

</div>

---

## Descripción del problema

Dado un conjunto de **clientes** con su volumen anual de producción, un conjunto de **centros de distribución candidatos** (con costo unitario en puerto y costo fijo anual) y una red de **rutas bidireccionales** con costos de transporte, el objetivo es decidir:

1. **Qué centros de distribución construir** para cubrir toda la demanda.
2. **A qué centro asignar cada cliente** para minimizar el gasto total anual.

### Modelo de costos

Para cada subconjunto de centros seleccionados $S$, el costo total anual se calcula como:

$$\text{Costo Total}(S) = \sum_{c \in S} \text{CostoFijoAnual}(c) + \sum_{i \in \text{Clientes}} \min_{c \in S} \Big( \big(d(i, c) + \text{CostoPuerto}(c)\big) \cdot \text{Volumen}(i) \Big)$$

Donde $d(i, c)$ es el costo del camino mínimo en el grafo desde el cliente $i$ hasta el centro de distribución $c$.

---

## Algoritmos utilizados

| Etapa | Algoritmo | Propósito |
| :--- | :--- | :--- |
| **Caminos mínimos** | **Dijkstra** (`PriorityQueue`) | Calcula la ruta de menor costo desde cada cliente hacia los centros de distribución en el grafo ponderado no dirigido. |
| **Búsqueda de solución** | **Backtracking** | Explora las combinaciones posibles de centros candidatos para encontrar la instancia `SolucionMinima` de menor costo anual y su asignación óptima de clientes. |

---

## Estructura del repositorio

```text
Progra3_TPO/
├── app/
│   ├── Main.java                             # Punto de entrada del programa
│   ├── OptimizadorCentrosDistribucion.java   # Carga de grafo, Dijkstra y backtracking
│   ├── CentroDistribucion.java               # Modelo de centro candidato
│   ├── Cliente.java                          # Modelo de cliente y volumen de producción
│   ├── Ruta.java                             # Arista del grafo con costo unitario
│   ├── SolucionMinima.java                   # Resultado óptimo (centros y costo total)
│   └── nina/                                 # Implementación alternativa (paquete nina)
├── clientesYCentros.txt                      # Dataset de clientes (0–49) y centros (50–57)
├── rutas.txt                                 # Conexiones y costos entre nodos
└── README.md
```

---

## Formato de los datos de entrada

- **`clientesYCentros.txt`**:
  - **Clientes** (2 columnas): `id,volumenProduccion`
  - **Centros candidatos** (3 columnas): `id,costoUnitarioPuerto,costoFijoAnual`
- **`rutas.txt`**:
  - **Aristas** (3 columnas): `origen,destino,costo`

---

## Cómo ejecutarlo

Asegurate de tener instalado el **JDK de Java** y ejecutá los siguientes comandos desde la raíz del repositorio (donde se encuentran `clientesYCentros.txt` y `rutas.txt`):

```bash
# Compilar las clases principales
javac app/*.java

# Ejecutar el optimizador
java -cp app Main
```

### Salida esperada

El programa imprime en consola:
- El grafo de conexiones cargado.
- La asignación óptima de cada cliente a su centro de distribución.
- La lista de **centros a construir** y el **costo total anual** mínimo encontrado.

---
