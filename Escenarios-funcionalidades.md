# 1 Creación de Post 
_Pasos generales ( Given ):_
* Diligenciar formulario de inicio de sesión en Ghost CMS con variables de entorno.
* Iniciar sesión en Ghost CMS.
* Navegar a la sección de posts.

## 1.1 Publicar un post vacio

_When (Acción):_

* Generar un título de post aleatorio con Faker
* Escribirlo en el campo del título
* Borrarlo el titulo (lo que significa que el post quedará vacío).

_Then (Validación):_

* Verificar que el botón de publicar ('.gh-publish-trigger') no existe, lo que implica que no se puede publicar un post vacío.

## 1.2 Publicar un post y ver la entrada desde la vista de usuario final

_When:_

* Generar un post con título generado aleatoriamente.
* Generar un post con contenido generado aleatoriamente.
* Definir una URL personalizada para el post agregnado: '-blog-test'.
* Hacer clic en publicar.
* Completar el proceso de datos para la publicación, haciendo clic en el boton de 'continuar'.
* Completar la confirmación de la publicación.
* Hacer clic en el marcador del post para abrirlo en una nueva ventana (se elimina el atributo 'target' para manejarlo en la misma pestaña).

_Then:_

* Verificar que el título del post en la nueva ventana coincide con el título generado.
* Verificar que la URL incluya el fragmento '-blog-test'.

## 1.3 Publicar un post programado y verlo en la lista de filtro

_When:_

* Generar un post con título generado aleatoriamente.
* Generar un post con contenido generado aleatoriamente.
* Definir una URL personalizada para el post agregnado: '-blog-test'.
* Hacer clic en publicar.
* En el modal seleccionar que sera programado (Pondra por defecto que se publicara en 10 minutos).
* Completar el proceso de datos para la publicación, haciendo clic en el boton de 'continuar'.
* Completar la confirmación de la publicación.
* Regresar a la lista de posts.

_Then:_

* Verificar que el primer post en la lista tenga el título generado.
* Verificar que el estado del primer post en la lista sea 'Scheduled'.

## 1.4 Intentar publicar el post pero en el formulario de confirmación cancelar y no deberia publicarse

_When:_

* Generar un post con título generado aleatoriamente.
* Generar un post con contenido generado aleatoriamente.
* Hacer clic en publicar.
* Completar el proceso de datos para la publicación, haciendo clic en el boton de 'continuar'.
* Regresar a la lista de posts.

_Then:_

* Verificar que el primer post en la lista tenga el título generado.
* Verificar que el estado del primer post en la lista sea 'Draft'.

# 2 Editar Posts
_Pasos generales ( Given ):_
* Diligenciar formulario de inicio de sesión en Ghost CMS con variables de entorno.
* Iniciar sesión en Ghost CMS con usuario y contraseña correctos.
* Navegar a la sección de posts.
* Crear un post con título y descripción
* Volver al listado de posts

## 2.1 Editar un post y ver el cambio en la vista de usuario final
_When:_
* Seleccionar el primer post del listado de posts
* Editar título de post
* Guardar el post
* Volver al listado de post

_Then:_
* Verificar que el post que se selecciono, tenga el título cambiado según el ingresado.

## 2.2 Editar un post, dejarlo vacio e intentar guardarlo
_When:_
* Seleccionar el primer post del listado de posts
* Modificar el título del post para que esté vacío
* Guardar el post
* Volver a la página donde se encuentra el listado de posts

_Then:_
* Verificar que el título del post editado no esté vacío


## 2.3 Ingresar a editar un post, modificar algún campo pero no guardar, salir, volver a entrar y deberia estar la versión original
_When:_
* Seleccionar el primer post del listado de posts
* Modificar el título del post seleccionado
* No guardar el post con el título ingresado
* Volver al listado de posts

_Then:_
* Verificar que el post seleccionado para editar no debe tener el nuevo título debido a que no se oprimió el botón actualizar.


# 3 Eliminar Posts

_Pasos generales ( Given ):_

* Diligenciar formulario de inicio de sesión en Ghost CMS con variables de entorno.
* Iniciar sesión en Ghost CMS.
* Navegar a la sección de Posts.

## 3.1 Entrar a la lista de posts, entrar a un detalle y eliminar

_When:_

* Generar un título aleatorio para el posts usando Faker y lo escribe en el campo de título.
* Generar un contenido aleatorio para el posts.
* Abre el menú de configuración de el posts.
* Selecciona la opción para eliminar el posts.
* Confirma la eliminación de el posts.

_Then:_

* Verificar que el posts con el título generado no exista más en la lista de posts, asegurándose de que se haya eliminado correctamente.

## 3.2 Entrar a la lista de posts, entrar a un detalle, eliminar y abortar la eliminación

_When:_

* Generar un título aleatorio para el posts usando Faker y lo escribe en el campo de título.
* Generar un contenido aleatorio para el posts.
* Abre el menú de configuración de el posts.
* Selecciona la opción para eliminar el posts.
* En el diálogo de confirmación, selecciona "Cancelar" para abortar la eliminación de el posts.
* Regresa a la lista principal de el posts.

_Then:_

* Verificar que el posts con el título generado todavía exista en la lista de posts, confirmando que la acción de eliminar fue abortada correctamente y  el posts no fue eliminado.

# 4 Filtrar por Post

_Pasos generales ( Given ):_
* Diligenciar formulario de inicio de sesión en Ghost CMS con variables de entorno.
* Iniciar sesión en Ghost CMS.
* Navegar a la sección de posts.

## 4.1 Entrar a la lista de post y aplicar los filtros disponibles 

_When:_

* Identificar el menú de los filtros

_Then:_

* Deberia tener 5 opciones de filtros

_When:_

* Filtra por autor

_Then:_

* Todos los items presentes deberian tener el autor por el cual se filtro

_When:_

* Filtra por type y busca los 'published'

_Then:_

* Todos los items presentes deberian tener el status como 'published'

# 5 Creación de “Pages”

_Pasos generales ( Given ):_
* Diligenciar formulario de inicio de sesión en Ghost CMS con variables de entorno.
* Iniciar sesión en Ghost CMS.
* Navegar a la sección de posts.

## 5.1 Publicar una Page vacia

_When (Acción):_

* Generar un título de pagina aleatorio con Faker
* Escribirlo en el campo del título
* Borrarlo el titulo (lo que significa que la pagina quedará vacía).

_Then (Validación):_

* Verificar que el botón de publicar ('.gh-publish-trigger') no existe, lo que implica que no se puede publicar una pagina vacía.

## 5.2 Publicar una Page y ver la pagina desde la vista de usuario final

_When:_

* Generar una pagina con título generado aleatoriamente.
* Generar una pagina con contenido generado aleatoriamente.
* Definir una URL personalizada para el post agregnado: '-page-test'.
* Hacer clic en publicar.
* Completar el proceso de datos para la publicación, haciendo clic en el boton de 'continuar'.
* Completar la confirmación de la publicación.
* Hacer clic en el marcador de la pagina para abrirla en una nueva ventana (se elimina el atributo 'target' para manejarlo en la misma pestaña).

_Then:_

* Verificar que el título del post en la nueva ventana coincide con el título generado.
* Verificar que la URL incluya el fragmento '-page-test'.

## 5.3 Publicar una Page programada y verla en la lista de filtro

_When:_

* Generar una pagina con título generado aleatoriamente.
* Generar una pagina con contenido generado aleatoriamente.
* Definir una URL personalizada para la pagina agregnado: '-page-test'.
* Hacer clic en publicar.
* En el modal seleccionar que sera programado (Pondra por defecto que se publicara en 10 minutos).
* Completar el proceso de datos para la publicación, haciendo clic en el boton de 'continuar'.
* Completar la confirmación de la publicación.
* Regresar a la lista de paginas.

_Then:_

* Verificar que la primer pagina en la lista tenga el título generado.
* Verificar que la primer pagina en la lista sea 'Scheduled'.

## 5.4 Intentar publicar una Page pero en el formulario de confirmación cancelar y no deberia crearse

_When:_

* Generar una pagina con título generado aleatoriamente.
* Generar una pagina post con contenido generado aleatoriamente.
* Hacer clic en publicar.
* Completar el proceso de datos para la publicación, haciendo clic en el boton de 'continuar'.
* Regresar a la lista de paginas.

_Then:_

* Verificar que la primer pagina en la lista tenga el título generado.
* Verificar que el estado del la primer pagina en la lista sea 'Draft'.

# 6 Editar “Pages” 
## 6.1 Editar una Page y ver el cambio en la vista de usuario final
## 6.2 Editar una Page, dejarlo vacio e intentar guardarlo
## 6.3 Ingresar a editar una Page, modificar algun campo pero no guardar, salir, volver a entrar y deberia estar la versión original

# 7 Eliminar “Pages”

_Pasos generales ( Given ):_

* Diligenciar formulario de inicio de sesión en Ghost CMS con variables de entorno.
* Iniciar sesión en Ghost CMS.
* Navegar a la sección de Pages.

## 7.1 Entrar a la lista de paginas, entrar a un detalle y eliminar

_When:_

* Generar un título aleatorio para la página usando Faker y lo escribe en el campo de título.
* Generar un contenido aleatorio para la página.
* Abrir el menú de configuración de la página.
* Seleccionar la opción para eliminar la página.
* Confirmar la eliminación de la página.

_Then:_

* Verificar que la página con el título generado no exista más en la lista de páginas, asegurándose de que se haya eliminado correctamente.

## 7.2 Entrar a la lista de posts, entrar a un detalle, eliminar y abortar la eliminación

_When:_

* Generar un título aleatorio para la página usando Faker y lo escribe en el campo de título.
* Generar un contenido aleatorio para la página.
* Abrir el menú de configuración de la página.
* Seleccionar la opción para eliminar la página.
* En el diálogo de confirmación, selecciona "Cancelar" para abortar la eliminación de la página.
* Regresa a la lista principal de páginas.

_Then:_

* Verificar que la página con el título generado todavía exista en la lista de páginas, confirmando que la acción de eliminar fue abortada correctamente y la página no fue eliminada.

# 8 Filtrar por “Pages” 

_Pasos generales ( Given ):_
* Diligenciar formulario de inicio de sesión en Ghost CMS con variables de entorno.
* Iniciar sesión en Ghost CMS.
* Navegar a la sección de posts.

## 8.1 Entrar a la lista de Pages y aplicar los filtros disponibles 

_When:_

* Identificar el menú de los filtros

_Then:_

* Deberia tener 5 opciones de filtros

_When:_

* Filtrar por autor

_Then:_

* Todos los items presentes deberian tener el autor por el cual se filtro

_When:_

* Filtrar por type y busca los 'published'

_Then:_

* Todos los items presentes deberian tener el status como 'published'

# 9 Motor de Búsqueda
## 9.1 Se requiere crear un post con especificaciones SEO, se publica y desde la vista de usuario final debe tener la meta data

_Given:_

* Diligenciar formulario de inicio de sesión en Ghost CMS con variables de entorno.
* Iniciar sesión en Ghost CMS.
* Navegar a la sección de Pages/blog.

_When:_

* Escribir el titulo del Post, utilizar datos de Faker para generar este dato.
* Escribir el Contenido del Post, utilizar datos de Faker para generar este dato.
* Abrir el menú de configuración del blog.
* Seleccionar la opción de meta data.

_Then:_

* Deben existir los textos de recomendación de caracteres.

_When:_

* En el meta title agregar el titlo de faker y agregar la frase 'meta data'.
* En el meta description agregar el titlo de faker y agregar la frase 'meta data'.

_Then:_

* En el codigo fuente de la cabecera <head>, debe existir un tag meta con atributo property="og:title" y su content debe ser igual al generado por faker con la frase 'meta data'.
