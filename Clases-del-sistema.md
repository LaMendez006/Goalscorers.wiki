# Seleccion
Representa una selección nacional.
Solo contiene:
* un nombre
* métodos getter/setter
* metodo toString()

# Partido
Representa un partido de fútbol, con campos como:

* equipo local (Seleccion)
* equipo visitante (Seleccion)
* goles de cada equipo
* país, ciudad, torneo, fecha
* si fue jugado en terreno neutral
* método obtenerGanador()

Además determina automáticamente si fue un partido neutral comparando el país con el nombre de la selección local

# Enum ResultadoPartido
Representa el resultado de un partido:

* LOCAL
* VISITANTE
* EMPATE

Se usa para la logica al calcular las estadisticas

# DatosCargados
Almacena:

* lista de partidos cargados desde el CSV
* lista de selecciones detectadas
* un método para buscar una selección por su nombre

Sirve como contenedor de los datos