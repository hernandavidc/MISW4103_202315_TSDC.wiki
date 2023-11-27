## Escenarios de Pruebas

### Estrategias pool de datos a-priori (30 escenarios)

1. Miembros
* Crear Member con nombre y email formato correcto 
* Crear Member con nombre en formato incorrecto y email en formato correcto 
* Crear Member con nombre en formato correcto y email en formato incorrecto 
* Crear Member con nombre y email en formato incorrecto 
* Crear Member con los campos vacíos
* Crear Member con nombre vacio y email en formato correcto 
* Crear Member con nombre en formato correcto y email vacio 
* Crear Member con una nota mayor a 500 caracteres 
* Editar Member con nombre y email en formato correcto
* Editar Member con nombre en formato incorrecto y email en formato correcto
* Editar Member con nombre en formato correcto y email en formato incorrecto
* Editar Member con nombre y email en formato incorrecto
* Editar Member con los campos vacíos
* Editar Member con una nota mayor a 500 caracteres
2. Tags
* Crear tag con todos los campos vacios
* Crear tag con nombre vacio y descripción en formato correcto
* Crear tag con nombre en formato correcto y descripción vacio
* Crear tag con nombre y color en formato correcto
* Crear tag con nombre en formato correcto y color en formato incorrecto
* Crear tag con nombre e imagen en formato correcto
* Crear tag con nombre en formato correcto e imagen en formato incorrecto
* Crear tag con descripción mayo a 500 caracteres
* Editar tag con todos los campos vacios
* Editar tag con nombre vacio y descripción en formato correcto
* Editar tag con nombre en formato correcto y descripción vacio
* Editar tag con nombre y color en formato correcto
* Editar tag con nombre en formato correcto y color en formato incorrecto
* Editar tag con nombre e imagen en formato correcto
* Editar tag con nombre en formato correcto e imagen en formato incorrecto
* Editar tag con descripción mayo a 500 caracteres

## Descripción de estrategias usadas
### Pool de datos a-priori:
En la estrategia a-priori, empleamos la herramienta Mockaroo para generar datos, los cuales fueron guardados en un archivo de datos en el repositorio del proyecto. Este archivo, compuesto por 100 registros con valores predefinidos, se encuentran en la carpeta de Kraken con la extensión .json y almacena las columnas relevantes para cada funcionalidad.

Para la generación de los casos de prueba se creó un script [index_apriori.js] en el cual se encuentra la lógica para extraer los datos de los archivos json y usar los datos en los feature generados.

La instrucción para generar los archivos de prueba es la siguiente 'node index_apriori.js', esta instrucción es necesaria antes de ejecutar las pruebas.

Cada feature se genera en la siguiente ruta:

kraken> features > apriori-{funcionalidad}.feature



