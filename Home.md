# Aena Info Vuelos - Proyecto de Web Scraping
## Tipología y ciclo de vida de los datos. Máster en Ciencia de Datos de la UOC

***

# Componentes del equipo de desarrollo:
* Helmut Enöckl Cabacas (InnocenceAllen)
* Armando Benavides Esteva (mandygh)
* Mario Gómez Martínez (magomar)

# Instalación
El proyecto ha sido desarrollado íntegramente utilizando Python 3.6. 
Para su instalación es necesario instalar las siguientes siguientes dependencias:

`pip install requests`

`pip install beautifulsoup4`

# Archivos del proyecto
AENA Info Vuelos es una aplicación desarrollada en Python para hacer _scraping_ en la Web de AENA y obtener información sobre los vuelos de todos los aeropuertos españoles. Consta de un módulo (en la carpeta **info_vuelos**) con 4 archivos de código fuente:
* **constants.py**: contiene una colección de constantes utilizadas por el resto de archivos
* **util.py**: contiene algunas funciones de utilidad
* **domain_model.py**: contiene las clases que describen el modelo del dominio (aeropuerto, vuelo, etc.) 
* **scraper.py**: fichero con el código main encargada de lanzar la ejecución de la aplicación y una serie de funciones encargadas de realizar las tareas de _scraping_.
Además el proyecto incluye las siguientes carpetas y archivos
* **Readme.md** describe el proyecto centrándose en los datos capturados, su utilidad o la licencia bajo la cual se distribuyen
* **requirements.txt** enumera las dependencias del proyecto
* **sample_data.csv** colección de datos de ejemplo
* Carpeta **resources** incluye el código html de algunas páginas obtenidas de la Web de AENA para ayudarnos a entender la estructura de dichas páginas, lo cual ha sido esencial para escribir el código de nuestro scraper
* Carpeta **resources/images** algunas imágenes utilizas para describir nuestro proyecto en el Readme.md

# Metodología

Nuestro sistema obtiene los datos realizando búsquedas de hasta 3 niveles de profundidad. En el primer nivel obtenemos el diccionario de aeropuertos que vamos a explorar y los utilizaremos para poder acceder al siguiente nivel de profundidad. Para ello, realizaremos una búsqueda en "departures" o "arrivals"  con cada uno de los aeropuertos obtenidos. En este nivel obtenemos los vuelos que tendrá el aeropuerto explorado en los próximos días, para evitar tomar vuelos duplicados solo añadiremos el primero código identificativo del grupo, ya que algunas compañías aéreas comercializan el mismo vuelo.

Para completar mas las datos de los vuelos, accederemos a la información detallada que tienen  accediendo a los links contenidos en el identificador de vuelo, e iremos generando por cada vuelo una fila con los datos siguientes:

> flightNumber; plane; departure_date; departure_time; departure_airport; departure_terminal; departure_status; departure_weather;departure_counter; departure_door; arrivals_date; arrivals_time; arrivals_airport; arrivals_terminal; arrivals_status; arrivals_weather; arrivals_room; arrivals_belt; timestam 


# Puntos de vista

Durante el proyecto realizamos dos puntos de vistas. utilizando únicamente las tags para extraer la información o bien utilizando además reglas regulares. Los resultados fueron similares, pero en cuestión de rendimiento era mejor únicamente utilizando la versión sin reglas regulares, ya que esta ultima además de tardar mas en generar el diccionario extraía información "duplicada", extraía el mismo vuelo para cada compañía que lo gestionaba, cuando no era necesario. 