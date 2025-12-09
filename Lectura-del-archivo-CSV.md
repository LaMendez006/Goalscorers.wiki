# results.csv
Es el archivo que contiene los datos de los partidos el cual se corresponde con este formato:
``
fecha, equipo_local, equipo_visitante, puntuacion_local, puntuacion_visitante, torneo, ciudad, pais, neutral
1872-11-30, Scotland, England, 0, 0, Friendly, Glasgow, Scotland, FALSE
``
Este debe colocarse en la ruta \GoalScorers\src\main\resources para poder ser cargado

# GestorArchivos
Es una clase con un metodo estatico que se encarga de:

* abrir el archivo CSV
* leer cada línea
* convertirla en un objeto Partido
* crear objetos de tipo Seleccion

Y una vez termina, guarda la lista de partidos y selecciones en un objeto DatosCargados el cual retorna

 