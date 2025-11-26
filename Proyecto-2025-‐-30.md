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



### Diagrama de clases actualizado
_Link:https://www.mermaidchart.com/app/projects/799e8d26-c86a-4c9d-8069-bc1acedcd7b8/diagrams/55a43464-9ed4-468e-a2a5-ef867ee6125c/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiNTVhNDM0NjQtOWVkNC00NjhlLWEyYTUtZWY4NjdlZTYxMjVjIiwiYWNjZXNzIjoiRWRpdCIsImlhdCI6MTc2MTExMDU5Mn0.67DSgcyhxy7eGZNYGervOt8jcUENx-UKGrQUvqhAkWU_

<img width="1140" height="716" alt="image" src="https://github.com/user-attachments/assets/ac919d63-9eba-487e-af1b-4a6282ccbbcd" />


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