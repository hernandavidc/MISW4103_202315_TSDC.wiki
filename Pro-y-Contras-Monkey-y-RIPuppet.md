# 1 Monkey
Pro
* Pruebas E2E Automatizadas: Cypress es una herramienta poderosa para pruebas de extremo a extremo, que puede simular acciones reales de usuarios en la aplicación web. 
* Grabar y Reproducir: La capacidad de grabar pruebas y reproducirlas es una ventaja significativa para depurar y comprender el flujo de la prueba. 
* Soporte de Plugins: El uso de plugins permite una funcionalidad extendida, como capturar registros de la consola del navegador, lo cual es crucial para la depuración. 
* Informes en Video: Las grabaciones en video de las ejecuciones de pruebas proporcionan una comprensión visual de la secuencia de pruebas y pueden ayudar a identificar problemas de UI. 
* Informe: La generación de informes HTML proporciona una manera fácil de ver y analizar los resultados de las pruebas. 
* Alta generación de eventos: pueden explorar un amplio espacio de entradas y estados del sistema; también pueden encontrar casos que una persona no se le podría ocurrir o que pueden ser extraños de encontrar 
* Económicos: al solo necesitar una herramienta que pueda ejecutar las pruebas por un periodo de tiempo prolongado 
* Rápidos de ejecutar: ya que no necesitan tener una memoria o estado anterior para ejecutar los eventos. 

Contra
* Aleatoriedad: Mientras que la aleatoriedad puede explorar caminos inesperados, también puede omitir flujos de trabajo críticos que necesitan ser probados. 
* Puede ser difícil hacer el seguimiento a los defectos encontrados ya que se puede generar un log extenso y evita tener expresividad en los detalles puntuales. 
* Al generar eventos aleatorios, es posible que se queden atascados al no poder realizar una acción correcta, como dar en el botón entrar o introducir todos los campos obligatorios, esto puede generar cuellos de botella y consumir más recursos de los debidos. 

# 2 RIPuppet
Pro
* Pruebas en Múltiples Navegadores: Playwright soporta pruebas en múltiples navegadores, lo cual es esencial para asegurar la compatibilidad de la aplicación. 
* Interacción con el DOM: La interacción directa con el DOM permite un control más preciso sobre los casos de prueba y puede simular el comportamiento del usuario con precisión. 
* Integración con Librerías de JavaScript: La capacidad de integrarse con otras librerías de JavaScript como Faker para la generación de datos es una ventaja significativa. 
* Informes Detallados: La herramienta genera informes detallados, incluyendo capturas de pantalla y archivos JSON para información de grafos, que pueden ser muy informativos para el análisis.  
* Nos es necesaria la intervención humana para su correcto funcionamiento 

Contra
* Complejidad: La lógica de exploración recursiva puede ser compleja de entender y mantener, especialmente para desarrolladores nuevos o aquellos no familiarizados con la herramienta. 

* Profundidad de Exploración: La profundidad de la exploración recursiva necesita ser gestionada cuidadosamente para evitar pruebas excesivamente largas o intensivas en recursos.  

* Son más lentos que los Monkey ya que se basan en modelos y heurísticas para desempeñar sus funciones. 
