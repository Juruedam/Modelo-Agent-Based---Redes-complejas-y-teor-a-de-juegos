# Modelado agent-based en redes complejas

Cooperación, deserción y emergencia de patrones colectivos sobre el dilema del
prisionero iterado · Universidad Nacional de Colombia (Ago 2024 – Feb 2025)

## El problema

¿Cómo afecta la **estructura de la red de interacciones** a la emergencia de
estrategias cooperativas en una población de agentes que juegan el dilema del
prisionero iterado? ¿Hay topologías que favorecen estabilidad, y hay umbrales
críticos donde el sistema colapsa hacia deserción total?

## Qué hice?

Construí un simulador agent-based desde cero en Python:

- **Topologías evaluadas:** redes de mundo pequeño (Watts-Strogatz) y libres de
  escala (modelo Barabási-Albert).
- **Escala:** hasta 56 nodos (un agente por nodo).
- **Espacio de estrategias:** 14 estrategias distintas que varían la lógica con la
  que cada agente decide cooperar o desertar.
- **Estadística:** 200 iteraciones (rondas) por simulación, repetidas 1,000 veces
  por configuración para garantizar estabilidad estadística → **≈200,000 partidas
  simuladas en total**.
- **Análisis:** barridos de parámetros sobre estructura de red y composición
  inicial de estrategias, y análisis de sensibilidad sobre las variables clave.

## Lo que extraje del análisis

- Caracterización de cómo la **topología de la red** modula la velocidad de
  adopción y la estabilidad de cada estrategia.
- Identificación de estrategias **resilientes** vs. **dominables** según el tipo
  de red.
- Features agregados (frecuencias de estrategia, varianza inter-corrida,
  transiciones) útiles como insumo para modelos predictivos de comportamiento
  colectivo.

## Por qué es relevante fuera de teoría de juegos?

Las técnicas son directamente transferibles a cualquier problema donde haya que
modelar **agentes heterogéneos que interactúan localmente y producen
comportamiento agregado emergente**: difusión de productos, adopción tecnológica,
contagio de información, dinámica de mercados energéticos con múltiples
generadores.

## Stack técnico

`Python` · `NetworkX` · `NumPy` · `pandas` · `Matplotlib` · `Jupyter` ·
simulación agent-based · análisis de sensibilidad

## Contenido del repositorio

Notebooks de simulación, análisis de barridos de parámetros y visualizaciones de
resultados.
