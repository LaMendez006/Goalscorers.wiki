# Proceso
* El usuario carga un archivo CSV que contiene una lista de partidos.
* El sistema lee el archivo usando la clase GestorArchivos.
* La información se convierte en objetos Java:
* Cada fila del CSV se convierte en un objeto Partido.
* Cada nombre de equipo se convierte en un objeto Seleccion.
* Toda esta información se almacena en un objeto DatosCargados.
* La clase Analizador procesa estos datos para calcular las estadisticas.

# Estadisticas
El sistema permite obtener:
* Partidos ganados
* Partidos empatados
* Partidos perdidos
* Goles marcados
* Búsqueda de selecciones por nombre
***
Se puede consultar cualquier seleccion que esté guardada en el CSV.
***
