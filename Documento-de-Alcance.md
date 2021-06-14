# Documento de Alcance EABModel

> **EABModel**, 31 de Mayo, 2021

Dados los resultados de la licitación presentados a la fecha 21-04-2021, y considerando como semana no hábil la semana comprendida entre las fechas 10-05-2021 y 16-05-2021. Hasta la fecha se consideran 4 semanas de desarrollo, en base  un plan de siete semanas establecidas. 

Con el objetivo de ver el estado de avance se ha configurado un deploy que consta de **2 partes**, siendo la primera un frontend disponible en https://eabmodel.github.io/frontend/, en el cual el usuario puede interactuar con la aplicación de manera directa, utilizando las funcionalidades que se encuentran disponibles en la rama master de nuestro repositorio de **frontend**. La segunda parte es una RestAPI montada de manera provisoria en https://eabmodel.herokuapp.com/ la cual interactúa como **backend** con el frontend para proveer a este lo necesario para funcionar. No está pensada para una interacción directa entre el usuario y el backend, ya que esto debe hacerse a través del frontend. Cada una de estas partes cuenta con su propio CI/CD, por lo que la actualización del software correspondiente se realiza de manera automática, y no es necesario que el usuario final conozca los detalles de la instalación durante esta etapa del proyecto (de ser relevante en etapas más avanzadas del proyecto, se capacitará al usuario con anticipación). En caso de que se requiera ejecutar la aplicación de manera local, se puede hacer un `git clone` de cada repositorio (https://github.com/EABModel/frontend, y https://github.com/EABModel/backend), y seguir las instrucciones que se encuentran en sus respectivos `README.md`, y en caso de dudas o consultas pueden levantar un issue en el repositorio que corresponda.

## Funcionalidades desarrolladas

Dentro de la cuarta semana se estipuló tener completas las funcionalidades de autenticación, aplicación de catalogo, video-chat, mensaje de ejecutivos ocupados, información de dispositivo, estado de espera, requerimiento back-office, categorías puntos de ventas, alerta supervisor y gestión de usuarios.

|Semana	|1	|2	|3	|4	|5	|6	|7      |
| ----- | -----:| -----:| -----:| -----:| -----:| -----:| -----:|
Autenticacion	|X|||||||						
Aplicación catálogo 	|X|||||||						
Videochat		||X|	X|||||				
Encuesta		||||||				X||	
Mensaje de ejecutivos ocupados	||||			X||||			
Información de dispositivo	|X|||||||						
Origen información de dispositivo			|||X|||||				
Reinicio de catálogo					||||||	X||	
Estado en espera				||||X||||			
Requerimiento de backoffice	|X	|X||||||					
Objetivos de gestión			|||X|||||				
Categorías puntos ventas				||||X||||			
Alerta de espera para supervisor				||||X||||			
Concurrencia asistentes					|||||X|||		
Métricas y reportes					|||||X|||		
Administrador de catálogo						||||||X||
Estado de dispositivos							|||||||X|
Gestión de usuarios				||||X||||			


Sin embargo, el flujo de desarrollo de las diferentes funcionalidades nos hizo modificar la planificación anteriormente descrita, por lo que  se sacaron algunas funcionalidades de dicha lista y se reemplazaron por otros diferentes.

### Cambios de Planificación
Fueron desarrolladas según la planificación original las funcionalidades de Autenticación, Aplicación catálogo, Videochat, Información de dispositivo, Estado de espera y Requerimiento de backoffice, mientras que fueron postergadas las funcionalidades de Mensaje de ejecutivos ocupados, Origen información dispositivo, Objetivos de gestión, Categorías puntos de ventas y Alerta de espera para supervisor con el fin de enfocarse en aquellas funcionalidades que requirieron un tiempo mayor al estipulado, como fue el caso de las videollamadas. Por otro lado, fueron desarrolladas las funcionalidades de Encuestas, Administrador de Catálogo y Reinicio Catálogo, debido a que ya se encontraban desarrollados requisitos para avanzar en dichas funcionalidades, dejando la aplicación en el estado que se presenta a continuación. 


### Estado Actual
En este momento se encuentran listas las funcionalidades de:

- **Aplicación de Catálogo (RF01):** Cada dispositivo en el punto de venta debe contar con una aplicación de catalogo, el que además de entregar la información básica del dispositivo (modelo y características esenciales), debe desplegar las características técnicas y comerciales del dispositivo, debe además ofrecer un botón para contactar a un asistente comercial, el que se desplegará en el tablet de asistencia del punto de venta (no en el mismo dispositivo).
- **Video llamadas:** La aplicación permite solicitar asistencia vía videollamada a un asistente remoto. A los asistentes les aparece una lista de las solicitudes activas que no han sido atendidas.
- **Autenticación:** la aplicación permite registro y autenticación de Empresas y empleados de manera segura, otorgando permisos para realizar diferentes acciones según el nivel de acceso del usuario.
- **Encuestas (RF02):** Si se solicita la asistencia comercial virtual, debe ofrecerse una encuesta luego de finalizada la sesión de video llamada para evaluar la calidad y utilidad del servicio.
- **Información de dispositivo (RF04):** La información técnica debe incluir las especificaciones del dispositivo, mientras que dentro de la información comercial debe incluirse el precio contado y el precio considerando planes de financiamiento, los que consideran un pago inicial y cuotas mensuales. Considere que un dispositivo puede ofrecer múltiples formas de pago. 
- **Reinicio de Catalogo (RF06):** La aplicación de catalogo debe reiniciarse automáticamente de existir un tiempo de inactividad, es decir, que no exista ningún cliente utilizando el dispositivo.
- **Estado en espera (RF09):** Mientras no se encuentre activa una video llamada, debe desplegarse en la tableta de asistencia un slideshow o presentación que explique el funcionamiento de este servicio así como las políticas de privacidad (paramétricas y obtenidas desde el servidor central).
- **Requerimiento Backoffice (RF10):** Debe existir un portal web o aplicación de backend, al que llamaremos backoffice a ser usado por el asistente comercial y administradores del sistema.
- **Administrador de catálogo (RF17):** La plataforma debe contar con un administrador de catálogo donde puedan ser editados los dispositivos, sus   características técnicas y comerciales. Debe ofrecerse un mecanismo para carga masiva de información (CSV).

Es decir, se desarrollaron 9 funcionalidades, de las cuales 6 estaban estipuladas para la primeras 4 semanas de desarrollo, mientras que se postergaron 5 funcionalidades también estipuladas para este periodo, y en su defecto se introdujeron 3 funcionalidades que estaban planificadas para etapas más avanzadas del desarrollo. Esto significa que en términos de planificación se cumplió con un 54% de las actividades estipuladas, y se postergó el 46% restante, y se reemplazó por 3 features, correspondientes a el 27,3% del total esperado. En resumen, se desarrollaron 9 de 11 features, lo cual equivale a un 82% del alcance esperado.

### Nueva Planificación
En vista de los cambios hechos en la planificación ya descritos anteriormente, se adjunta la nueva planificación seguir durante este proyecto, en la cual se encuentran marcadas las funcionalidades que se desarrollaron según su planificación (✅), aquellas que fueron adelantadas (☑️, ⬅️), y aquellas que fueron postergadas (➡️, `X`). Como se puede observar, los cambios en la planificación no afectan la fecha de entrega.
|Semana	|1	|2	|3	|4	|5	|6	|7      |
| ----- | -----:| -----:| -----:| -----:| -----:| -----:| -----:|
Autenticacion	|✅|||||||						
Aplicación catálogo 	|✅|||||||						
Videochat		||✅|	✅|||||				
Encuesta		||||☑️||				⬅️||	
Mensaje de ejecutivos ocupados	||||			➡️||X||			
Información de dispositivo	|✅|||||||						
Origen información de dispositivo			|||➡️|||X||				
Reinicio de catálogo					|||☑️|||	⬅️||	
Estado en espera				||||✅||||			
Requerimiento de backoffice	|✅	|✅||||||					
Objetivos de gestión			|||➡️|||X||				
Categorías puntos ventas				||||➡️|||X|			
Alerta de espera para supervisor				||||➡️|X|||			
Concurrencia asistentes					|||||X|||		
Métricas y reportes					|||||X|||		
Administrador de catálogo						|||☑️|||⬅️||
Estado de dispositivos							|||||||X|
Gestión de usuarios				||||➡️|||X|

