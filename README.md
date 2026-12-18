# Optimización: modelos exactos y heurísticas

Material de la clase invitada de optimización del Magíster en Ingeniería Industrial. Son cuatro notebooks de Python que parten desde las nociones básicas y llegan a las heurísticas, usando como hilo conductor problemas de gestión penitenciaria: raciones, turnos de guardias, cámaras de vigilancia y reasignación de reclusos.

Cada notebook empieza con la descripción completa del problema que trata: contexto, qué hay que decidir, reglas, criterio y supuestos. Se entregan ya ejecutados, con todas sus salidas y gráficos, y cada uno termina con ejercicios y sus soluciones.

| Notebook | Contenido | Abrir |
|---|---|---|
| [Periodo 0 · Nociones básicas y primeros modelos](Periodo_0_Nociones_basicas_y_primeros_modelos.ipynb) | Vocabulario, del enunciado al modelo, y tres casos: raciones (programación lineal), guardias a puestos (asignación) y cámaras (cobertura). Los mismos casos se resuelven también en Python puro, sin librerías | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/radix1001/optimizacion-modelos-exactos-y-heuristicas/blob/main/Periodo_0_Nociones_basicas_y_primeros_modelos.ipynb) |
| [Periodo 1 · Modelar y resolver de forma exacta](Periodo_1_Modelar_y_resolver_de_forma_exacta.ipynb) | Partes de un modelo, branch and bound, cota y gap, y el modelo de reasignación penitenciaria | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/radix1001/optimizacion-modelos-exactos-y-heuristicas/blob/main/Periodo_1_Modelar_y_resolver_de_forma_exacta.ipynb) |
| [Periodo 2 · Tamaño, formulación y límites](Periodo_2_Tamano_formulacion_y_limites.ipynb) | Crecimiento combinatorio, experimento con instancias más grandes y reducción del modelo de turnos de guardias | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/radix1001/optimizacion-modelos-exactos-y-heuristicas/blob/main/Periodo_2_Tamano_formulacion_y_limites.ipynb) |
| [Periodo 3 · Heurísticas y búsqueda tabú](Periodo_3_Heuristicas_y_busqueda_tabu.ipynb) | Heurística golosa, búsqueda local, búsqueda tabú y comparación con el solver | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/radix1001/optimizacion-modelos-exactos-y-heuristicas/blob/main/Periodo_3_Heuristicas_y_busqueda_tabu.ipynb) |

Cada periodo dura entre 100 y 120 minutos. Conviene seguirlos en orden.

## Cómo ejecutarlos

En Google Colab basta con abrirlos con los botones de la tabla: la primera celda de cada notebook instala OR-Tools si hace falta.

En un computador propio (Python 3.10 a 3.13):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook
```

Algunos resultados de los Periodos 1 a 3 dependen del tiempo que el solver alcanza a trabajar, por lo que pueden variar un poco entre computadores. El texto de los notebooks indica dónde ocurre.
