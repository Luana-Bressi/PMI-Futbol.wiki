
# ¿Qué hay que hacer?
 Un programa para organizar y administrar la asociación de fútbol 5.

# En el modelo
- Fecha (no está especificada en el pdf, pero sirve)
- Persona
- Jugadoras (hija de persona)
- Árbitros (hija de persona)

# En el controlador
 ##  Controlador-Jugadoras
  ### Este controlador tendrá acceso a la lista de jugadoras y al hashmap de equipos. 
* 	 Cargar a la lista una jugadora
* 	 Eliminar de la lista una jugadora
* 	 Modificar informacion de una jugadora
* 	 Devolver cant. de jugadoras en un equipo
* 	 Devolver jugadoras que superen una cierta cant. de goles
* 	 Devolver jugadora con más expulsiones
* 	 Devolver cant. de jugadoras por posición.

##  Controlador-Árbitros
  ### Este controlador tendrá acceso a la lista de árbitros.
* 	 Cargar a la lista un árbitro
* 	 Eliminar de la lista un árbitro
* 	 Modificar informacion de un arbitro
* 	 Filtrar árbitros por internacional o no.

# En la vista
 ### Se me ocurrió hacer 3 pantallas (principales)
* 	 La primera que sea la bienvenida. Tendrá detalles de la asociación y a su vez 2 botones que digan respectivamente Jugadoras y Árbitros. Esto le permitirá al usuario elegir entre ambos campos.
* 	 En caso de elegir Jugadoras, en esta pantalla estarán todas las opciones referidas a las jugadoras, la misma usará el controlador-Jugadoras.
* 	 En caso de elegir Árbitros, en esta pantalla estarán todas las opciones referidas a las Árbitros, la misma usará el controlador-Árbitros.

## En la vista (mi interpretación del modelo de uli) 
 ### Hizo el como se verian la muestra de datos
* 	 Un panel para mostrar los equipos.
* 	 Un panel que muestre la información de una jugadora en particular.
* 	 Un panel para la búsqueda.

# Guardado de datos
*  Debe ser automático. Tanto al salir como al entrar en el programa.
*  En el hashmap de equipos, cargar 5 jugadoras para cada uno.

# Manejo de errores
 ####  Es un tema que todavía no se del todo bien, pero
 ###  Mostrar mensajes claros para 
* Comunicar el error
* Como se resuelve
* Verificar que la lista de jugadoras no se pase de 70 o que no sea menos de 50 (por equipo)


# En el main
*  Lista de jugadoras
*  Lista de árbitros (es dinámica, un ArrayList)
*  Hashmap para los equipos (ya tienen los nombres cargados)

# Abreviaturas
* Btt = boton
* Lbl = label (Etiqueta)