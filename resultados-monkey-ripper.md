## Herramienta “monkey-cypress” 

Cypress Monkey es una herramienta de pruebas automatizadas diseñada para realizar pruebas de extremo a extremo (E2E) en aplicaciones web utilizando la librería Cypress. Esta herramienta se destaca por su capacidad de ejecutar pruebas de manera aleatoria, inspirándose en la técnica de pruebas conocida como "Monkey Testing", donde se generan eventos aleatorios en la interfaz de usuario para generar una prueba de estrés sobe la plataforma. 

Los pasos para la implementación requieren: 

* Instalación a partir del repositorio donde se encuentra del código local https://github.com/TheSoftwareDesignLab/monkey-cypress/ 

* Configuración: Se deben configurar los parámetros necesarios para ejecutar la prueba, en este caso se configura el host en amazon, para la versión 5.71.  

<img width="684" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/0515203e-d080-4077-84ed-2e4a93c24781">

* Realizar la instalación de las instancias necesarias. 
* Ejecución de la prueba utilizando el comando “npm run monkey” y revisión de resultados almacenados. 

[Vídeo de ejecución monkey]()

## Resultado ejecución monkey

<img width="1243" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/579da5b1-8387-4781-9563-ddea819f291b">

En la figura anterior se puede apreciar que el monkey se empieza a ejecutar desde la url http://ec2-18-117-254-197.us-east-2.compute.amazonaws.com:2368, esta es la página de inicio y en ella se efectuaron varios eventos como, por ejemplo, los del 1 al 9 (Ver totalidad de eventos en HTML: [monkey-execution.html](https://uniandes-my.sharepoint.com/:u:/g/personal/d_pareja_uniandes_edu_co/EcTcllpNcD9HihC-5zva7Z0B_2trvRtH6iHxGCpUMXYdyA?e=EOfF7z) y Ver vídeo: [monkey.js.mp4](https://uniandes-my.sharepoint.com/:v:/g/personal/d_pareja_uniandes_edu_co/EWqmHwWf755GrK4YqncQFHkBTnJZN-gC-G_N5AKaUuZeBA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=hVPgqO)) así como se muestra en la figura, también se puede observar que se realizaron varios eventos inválidos, esto es porque en la página de inicio no hay elementos como puede ser el que prueba el evento 1, onmouseover en la posición (559, 572)

## Herramienta “RIPuppet” 
RIPuppet es una herramienta de pruebas de software que se especializa en la ejecución de pruebas de extremo a extremo (E2E) para aplicaciones web. Utiliza la librería Playwright para proporcionar una interacción detallada y controlada con el DOM de las aplicaciones web, facilitando la simulación de comportamientos de usuarios en múltiples navegadores como Firefox, Chrome y WebKit. Al concluir las pruebas, RIPuppet ofrece una retroalimentación que se presenta en la terminal. Esta información incluye detalles sobre el navegador utilizado, los nodos y enlaces explorados, y un registro de errores encontrados durante la prueba. 

Requiere para su implementación:  

* Instalación a partir de la descarga del código fuente del repositorio local: https://github.com/TheSoftwareDesignLab/RIPuppetCoursera. 
* Realizar la configuración de los parámetros necesarios para la ejecución de la prueba.  

<img width="666" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/c50937ac-a08d-4de2-9009-91d923f716d6">

* Realizar la instalación de las instancias necesarias según la guía del github. 
* Ejecución de la prueba utilizando el comando “node index.js” desde la raíz del proyecto y revisión de resultados almacenados en la carpeta results. 

## Resultado ejecución Ripper chromium

### Nodos
<img width="821" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/d54729a7-73bb-4cf2-9df6-d7d3081a2db0">

#### Nodo 2

Se puede apreciar que al acceder a la URL http://ec2-18-117-254-197.us-east-2.compute.amazonaws.com:2368 y dar en la opción de suscribirse, el sistema no arroja ningún error

<img width="1007" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/b244918c-818a-407c-8027-0cd2bb02dd5c">

#### Nodo 4

Se puede apreciar que al acceder a la URL http://ec2-18-117-254-197.us-east-2.compute.amazonaws.com:2368, se selecciona la url original del Ghost https://ghost.org/ y los errores que reportan son de esta página y no del Ghost 5.71.

<img width="911" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/374b5ac7-864e-4d1e-9a5f-59330f5f57b6">

<img width="661" alt="image" src="https://github.com/hernandavidc/MISW4103_202315_TSDC/assets/142551793/7d6bef7c-d35b-4eac-bc1b-1a1f0d4ceb9e">


