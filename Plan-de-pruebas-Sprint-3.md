## Aplicación de buenas prácticas
### Evitar ANRs
Se incluyo el manejo de coroutines, lo cual nos permite tener nuestros servicios de forma asincrónica, logrando no tener bloqueos en nuestra aplicación en la carga de datos por parte de backend o lentitudes que puede tener el mismo. A si mismo como el Manejo de todos los errores de API en un solo lugar de una mejor manera y Crear interfaces para las clases donde sea necesario. Por ejemplo : la función getAlbums de la clase MainRepository es una función de suspensión y, por lo tanto, solo una vez que se completa la llamada de red (que se ejecuta en otro hilo, en este caso, el hilo de Dispatchers.IO) (éxito o error), la corrutina se reanuda emitiendo el valor respectivo que se obtiene de la llamada a la red.

### Accesibilidad
Para las buenas prácticas de accesibilidad, dado el reporte recibido por Accessibility Scanner, se realizaron ajustes sobre el contraste de colores, que se tenían sobre algunos elementos como la barra superior, el texto del input de búsqueda y de label descriptivo que aparecían en las tarjetas de los listados lo cual no se leía de forma rápida por el balance de blancos que se tiene. De igual forma se asignaron textos alternativos en todas las imágenes de la aplicación, textos de entrada y labels de navegación para permitir que, a través de la lectura de texto a voz, se pueda realizar la navegación.

### Memoria
Para el consumo de memoria se eliminaron variables innecesarias, asignaciones en ciclos y evitar llamados a librerías, archivos que no se estaban utilizando a lo largo del ciclo de vida de la clase. De igual forma se implementó el uso de cache sobre las listas de álbumes, para evitar los llamados repetitivos al servicio de backend.

<hr>

Dentro del documento de plan de pruebas encontraras:

* Plan de de pruebas que se realizo
* Microoptimizaciones que se realizaron en el código
* el perfilamiento que se realizo en la aplicación
* Analisis de accesibikidad
* Reporte del firebase
