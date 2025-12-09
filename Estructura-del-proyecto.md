El proyecto está organizado en paquetes para mantener un código limpio, facil de leer y facil de mantener.
A continuación se muestra la estructura del repositorio:
```
GoalScorers:
│   .gitignore
│   nbactions.xml
│   pom.xml
│   README.md
│
└───src
    ├───main
    │   ├───java
    │   │   └───com
    │   │       └───goalscorers
    │   │           ├───logica
    │   │           │       .gitkeep
    │   │           │       Analizador.java
    │   │           │       DatosCargados.java
    │   │           │
    │   │           ├───modelos
    │   │           │       .gitkeep
    │   │           │       Partido.java
    │   │           │       ResultadoPartido.java
    │   │           │       Seleccion.java
    │   │           │
    │   │           ├───ui
    │   │           │       .gitkeep
    │   │           │
    │   │           └───util
    │   │                   .gitkeep
    │   │                   GestorArchivos.java
    │   │                   Main.java
    │   │
    │   └───resources
    │           application.properties
    │           data.sql
    │           results.csv
    │
    └───test
        └───java
```
## com.goalscorers.modelos — Modelos del sistema
Este paquete contiene las clases que representan cosas que existen en el mundo real del futbol como el partido y las selecciones

Incluye:
* Partido: representa un partido, con equipos, goles, fecha, etc.
* Seleccion: representa a cada equipo nacional.
* ResultadoPartido: indica si ganó el local, el visitante o si hubo empate.

## com.goalscorers.logica — Lógica
Este paquete tiene las clases que procesan la información, hacen los cálculos y el análisis.

Incluye:
* Analizador: calcula victorias, empates, derrotas, goles, etc.
* DatosCargados: almacena todos los partidos y selecciones cargados desde el CSV.

## com.goalscorers.util — Utilidades y herramientas
Este paquete contiene herramientas de apoyo.

Incluye:
* GestorArchivos: se encarga de leer el archivo CSV y convertir los datos en objetos Java.
* Main: punto de entrada a la aplicación.

## resources — Datos y archivos del sistema

Contiene archivos que usa el programa, que en este momento solo tiene:
* results.csv: datos de ejemplo para probar el programa.