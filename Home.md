# Aena Info Vuelos - Proyecto de Web Scraping
## Tipología y ciclo de vida de los datos. Máster en Ciencia de Datos de la UOC

***

# Componentes del equipo de desarrollo:
* Helmut Enöckl Cabacas (InnocenceAllen)
* Armando Benavides Esteva (mandygh)
* Mario Gómez Martínez (magomar)

# Instalación y ejecución
El proyecto ha sido desarrollado íntegramente utilizando Python 3.6. Antes de proceder a la instalación se recomienda crear y activar un entorno virtual dentro de la carpeta del proyecto. Una vez activado podemos proceder a la instalación.
En primer lugar deberíamos instalar las dependencias, indicadas en el archivo **requirements.txt**, para lo cual se puede utilizar el siguiente comando: 

`pip install -r requirements.txt`

A continuación podemos instalar el módulo, para lo cual, dentro de la carpeta del proyecto, ejecutaremos: 
`pip install .` o alternativamente `python setup.py install`

Una vez instalado nuestro módulo, podemos ejecutarlo con el comando `python info_vuelos/aena_scraper.py`

El programa anterior empezará a realizar el scraping de la Web de AENA con unos parámetros predeterminados. Si queremos especificar dichos parámetros, podemos hacerlo pasándolos como argumentos al intérprete de órdenes. En concreto, podemos especificar dos argumentos: el periodo de captura de datos, expresado en horas, y la frecuencia de captura, expresada en minutos. El comando `python info_vuelos/aena_scraper.py -h` nos ofrecerá ayuda sobre las opciones disponibles. 

Como ejemplo de ejecución, si queremos capturar datos durante 12 horas con una frecuencia de actualización de 60 minutos, deberíamos ejecutar el siguiente comando

`python info_vuelos/aena_scraper.py -p 12 -f 60`

# Archivos del proyecto
AENA Info Vuelos es una aplicación desarrollada en Python para hacer _scraping_ en la Web de AENA y obtener información sobre los vuelos de todos los aeropuertos españoles. Consta de un módulo (en la carpeta **info_vuelos**) con 4 archivos de código fuente:
* **constants.py**: contiene una colección de constantes utilizadas por el resto de archivos
* **util.py**: contiene algunas funciones de utilidad
* **domain_model.py**: contiene las clases que describen el modelo del dominio (aeropuerto, vuelo, etc.) 
* **aena_scraper.py**: fichero con el código main encargada de lanzar la ejecución de la aplicación y una serie de funciones encargadas de realizar las tareas de _scraping_.

Además el proyecto incluye las siguientes carpetas y archivos
* **README.md** describe el proyecto centrándose en los datos capturados, su utilidad o la licencia bajo la cual se distribuyen
* **LICENSE** contiene la licencia bajo la cual se distribuye el código (MIT)
* **requirements.txt** enumera las dependencias del proyecto
* **setup.py** archivo de configuración utilizado para la instalación del módulo de python
* **infovuelos_sample.csv** colección de datos de ejemplo
* Carpeta **html_samples**: incluye el código html de algunas páginas obtenidas de la Web de AENA para ayudarnos a entender la estructura de dichas páginas, lo cual ha sido esencial para escribir el código de nuestro scraper
* Carpeta **images**: contiene imágenes utilizas en el README

# Metodología

Nuestro sistema obtiene los datos realizando búsquedas de hasta 3 niveles de profundidad. En el primer nivel obtenemos el diccionario de aeropuertos que vamos a explorar y los utilizaremos para poder acceder al siguiente nivel de profundidad. Para ello, realizaremos una búsqueda en "departures" o "arrivals"  con cada uno de los aeropuertos obtenidos. En este nivel obtenemos los vuelos que tendrá el aeropuerto explorado en los próximos días, para evitar tomar vuelos duplicados solo añadiremos el primero código identificativo del grupo, ya que algunas compañías aéreas comercializan el mismo vuelo.

Para completar mas las datos de los vuelos, accederemos a la información detallada que tienen  accediendo a los links contenidos en el identificador de vuelo, e iremos generando por cada vuelo una fila con los datos siguientes:

> flightNumber; plane; departure_date; departure_time; departure_airport; departure_terminal; departure_status; departure_weather;departure_counter; departure_door; arrivals_date; arrivals_time; arrivals_airport; arrivals_terminal; arrivals_status; arrivals_weather; arrivals_room; arrivals_belt; timestamp 


# Puntos de vista

Durante el proyecto realizamos dos puntos de vistas: utilizando únicamente las tags para extraer la información o bien utilizando además reglas regulares. Los resultados fueron similares, pero en cuestión de rendimiento era mejor únicamente utilizando la versión sin reglas regulares, ya que esta ultima además de tardar mas en generar el diccionario extraía información "duplicada", extraía el mismo vuelo para cada compañía que lo gestionaba, cuando no era necesario. 