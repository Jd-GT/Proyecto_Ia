# Problema del Laberinto - Búsqueda Informada

Resolución del problema del laberinto mediante algoritmos de búsqueda informada. Un robot navega una cuadrícula desde una posición inicial (`S`) hasta la salida (`E`), evitando paredes (`#`).

**Algoritmos implementados:**
- **A\*** — `f(n) = g(n) + h(n)` — óptimo y completo
- **Greedy Best-First Search** — `f(n) = h(n)` — rápido pero no óptimo

**Heurísticas:**
- Distancia Manhattan
- Distancia Euclidiana

## Cómo ejecutar

**Requisitos:** Python 3.x con `matplotlib`, `numpy` y `Pillow`.

```bash
pip install matplotlib numpy Pillow
```

Abrir `Maze_problem.ipynb` en Jupyter Notebook, JupyterLab o VS Code y ejecutar todas las celdas secuencialmente.

## Resultados

### Laberinto original (6x8)

| Algoritmo | Heurística | Nodos explorados | Longitud del camino |
|---|---|---|---|
| A* | Manhattan | 13 | 9 |
| A* | Euclidiana | 13 | 9 |
| Greedy | Manhattan | 11 | 9 |
| Greedy | Euclidiana | 11 | 9 |

### Laberinto grande (10x12)

| Algoritmo | Heurística | Nodos explorados | Longitud del camino |
|---|---|---|---|
| A* | Manhattan | 30 | 16 |
| A* | Euclidiana | 30 | 16 |
| Greedy | Manhattan | 21 | 16 |
| Greedy | Euclidiana | 21 | 16 |

El notebook incluye visualizaciones animadas (GIFs) que muestran la exploración y solución de cada algoritmo.
