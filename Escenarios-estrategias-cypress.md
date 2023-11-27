### Estrategias generación aleatoria de datos con Faker (20 escenarios):
Se ha implementado una estrategia para la generación de datos aleatorios mediante el uso de la biblioteca Faker. Esta técnica se ha aplicado en diversos escenarios de prueba, detallados en los ítems subsiguientes. Específicamente, Faker se emplea con frecuencia para la creación de títulos y contenidos dinámicos, utilizando métodos como `lorem.sentence()` y `lorem.paragraphs(#)`.

* 1.1 Publicar un post vacio
* 1.2 Publicar un post y ver la entrada desde la vista de usuario final
* 1.3 Publicar un post programado y verlo en la lista de filtro
* 1.4 Intentar publicar el post pero en el formulario de publicar cancelar
* 2.1 Editar un post y ver el cambio en la vista de usuario final
* 2.2 Editar un post, dejarlo vacío e intentar guardarlo
* 2.3 Ingresar a editar un post, modificar algún campo pero no guardar (campo título)
* 3.1 Eliminar un post
* 3.2 Abortar eliminación de un post
* 5.1 Publicar una página vacía
* 5.2 Publicar una página y ver la entrada desde la vista de usuario final
* 5.3 Publicar una pagina programada y verla en la lista de filtro
* 5.4 Intentar publicar una pagina pero en el formulario de publicar cancelar
* 6.1 Editar un pages y ver el cambio en la vista de usuario final
* 6.2 Editar un pagina, dejarlo vacío e intentar guardarlo
* 6.3 Ingresar a editar un pagina, modificar algún campo pero no guardar
* 7.1 Eliminar una página
* 7.2 Abortar eliminación de una página
* 9.1 Se requiere crear un post con especificaciones SEO, se publica y desde la vista de usuario final debe tener la meta data
* 10.1 Se requiere crear un post con especificaciones SEO, se publica y desde la vista de usuario final debe tener la meta data

### Estrategias pool de datos a-priori (24 escenarios)
Para la estrategia de pool de datos a-priori, se implementó a través de dos enfoques distintos. Por un lado, se ha configurado un conjunto de variables de entorno esenciales, que incluyen `admin_url`, `admin_email`, `admin_password`, `contributor_email` y `contributor_password`. Estas variables son fundamentales para el acceso y la gestión de diferentes roles de usuario en el sistema. Por otro lado, se ha establecido un archivo de datos en la carpeta fixtures del proyecto. Este archivo, denominado data-pool-strategy.json, contiene una serie de datos predefinidos, como invalidUser, y metadatos exitosos para diferentes plataformas (`postURLInvalid`, `postURLValid`, `publishDate`, `publishDateHour`, `excerptField` y `tagField`). Esta combinación de variables de entorno y datos de prueba estructurados en un archivo de fixtures, permite una gestión eficaz y una implementación detallada de casos de prueba, mejorando significativamente la cobertura y la precisión de las pruebas automatizadas en diversos escenarios de uso.

[data-pool-strategy.json](https://github.com/hernandavidc/MISW4103_202315_TSDC/blob/main/cypress-5.71/cypress/fixtures/data-pool-strategy.json)
[Variables de entorno](https://github.com/hernandavidc/MISW4103_202315_TSDC/blob/main/cypress-5.71/cypress.config.js)

* 0.1 Login con user incorrecto
* 0.2 Login con campos vacíos
* 0.3 Login con contraseña incorrecta
* 0.4 Login exitoso
* 2.4 Ingresar a editar un post, modificar el campo post URL con un formato inválido y validar que corrija el formato
* 2.5 Ingresar a editar un post, modificar el campo post URL con un formato válido y validar que se mantenga el formato
* 2.6 Ingresar a editar un post, modificar el campo publish date con una fecha inválida
* 2.7 Ingresar a editar un post, modificar el campo publish date con una fecha con formato inválido
* 2.8 Ingresar a editar un post, modificar el campo publish date para ponerlo vacío
* 2.9 Ingresar a editar un post, modificar el campo de hora con formato inválido
* 2.10 Ingresar a editar un post, modificar el campo de hora dejándolo vacío
* 2.11 Ingresar a editar un post, modificar el campo de hora con un formato válido
* 2.12 Ingresar a editar un post, modificar el campo excerpt con un longitud superior a 300
* 2.13 Ingresar a editar un post, modificar el campo excerpt con un longitud inferior a 300 caracteres
* 2.14 Ingresar a editar un post, modificar el campo tag con una longitud superior a 190 caracteres
* 2.15 Ingresar a editar un post, modificar el campo tag con una longitud inferior a 190 caracteres
* 6.4 Ingresar a editar una página, modificar el campo publish date con una fecha inválida
* 6.5 Ingresar a editar una página, modificar el campo publish date con una fecha con formato inválido
* 6.6 Ingresar a editar una página, modificar el campo publish date para ponerlo vacío
* 6.7 Ingresar a editar una página, modificar el campo de hora con formato inválido
* 6.8 Ingresar a editar una página, modificar el campo de hora dejándolo vacío
* 6.9 Ingresar a editar una página, modificar el campo de hora con un formato válido
* 6.10 Ingresar a editar una página, modificar el campo excerpt con un longitud superior a 300
* 6.11 Ingresar a editar una página, modificar el campo excerpt con un longitud inferior a 300 caracteres

### Estrategias pool de datos pseudo-aleatorio (Mockaroo 20 escenarios)
Se ha desarrollado una estrategia de pool de datos pseudo-aleatorios, centrada en la utilización de servicios externos para la generación de datos. Esta estrategia implica la definición de variables de entorno que contienen URLs apuntando a APIs específicas de Mockaroo, las cuales están configuradas para generar datos según esquemas predefinidos para posts y páginas. En la fase de inicialización de cada prueba (beforeEach), se realiza una solicitud a estas APIs para obtener datos aleatorios, acordes a los esquemas establecidos. Los datos obtenidos son posteriormente almacenados y utilizados dentro de los escenarios de prueba, principalmente para completar formularios y simular interacciones de usuario con datos realistas. Esta metodología asegura una diversificación en los conjuntos de datos utilizados en las pruebas, potenciando la robustez y la eficacia de los procesos de validación automatizados.

[mockaroo_post_schema](https://my.api.mockaroo.com/post_data.json?key=aed2f580)
[mockaroo_page_schema](https://my.api.mockaroo.com/page.json?key=aed2f580)

* 9.2 Se requiere crear un post con especificaciones SEO de metadata para Google con extensión de titulo mayor al recomendado con mockaroo
* 9.3 Se requiere crear un post con especificaciones SEO de metadata para Google con extensión de descripción mayor al recomendado con mockaroo
* 9.4 Se requiere crear un post con especificaciones SEO de metada para Twitter ( X )
* 9.5 Se requiere crear un post con especificaciones SEO de metada para Facebook
* 9.6 Se requiere crear un post con especificaciones SEO, donde titulo de la meta data de google aplica para twitter
* 9.7 Se requiere crear un post con especificaciones SEO, donde la descripción de la meta data de google aplica para twitter
* 9.8 Se requiere crear un post con especificaciones SEO, donde titulo de la meta data de google aplica para facebook
* 9.9 Se requiere crear un post con especificaciones SEO, donde la descripción de la meta data de google aplica para twitter
* 9.10 Se requiere crear un post con especificaciones SEO, donde el titulo del post sea utilizado por defecto
* 9.11 Se requiere crear un post con especificaciones SEO, donde la descripción del post sea utilizado por defecto
* 10.2 Se requiere crear un page con especificaciones SEO de metadata para Google con extensión de titulo mayor al recomendado con mockaroo
* 10.3 Se requiere crear un page con especificaciones SEO de metadata para Google con extensión de descripción mayor al recomendado con mockaroo
* 10.4 Se requiere crear un page con especificaciones SEO de metada para Twitter ( X )
* 10.5 Se requiere crear un page con especificaciones SEO de metada para Facebook
* 10.6 Se requiere crear un page con especificaciones SEO, donde titulo de la meta data de google aplica para twitter
* 10.7 Se requiere crear un page con especificaciones SEO, donde la descripción de la meta data de google aplica para twitter
* 10.8 Se requiere crear un page con especificaciones SEO, donde titulo de la meta data de google aplica para facebook
* 10.9 Se requiere crear un page con especificaciones SEO, donde la descripción de la meta data de google aplica para twitter
* 10.10 Se requiere crear un page con especificaciones SEO, donde el titulo del post sea utilizado por defecto
* 10.11 Se requiere crear un page con especificaciones SEO, donde la descripción del post sea utilizado por defecto