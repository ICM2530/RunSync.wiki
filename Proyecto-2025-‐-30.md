# WIKI - RUNSYNC
Nombre del proyecto: Run Sync
## Descripción del proyecto
RunSync es una app que combina rutas turísticas con running y ofrece una experiencia integral para corredores locales y turistas. La app busca no solo registrar la actividad física, sino también enriquecer el recorrido conectando a los usuarios con la cultura y los eventos deportivos de la ciudad
## Estructura de costos 
1. Desarrollo
2. Sensores
3. Apis 
4. Marketing digital 
5. Equipo de diseño y desarrollo
## Lenguajes implementados
* _Android Studio: Entorno de desarrollo._
* _Kotlin: lenguaje Programación._
* _Jetpack Compose: Creación de interfaces modernas y reactivas._
* _GitHub: Control de versiones y colaboración en equipo._
* _Figma: Diseño de mockups._
## Nuestra Propuesta de valor
**"Corre, explora y compite: la app que te guía por rutas turísticas de Bogotá, mide tu rendimiento y te conecta con maratones oficiales."**
## Diseño del sistema
### Mockups

_Link:https://www.figma.com/design/5vMlgMaUBRWbHSMg1HpJ5b/Mockups-Movil?node-id=0-1&p=f&t=DonUeKJ8c5juenhk-0_

<img width="486" height="533" alt="image" src="https://github.com/user-attachments/assets/2444a825-9bd2-4843-b17a-fd66c5dd3c67" />
<img width="420" height="529" alt="image" src="https://github.com/user-attachments/assets/571dc723-27a5-43d2-befe-06916025386f" />
<img width="481" height="531" alt="image" src="https://github.com/user-attachments/assets/025d2c0c-c1eb-453b-9ca0-8ecb66998895" />


### Historias de usuario
Link: https://livejaverianaedu-my.sharepoint.com/:w:/g/personal/an_bautista_javeriana_edu_co/IQDUc7PuKdE7T5TZHwEwIN1BAc-KgXAeTz0shG-lXDBMNHk?e=yNawj1

## _Registro e incio de sesion:_
<img width="690" height="382" alt="image" src="https://github.com/user-attachments/assets/6171f0f3-d193-44dc-be6f-a8ec7b9ea96c" />
<img width="681" height="332" alt="image" src="https://github.com/user-attachments/assets/c63b1026-fa91-4d80-89ab-8b83aeaaff7a" />
<img width="683" height="274" alt="image" src="https://github.com/user-attachments/assets/9477e626-0cbc-4151-8785-ddc9bfc41fd2" />

## _Sección Home:_
<img width="677" height="484" alt="image" src="https://github.com/user-attachments/assets/9dffc711-8d07-4fdf-bb0b-72e67f658d7a" />
<img width="674" height="507" alt="image" src="https://github.com/user-attachments/assets/f158ada7-5b1b-4933-9355-a373aeff8e8c" />

## _Sección Events:_
<img width="693" height="248" alt="image" src="https://github.com/user-attachments/assets/329f29e5-a365-4ea4-aad6-45f5158b9c88" />
<img width="677" height="510" alt="image" src="https://github.com/user-attachments/assets/6aaf1f7c-459c-4448-86ed-cf988d3d5152" />

## _Sección Mapa:_
<img width="697" height="338" alt="image" src="https://github.com/user-attachments/assets/42a273c1-598e-4495-887e-eb7a79e7caef" />
<img width="684" height="499" alt="image" src="https://github.com/user-attachments/assets/e668e5bc-417f-4e4e-ac87-8a335036712b" />
<img width="683" height="266" alt="image" src="https://github.com/user-attachments/assets/fd3188a2-8caa-4d52-91cd-7a921a570bf7" />

## _Seccion Chats:_
<img width="668" height="499" alt="image" src="https://github.com/user-attachments/assets/a63533c5-d1da-4fd1-b22c-876fbc2b4b24" />
<img width="686" height="270" alt="image" src="https://github.com/user-attachments/assets/9ec06ab6-860a-4aaf-bd81-c26e63acfcc4" />
<img width="687" height="270" alt="image" src="https://github.com/user-attachments/assets/dca7401d-32d6-464a-80f9-73d259146fa9" />

## _Seccion Profile:_
<img width="681" height="497" alt="image" src="https://github.com/user-attachments/assets/a5077dc1-1a3a-4b91-9db9-66d689190aa7" />
<img width="689" height="502" alt="image" src="https://github.com/user-attachments/assets/004789a2-bb2d-4ced-b8f6-43e29e222a01" />
<img width="695" height="266" alt="image" src="https://github.com/user-attachments/assets/12d90284-5ce5-41e6-afe2-fd62d6b2008f" />
<img width="685" height="263" alt="image" src="https://github.com/user-attachments/assets/ee200761-e507-40c5-8717-55353b8ec27f" />

### Diagrama de clases actualizado
_Link: [Diagrama de clases](https://mermaidchart.com/play?

## Hardware y sensores

* GPS: Fue empleado para obtener la posición del usuario en tiempo real y mostrarla en el mapa, esencial para la navegación y registro de recorridos.
* Luminosidad: Fue implementado con el fin de cambiar dinámicamente el estilo del mapa (claro u oscuro) dependiendo de las condiciones de luz del entorno, mejorando la experiencia visual durante el uso diurno o nocturno.

## Mapas y rutas
Para el desarrollo del mapa nos basamos en las diapositivas de la sesión “Mapas con Compose” . A partir de ese material, implementamos la integración de mapas en Android con Google Maps API, configurando la llave API Key y aplicando los principios vistos en clase para la manipulación de marcadores, geolocalización y sensores.

* Mapa: 
<img width="196" height="439" alt="image" src="https://github.com/user-attachments/assets/e6d1633d-f3b6-4e93-948f-aab8cd8f0ce2" />
(Imagen tomada de la clase de mapas)

El mapa fue implementado utilizando Google Maps Compose.

Primero, generamos una API Key en la nube de Google y la almacenamos de forma segura en el archivo local.properties.
La configuración incluyó dependencias para maps-compose y play-services-maps, permitiendo el renderizado del mapa directamente dentro de un Composable.

En la pantalla del mapa, se centró la cámara en Bogotá y se habilitaron los controles de zoom, brújula y gestos de desplazamiento. Además, se integró una barra de búsqueda superpuesta lo que facilita ingresar direcciones de forma textual.

Los marcadores se implementaron con MarkerState, agregando títulos y descripciones personalizadas.



* Rutas: 
<img width="215" height="434" alt="image" src="https://github.com/user-attachments/assets/3852b5db-a4bd-4784-b0ed-92291460542e" />
(Imagen tomada de la clase de mapas)

En el desarrollo de las rutas, se utilizó la API de Google Maps Directions (https://maps.googleapis.com/maps/api/), que permite calcular y visualizar rutas entre diferentes puntos marcados en el mapa.

El proceso consiste en enviar las coordenadas de origen y destino a la API, la cual devuelve la información del recorrido (distancia, tiempo estimado y trazado). Con esta respuesta se dibuja la línea de la ruta directamente sobre el mapa, conectando los marcadores seleccionados por el usuario.

## Firebase: autenticación y sesiones
La autenticación se implementó utilizando Firebase Authentication, aplicada en las dos pantallas principales: login y registro.
A través de Firebase se gestionan tanto la creación de nuevos usuarios como el inicio y cierre de sesión, manteniendo un control seguro del acceso y almacenando las credenciales en la nube. Esto garantiza una experiencia fluida y segura al ingresar a la aplicación y conservar la sesión activa.

### Referencias para hacer los sensores, firebase, imagenes: 
* _Comando de voz: https://www.geeksforgeeks.org/kotlin/speech-to-text-application-in-android-using-jetpack-compose/_
* _CodigoQR: https://cursokotlin.com/zxing-leer-qr-codigos-de-barras-en-kotlin/_
* _GeneradorQR: https://www.youtube.com/watch?v=GdjmMWgEGJ0_
* _ImagenesURL: https://youtu.be/_Hi65hkeAXI?si=h4T9aTimQozkbn0E_
* _Estadisticas: https://youtu.be/_Hi65hkeAXI?si=h4T9aTimQozkbn0E_ , https://www.youtube.com/watch?v=CJk0Jc_Ix7s_
* _SensorContarPaso: (SensorService): https://github.com/EdgarInfantes/FitnessTracker_