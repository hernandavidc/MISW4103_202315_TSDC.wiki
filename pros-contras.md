A continuación se darán los pros y los contras de dos herramientas VRT, de las cuales se decide seleccionar Resemble dada su flexibilidad y oportunidad para adaptarla a los diferentes casos de comparación de imágenes.

# 1 Backstop
Pro
* Análisis de Imágenes Detallado: Resemble.js es muy eficaz en el análisis detallado de imágenes, permitiendo detectar incluso diferencias sutiles.
* Facilidad de Uso: Es relativamente sencillo de usar, especialmente para tareas específicas de comparación de imágenes.
* Flexibilidad en la Integración: Puede integrarse fácilmente con otros frameworks y herramientas de pruebas.
* Ligero: Al ser una herramienta más enfocada, tiende a ser más ligera y menos demandante en recursos.
* Tiene mas aplicaciones ya que se maneja usando urls, por lo tanto se pueden realizar comparaciones directamente sobre la pagina.
* La recopilación a partir de un reporte se genera automaticamente, realizando la comparación respectivas.

Contra
* Enfoque Limitado: Su funcionalidad principal se limita a la comparación de imágenes, sin características adicionales para pruebas de regresión visual en un contexto más amplio.
* Al ser una herramienta mas generalizada, su configuración y construccion es mas complejo.

# 2 Resemble
Pro
* Automatización de Pruebas de Regresión Visual: BackstopJS es ideal para pruebas automatizadas de regresión visual, permitiendo capturar y comparar capturas de pantalla.
* Soporte para Múltiples Resoluciones y Dispositivos: Capaz de probar en diferentes resoluciones y dispositivos, lo que es esencial para el diseño web responsivo.
* Es una herramienta sencilla, que sirve unicamente para la comparación de imagenes.
* Si bien requiere mayor codificación, esto permite hacer reportes más personalizados integrando más navegadores para las pruebas, pudiendo ampliar las pruebas en el espacio de estados de la aplicación.

Contra
* Curva de Aprendizaje: Puede requerir más tiempo para configurar y aprender, especialmente para equipos no familiarizados con pruebas de regresión visual.
* Uso de Recursos: Al ser una herramienta más completa, puede consumir más recursos durante las pruebas.
* Complejidad en la Configuración: La configuración inicial y la creación de las imágenes de referencia pueden ser más complejas en comparación con herramientas más simples.
* No genera reporte de manera automatica.
* Requiere que las imagenes se encuentren de manera local para su comparación.