# Simulación de una misión a Marte

## Descripción

Proyecto de astrofísica computacional orientado al modelamiento y simulación de un viaje interplanetario de ida y regreso entre la Tierra y Marte mediante una órbita de transferencia de Hohmann.

## Objetivos

- Calcular las velocidades orbitales de la Tierra y Marte.
- Estimar las velocidades de escape y los cambios de velocidad de la nave.
- Determinar los tiempos de viaje y las ventanas de lanzamiento.
- Simular y visualizar la trayectoria orbital de la nave.
- Aplicar métodos de interpolación para determinar posiciones durante el viaje.

## Fundamentos físicos

- Ley de gravitación universal.
- Leyes de Kepler.
- Conservación de la energía.
- Conservación del momento angular.
- Esferas de influencia gravitacional.
- Transferencia orbital de Hohmann.

## Herramientas computacionales

- Python
- NumPy
- SciPy
- SymPy
- Astropy
- Matplotlib
- Pandas
- Celluloid
- Jupyter Notebook

## Resultados

El modelo estima un tiempo de transferencia de aproximadamente 259 días entre la Tierra y Marte. También incluye una simulación animada de la trayectoria orbital y un análisis mediante interpolación con 
splines cúbicos.

## Animación de la misión

![Trayectoria Tierra-Marte](mision_marte.gif)

## Limitaciones del modelo

Se consideran órbitas planetarias circulares y se desprecia la influencia gravitacional de los planetas durante la transferencia heliocéntrica. Los resultados constituyen una aproximación académica y no una planificación operativa de una misión espacial real.

## Autor

**Joan Mauricio Yanza Ruiz**

Estudiante de Astronomía — Universidad de Antioquia, Colombia.

Proyecto desarrollado en el curso de Métodos Computacionales.
