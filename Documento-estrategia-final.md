[Video](https://uniandes-my.sharepoint.com/:v:/g/personal/d_pareja_uniandes_edu_co/EX7wD04YXnVEryQ1kCJ6C10BwoZWLaRApYpVt1qDSqx70Q?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=I5P0wi)
# 1.	Aplicación Bajo Pruebas

## 1.1.	Nombre Aplicación:
Ghost

## 1.2.	Versión:
5.71.0 - http://ec2-18-117-254-197.us-east-2.compute.amazonaws.com:2368/ghost/

## 1.3.	Descripción:
Ghost es una plataforma de blogging profesional de código abierto, construida sobre una pila de tecnología de Node.js. Ghost viene con potentes características integradas directamente en el software central, las cuales pueden ser personalizadas y configuradas según las necesidades de cada sitio individual; dentro de sus características integradas se tiene: Membresías y suscripciones integradas, API amigable para desarrolladores, un gran editor de texto, estructuras de sitio personalizadas, roles y permisos, temas personalizados, aplicaciones e integraciones y optimización para motores de búsqueda.

## 1.4.	Funcionalidades Core:

- Crear Page
- Editar Page
- Borrar Page
- Crear Tag
- Editar Tag
- Borrar Tag
- Crear post
- Editar Post
- Borrar a post
- Crear Post Inmediatamente
- Crear Post Programado
- Registro e inicio de Seción
- Subscripción a newsletter
- Manejo de staff
- Manejo de themas para el blog
- Manejo de members
- Configuración > Filtro de configuraciones
- Configuración general > Title & description
- Configuración general > Validar publication language
- Advanced > Code injection

[Escenarios](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Escenarios-funcionalidades)

## 1.5.	Diagrama de Arquitectura:
Se comparte el [Link de la arquitectura de Ghost](https://uniandes-my.sharepoint.com/:i:/g/personal/hd_alvarez_uniandes_edu_co/ESaVdujOj4BLpTkDB1oLvQoB1hHk1KEd6P6eEWI6opstPQ?e=iMPcEx) disponible en el OneDrive de la universidad.

![image](https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/6401129/c577348b-26a9-486a-aaae-3548c82df457)

## 1.6.	Diagrama de Contexto:
En el diagrama se pueden apreciar los actores en color rojo que interactúan con el sistema de blog Ghost, el sistema Ghost es al cual se le aplicarán las estrategias de prueba y está representado con un cuadro verde y los sistemas externos con el cual interactúa el sistema bajo prueba están en cuadros con color azul.

![image](https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/6401129/c54c6302-e8d2-422d-a8f1-94fa1784be04)


## 1.7.	Modelo de Datos:
Se comparte el [Link modelo de datos](https://uniandes-my.sharepoint.com/:u:/g/personal/hd_alvarez_uniandes_edu_co/EcKPfZ2T5aBAtMcrAVhX698Bp1G0hijiwaNchrNg0qEdWw?e=YGkFFW) disponible en OneDrive de la universidad.

## 1.8.	Modelo de GUI:
[Link modelo de GUI](https://uniandes-my.sharepoint.com/:u:/g/personal/hd_alvarez_uniandes_edu_co/Eea1VfVm3IxMteksL38cmy0BZxfSDeQyrMKbmJoVt62xdA?e=amSTVs) este modelo es muy grande se recomienda descargarlo, abrirlo con alguna herramienta como Google Chrome y hacer Zoom-out. También se comparte el enlace al documento en Google Drive por si desean realizar comentarios en el archivo principal o apreciar online el diagrama.  

https://drive.google.com/file/d/111UcFCiRByvzPaHEC08mX5hFbV_CLix6/view?usp=sharing 

*Para agregar comentarios o apreciar correctamente el diagrama del link, hacer clic en “Abrir con Diagrams.net”

# 2.	 Contexto de la estrategia de pruebas

## 2.1.	Objetivos:
La calidad del software es un pilar fundamental para el éxito de cualquier plataforma, y Ghost no es una excepción. A medida que Ghost continúa evolucionando, es imperativo que mantengamos un alto nivel de confianza en su funcionalidad, rendimiento y seguridad. Para lograr esto, es crucial tener una estrategia de pruebas bien definida y objetivos claros que guíen nuestros esfuerzos de aseguramiento de la calidad. 

1. Priorizar la automatización de pruebas en áreas que ofrezcan los mayores beneficios en términos de reducción de tiempo y esfuerzo a largo plazo. 
1. Realizar pruebas manuales y de reconocimiento para 'Manejo de Themes'. 
1. Automatizar pruebas para los diferentes espacios donde se hace 'Subscripción a Newsletter'. 
1. Implementar pruebas E2E para 'Manejo de Staff', automatizando al menos 5 escenarios principales de uso del staff. 
1. Realizar pruebas E2E y VRT para 'Configuración General', las pruebas VRT se deben hacer en dos navegadores que son Chrome y Firefox. 
1. Validar la funcionalidad de 'Code Injection' bajo diferentes escenarios de prueba. 
1. Documentar los procesos y pruebas realizadas durante la ejecución de la estrategia. 
1. Evaluar las funcionalidades mas importantes considerando escenarios negativos y positivos, implementando estrategias de generación de datos de prueba.

## 2.2.	Duración de la iteración de pruebas:
- 8 Semanas de esfuerzo
- Inicio: 27/11/2023
- Fin: 26/01/2024

## 2.3.	Presupuesto de pruebas:

### 2.3.1.	Recursos Humanos
 

 **Tester 1:** Especialista en automatización de pruebas: 

* Experiencia: Su área de experticia son la creación de marcos de trabajo para pruebas automatizadas, con un enfoque en pruebas E2E. 

* Habilidades: Conocimiento avanzado de Cypress y Kraken. 

* Disponibilidad: 8 horas por semana durante 8 semanas. 

**Tester 2:** Especialista en pruebas de reconocimiento y manuales: 

* Experiencia: Fuerte en la identificación y trazabilidad de problemas a través de pruebas exploratorias y manuales. 

* Habilidades: manejo de sistemas de reporte de incidentes, habilidad para ponerse en el personaje de usuario final, excelente identificación de casos de uso crítico y escenaros inusuales. 

* Disponibilidad: 8 horas por semana durante 8 semanas. 

**Tester 3:** Especialista en pruebas de regresión visual y UI: 

* Experiencia: Experto en pruebas de regresión visual y pruebas de interfaz de usuario, con habilidad para detectar discrepancias visuales y de UX. 

* Habilidades: manejo de herramientas de VRT se considera utilizar Resemble.js. 

* Disponibilidad: 8 horas por semana durante 8 semanas. 

**Tester 4:** Especialista en automatización de pruebas: 

* Experiencia: Su área de experticia son la creación de marcos de trabajo para pruebas automatizadas, con un enfoque en pruebas E2E. 

* Habilidades: Habilidades en SQL, scripting, herramientas de pruebas de seguridad y amplio conocimiento en la estrategia de datos de prueba. 

* Disponibilidad: 8 horas por semana durante 8 semanas. 

**_Plan de distribución de tareas:_** 

**Semana 1:** Todos los testers colaborarán en la definición de casos de prueba, escenarios y entornos de trabajo basados en su experiencia, especialización y presupuesto, además, se avanzarán con las pruebas e2e, VRT y de reconocimiento para la suscripción a Newsletter. 

**Semanas 2 – 7:** Ejecución de pruebas, se llevará a cabo por cada tester enfocado en su área de especialización. 

**Semana 8:** Revisión de resultados, realización de pruebas adicionales según sea necesario, y documentación de hallazgos y recomendaciones. 

En base a las fuentes de Glassdoor, Indeed y Computrabajo, un tester experimentado en Colombia puede estar devengando un salario aproximado por hora de 45.000 COP ( [Análisis de mercado.xlsx](https://uniandes-my.sharepoint.com/:x:/g/personal/d_pareja_uniandes_edu_co/EewtM3Q_hqpGsbzuhxrDo20BX8M4k_Igce-Yj4YC7lU50g?e=H8CsCF) )

Una vez analizadas las funcionalidades y seleccionado los escenarios de pruebas, se repartirán las funcionalidades entre las personas senior para ejecutar durante las 8 semanas, los tiempos no solo incluye la realización de las pruebas ya sean manuales o automatizadas, sino que también incluyen la documentación, configuración, entre otras actividades que se describirán más a detalle en la sección de distribución de esfuerzos: 


Participantes | Rol | Responsabilidad | Tiempos
-- | -- | -- | --
Tester senior 1 (45.000 COP / hora) | Ingeniero automatizador Senior | Lista de funciones core de "Ghost" de las cuales es responsable: <ul> <li>Manejo de Staff </li><li> Subscripción a Newsletter</li></ul> | 64 horas
Tester senior 2 (45.000 COP / hora) | Ingeniero automatizador Senior | Lista de funciones core de "Ghost" de las cuales es responsable: <ul> <li>Manejo de Themes </li></ul> | 64 horas
Tester senior 3 (45.000 COP / hora) | Ingeniero automatizador Senior | Lista de funciones core de "Ghost" de las cuales es responsable: <ul> <li> Configuración General </li></ul>| 64 horas
Tester senior 4 (45.000 COP / hora) | Ingeniero automatizador Senior | Lista de funciones core de "Ghost" de las cuales es responsable: <ul> <li> Code Injection </li><li>Edición de perfil </li></ul>| 64 horas

**Nota:** Si bien existen asignaciones de las funcionalidades, un tester puede aportar en la realización de una funcionalidad asignada, a otro tester.

### 2.3.2.	Recursos Computacionales
Se hace presente en este apartado que como limitante financiera no se cuenta con dinero para recursos computacionales, se plantea aprovechar programas y beneficios de proveedores para cumplir con este requerimiento. 

* Maquinas personales de trabajo: 
   - Proveedor: contratista, es su máquina principal de trabajo. 
   - Especificaciones mínimas: Procesador Intel Core i5, 8 de RAM, SSDs de 256 GB. 
   - Uso: desarrollo y ejecución de pruebas automatizadas, pruebas manuales, documentación y análisis de resultados. 

* Servidores / maquinas hosteadas: 
   - Proveedor: AWS – EC2 
   - Especificaciones: Dependiendo del tipo de instancia EC2 elegida dentro de la capa gratuita, podría incluir 1 GB de RAM, CPU basada en Intel Xeon, y 30 GB de almacenamiento. 
   - Uso: Bajo necesidad del ingeniero, despliegue y pruebas de Ghost, ejecución de pruebas de carga y ejecución trabajos programados. 

* Dispositivos Móviles: 
   - Proveedor: contratista. 
   - Tipos: Smartphones y tablets que ya posee el equipo, abarcando distintos sistemas operativos (iOS, Android). 
   - Uso: Pruebas de compatibilidad y pruebas de interfaz (Web) de usuario en dispositivos móviles. 

Es necesario poder tener en cuenta las restricciones con las que se cuenta frente a la infraestructura previamente mencionada, de esta forma se puede planear mejor de qué forma se usara cada recurso.

### 2.3.3.	Recursos Económicos para la contratación de servicios/personal:
Según lo descrito en el punto 2.3.1. y basado en el fichero de análisis de mercado ( [Análisis de mercado.xlsx](https://uniandes-my.sharepoint.com/:x:/g/personal/d_pareja_uniandes_edu_co/EewtM3Q_hqpGsbzuhxrDo20BX8M4k_Igce-Yj4YC7lU50g?e=H8CsCF) ) se presupuesta un valor de $45.000 COP en promedio para un ingeniero automatizador senior, se plantea un total de $0 para los servicios externos y de recursos computacionales (se va a hacer el uso de la capa gratuita de AWS, pero esta tiene vigencia de 12 meses).

## 2.4.	TNT (Técnicas, Niveles y Tipos) de pruebas:
Se deben especificar las técnicas, los niveles y los tipos de pruebas a utilizar teniendo en cuenta lo previamente establecido. Se debe especificar la relación entre lo reportado en esta sección y los objetivos especificados en Sec. 2.1. Es suficiente mencionar el objetivo que se esta abordando con cada técnica seleccionada.

1. Crear y realizar pruebas manuales exploratorias para conocer e identificar los estados y vistas , para identificar diferencias en funcionalidades en la nueva versión.

2. Ejecutar y analizar pruebas E2E usando Cypress y Kraken para validar las funcionalidades y el flujo en un ambiente cercano al real.

3. Ejecutar y analizar pruebas de regresión visual usando backstop.js y resembleJs basándose en los resultados de las pruebas E2E para identificar cambios en la interfaz VRT.

4. Crear y realizar pruebas manuales exploratorias para conocer e identificar los estados y vistas, teniendo en cuenta el resultado de las pruebas regresión visual. 

5. Ejecutar y analizar pruebas E2E usando Cypress y Kraken para validar las funcionalidades y el flujo en un ambiente cercano al real. Con Data Apriori y data aleatoria 

Nivel| Tipo| Técnica | Objetivo
--- | --- | ---  | ---
Sistema | Caja Negra | Pruebas Manuales | 4
Sistema | Caja Negra | Pruebas de reconocimiento con Monkeys and Rippers | 1
Sistema | Caja Negra | Automatización Cypress y Kraken  | 2
Sistema | Caja Negra | Automatización Backstop.js y Resemble JS VRT | 3
Sistema | Caja Negra | Automatización Data a priori y data aleatoria VRT | 5

## 2.5.	Distribución de Esfuerzo
Se plantea una distribución de pirámide de automatización.  

[Planner de tareas por semana](https://uniandes-my.sharepoint.com/:x:/r/personal/c_colorado_uniandes_edu_co/_layouts/15/Doc.aspx?sourcedoc=%7B2B22BF3C-426C-40A8-9E09-C4A25A28A50D%7D&file=Estrategia%20de%20Pruebas%20%E2%80%93%20Semana%208.xlsx&action=default&mobileredirect=true)

### Objetivo 1: Priorizar la automatización de pruebas en áreas que ofrezcan los mayores beneficios en términos de reducción de tiempo y esfuerzo a largo plazo. 

Recurso | Actividad | Tiempo - Horas 
--- | --- | --- 
Tester 1 | Definir casos de prueba, escenarios y entornos de trabajo | 8 
Tester 2 | Definir casos de prueba, escenarios y entornos de trabajo | 8 
Tester 3 | Definir casos de prueba, escenarios y entornos de trabajo | 8 
Tester 4 | Definir casos de prueba, escenarios y entornos de trabajo y preparación de la infraestructura de pruebas | 8 
 
### Objetivo 2: Realizar pruebas manuales y de reconocimiento para 'Manejo de Themes'.  

Recurso | Actividad | Tiempo - Horas  
--- | --- | ---  
Tester 1 | Pruebas E2E para 'Manejo de themes para el blog | 8  
Tester 2 | Pruebas manuales y de reconocimiento para 'Manejo de themes' | 16  
Tester 3 | Pruebas VRT y UI para 'Manejo de themes' | 8  
Tester 4 | Pruebas de seguridad y automatización para 'Manejo de themes' | 8 

### Objetivo 3: Automatizar pruebas para los diferentes espacios donde se hace 'Subscripción a Newsletter'. 

Recurso | Actividad | Tiempo - Horas   
--- | --- | ---   
Tester 1 | Pruebas E2E para 'Subscripción a newsletter' | 8   
Tester 2 | Pruebas manuales para 'Subscripción a newsletter'| 8   
Tester 3 | Pruebas VRT y UI para 'Subscripción a newsletter' | 8   
Tester 4 | Pruebas de seguridad y automatización para 'Subscripción a newsletter' | 16 

### Objetivo 4: Implementar pruebas E2E para 'Manejo de Staff', automatizando al menos 5 escenarios principales de uso del staff. 

Recurso | Actividad | Tiempo - Horas   
--- | --- | ---   
Tester 1 | Pruebas E2E para ' Manejo de Staff ' | 16  
Tester 2 | Pruebas de reconocimiento para 'Manejo de staff' | 8   
Tester 3 | Pruebas VRT y UI para 'Manejo de staff' | 8   
Tester 4 | Pruebas de seguridad y automatización para 'Manejo de staff ' | 8 

# 3.	Estrategias de Pruebas
## 3.1   Pruebas Manuales
[Inventario de Pruebas exploratorias](https://uniandes-my.sharepoint.com/:x:/r/personal/c_colorado_uniandes_edu_co/_layouts/15/Doc.aspx?sourcedoc=%7B9FF22B91-9455-47B4-BDDE-7B805160A31E%7D&file=inventario-pruebas-exploratorias.xlsx&action=default&mobileredirect=true&DefaultItemOpen=1&web=1)
## 3.2   Pruebas de Reconocimiento (Monkeys y rippers)
[Pruebas en Monkeys y rippers](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Resultados-monkey-ripper)

[Comparación de Pruebas](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Pro-y-Contras-Monkey-y-RIPuppet)
## 3.3   Pruebas de Extremo a Extremo (Kraken y Cypress)
[Pruebas en Kraken](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Escenarios-y-estrategias-Kraken-60)

[Pruebas en Cypress](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Escenarios-estrategias-cypress)

[Comparación de Pruebas](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Pro-y-Contra-de-Kraken-y-Cypress)
## 3.4   Pruebas de Regresión Lineal
[RVT](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/ejecucion-vrt#vrt-con-resemble)

[Comparación de Estrategias](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Pro-y-Contra-de-Backstop-y-Resemble)
## 3.5   Pruebas de Generación de Datos (Mockaroo, Faker, etc)
[Pruebas de Generacion de Datos con Kraken](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Escenarios-y-estrategias-Kraken-60)

[Pruebas de Generacion de Datos con Cypress](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/Escenarios-estrategias-cypress)
# Resultados Semana 1
[Readme semana 8](https://github.com/hernandavidc/MISW4103_202315_TSDC/blob/main/cypress-5.71/README.md) <br>
[Ejecución Monkey y Ripper](resultados-monkey-ripper) <br>
[Análisis ejecución VRT](https://github.com/hernandavidc/MISW4103_202315_TSDC/wiki/ejecucion-vrt)