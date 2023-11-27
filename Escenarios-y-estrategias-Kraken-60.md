## Escenarios de Pruebas

### Estrategias pool de datos a-priori y aleatorios (30 escenarios)

1. Miembros
* Crear un Member datos correctos
* Crear un Member con name incorrecto
* Crear un Member con email incorrecto
* Crear un Member con data incorrecta
* Crear Member con los campos vacíos
* Crear un Member con solo nombre null
* Crear un Member con solo email null
* Crear Member con una nota mayor a 500 caracteres 
* Crear un Member con formatos correctos y editar con formatos correctos
* Crear un Member con formatos correctos y editar con nombre en formato incorrecto
* Crear un Member con formatos correctos y editar con email en formato incorrecto
* Crear un Member con formatos correctos y editar con formato incorrecto
* Crear un Member con formatos correctos y editar con formato naughty
* Crear un Member con formatos correctos y editar con formato incorrecto
* Crear un Member con data Naughty
* Crear un Member con name Naughty

2. Tags
* Crear nuevo tag con data vacia
* Crear nuevo tag con data en formato correcto
* Crear nuevo tag con name vacio
* Crear nuevo tag con data en description vacio
* Crear nuevo tag con color con formato incorrecto
* Crear nuevo tag con descripcion mayor a 500 caracteres
* Editar tag con datos correctos
* Editar tag con color en formato incorrecto
* Editar tag con todos los campos vacios
* Editar tag con description mayor a 500 caracteres
* Editar tag con nombre vacio
* Crear nuevo tag data naughty
* Crear nuevo tag con nombre naughtyr
* Crear nuevo tag con nombre naughty
* Editar tag con descripción mayor a 500 caracteres

## Descripción de estrategias usadas
### Pool de datos a-priori:
En la estrategia a-priori, empleamos la herramienta Mockaroo para generar datos, los cuales fueron guardados en un archivo de datos en el repositorio del proyecto. Este archivo, compuesto por 100 registros con valores predefinidos, se encuentran en la carpeta de Kraken con la extensión .json y almacena las columnas relevantes para cada funcionalidad.

Para la generación de los casos de prueba se creó un script [index_apriori.js] en el cual se encuentra la lógica para extraer los datos de los archivos json y usar los datos en los feature generados.

La instrucción para generar los archivos de prueba es la siguiente 'node index_apriori.js', esta instrucción es necesaria antes de ejecutar las pruebas.

Cada feature se genera en la siguiente ruta:

kraken> features > apriori-{funcionalidad}.feature



