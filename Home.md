Bienvenido a la wiki del proyecto AENA_Info_Vuelos !

# Miembros del equipo:
* Helmut ...
* Armando ...
* Mario Gómez Martínez (magomar)

# Estructura del proyecto
AENA Info Vuelos es una aplicación desarrollada en Python para hacer _scraping_ en la Web de AENA y obtener información sobre los vuelos de todos los aeropuertos españoles. Consta de un módulo (**info_vuelos**) con 4 archivos de código fuente:
* **constants.py**: contiene una colección de constantes utilizadas por el resto de archivos
* **util.py**: contiene algunas funciones de utilidad
* **domain_model.py**: contiene las clases que describen el modelo del dominio (aeropuerto, vuelo, etc.) 
* **scraper.py**: fichero con el código main encargada de lanzar la ejecución de la aplicación y una serie de funciones encargadas de realizar las tareas de _scraping_.
