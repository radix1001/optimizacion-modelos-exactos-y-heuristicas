# Optimización · Periodo 0: nociones básicas y primeros modelos

Material de la clase invitada de optimización del Magíster en Ingeniería Industrial. Es el punto de partida del curso: vocabulario, cómo pasar de un enunciado a un modelo y tres casos introductorios resueltos en Python.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/radix1001/optimizacion-periodo-0/blob/main/Periodo_0_Nociones_basicas_y_primeros_modelos.ipynb)

## Contenido

| Bloque | Tema |
|---|---|
| 1. Nociones básicas | Qué es un problema de optimización, vocabulario, tipos de variables, linealidad |
| 2. Del enunciado al modelo | Plantilla de 5 pasos: conjuntos, parámetros, variables, objetivo y restricciones |
| 3. Caso 1 · Raciones diarias | Programación lineal con variables continuas, holgura y precio sombra |
| 4. Caso 2 · Guardias a puestos | Problema de asignación con variables binarias |
| 5. Caso 3 · Cámaras de vigilancia | Problema de cobertura (*set covering*) |
| 6. Patrones y ejercicios | Restricciones lógicas típicas y 5 ejercicios con solución |

El notebook se entrega ya ejecutado, con todas sus salidas y gráficos.

## Cómo ejecutarlo

En Google Colab basta con abrirlo con el botón de arriba: la primera celda instala OR-Tools si hace falta.

En un computador propio (Python 3.10 a 3.13):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook Periodo_0_Nociones_basicas_y_primeros_modelos.ipynb
```
