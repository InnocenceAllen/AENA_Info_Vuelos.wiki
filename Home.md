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