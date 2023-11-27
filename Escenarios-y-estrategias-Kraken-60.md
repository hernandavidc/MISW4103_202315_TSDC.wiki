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

Durante la ejecución de las pruebas con la estrategia a-priori, el procedimiento implica cargar directamente este archivo en el script de prueba. Dentro del código, se recorren los valores fijos precargados para construir y ejecutar la aplicación con esos datos específicos. Dado que el archivo contiene 1000 registros, se selecciona un índice de valor constante aleatorio para cada prueba funcional. Este índice determina qué conjunto de datos se utiliza en la construcción de cada escenario de prueba.
