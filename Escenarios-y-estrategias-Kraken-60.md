## Escenarios de Pruebas

### Estrategias pool de datos a-priori y aleatorios (30 escenarios en cada estrategia de datos)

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

### Pool de datos aleatorios:
En el contexto de la estrategia de pruebas de escenario aleatorio, se aprovecha la herramienta Faker para la generación de datos aleatorios, abarcando desde nombres y palabras hasta oraciones completas que simulan descripciones realistas.

Cuando se implementa la estrategia de pruebas de full aleatorio, el proceso implica generar un nombre aleatorio inicial que sirve como dato principal para la funcionalidad en cuestión. Los datos subsiguientes se generan dentro del mismo script de pruebas, lo que significa que cada dato se produce y utiliza en el mismo instante durante la ejecución de la prueba.

En términos de conclusión, se puede afirmar que las tres estrategias de pruebas son igualmente valiosas. La diferencia clave radica en que, al utilizar datos fijos, se tiene una mayor seguridad contra posibles fallas debido a los datos. Esto se debe a que en la generación de datos aleatorios, existe el riesgo de cargar un valor que coincida con un término reservado por la aplicación, lo que podría ocasionar un error.

Realizar pruebas de funcionalidades con cada una de estas estrategias proporciona la oportunidad de comprender sus beneficios individuales y evaluar su valor añadido en diversos escenarios de prueba. Este enfoque integral permite una evaluación más completa de la robustez y confiabilidad de las funcionalidades bajo diferentes condiciones de prueba.

Para la generación de datos aleatorios, se utilizó la librería Faker pero en este caso la librería se encuentra en la herramienta Kraken.

Para los casos de prueba se crearon los archivos .feature para cada escenario de prueba y como parámetro se pasó la cadena correspondiente al campo generado aleatoriamente.
