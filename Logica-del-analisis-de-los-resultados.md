# Analizador

Es una clase con metodos estaticos que reciben:

* los datos cargados
* una selección específica

Y devuelven estos calculos:

* obtenerVictorias(...)
* obtenerEmpates(...)
* obtenerDerrotas(...)
* obtenerGolesAFavor(...)

La logica funciona recorriendo cada partido y verificando si la selección aparece como local o visitante, a partir de eso, se verifica el ganador del partido y se compara con la seleccion para obtener los resultados