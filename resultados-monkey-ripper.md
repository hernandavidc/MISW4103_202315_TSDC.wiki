## Herramienta “monkey-cypress” 

Cypress Monkey es una herramienta de pruebas automatizadas diseñada para realizar pruebas de extremo a extremo (E2E) en aplicaciones web utilizando la librería Cypress. Esta herramienta se destaca por su capacidad de ejecutar pruebas de manera aleatoria, inspirándose en la técnica de pruebas conocida como "Monkey Testing", donde se generan eventos aleatorios en la interfaz de usuario para generar una prueba de estrés sobe la plataforma. 

Los pasos para la implementación requieren: 

* Instalación a partir del repositorio donde se encuentra del código local https://github.com/TheSoftwareDesignLab/monkey-cypress/ 

* Configuración: Se deben configurar los parámetros necesarios para ejecutar la prueba, en este caso se configura el host en amazon, para la versión 5.71.  

<img width="684" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/0515203e-d080-4077-84ed-2e4a93c24781">

* Realizar la instalación de las instancias necesarias. 
* Ejecución de la prueba utilizando el comando “npm run monkey” y revisión de resultados almacenados. 

[Vídeo de ejecución monkey]()

### Resultado ejecuciones
#### Monkey
<img width="1243" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/579da5b1-8387-4781-9563-ddea819f291b">

En la figura anterior se puede apreciar que el monkey se empieza a ejecutar desde la url http://ec2-18-117-254-197.us-east-2.compute.amazonaws.com:2368, esta es la página de inicio y en ella se efectuaron varios eventos como, por ejemplo, los del 1 al 9 (Ver totalidad de eventos en HTML: [monkey-execution.html](https://uniandes-my.sharepoint.com/:u:/g/personal/d_pareja_uniandes_edu_co/EcTcllpNcD9HihC-5zva7Z0B_2trvRtH6iHxGCpUMXYdyA?e=EOfF7z) y Ver vídeo: [monkey.js.mp4](https://uniandes-my.sharepoint.com/:v:/g/personal/d_pareja_uniandes_edu_co/EWqmHwWf755GrK4YqncQFHkBTnJZN-gC-G_N5AKaUuZeBA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=hVPgqO)) así como se muestra en la figura, también se puede observar que se realizaron varios eventos inválidos, esto es porque en la página de inicio no hay elementos como puede ser el que prueba el evento 1, onmouseover en la posición (559, 572)