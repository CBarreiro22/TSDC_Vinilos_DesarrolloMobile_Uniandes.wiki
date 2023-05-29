## Aplicación de buenas prácticas
### Evitar ANRs
Se incluyo el manejo de coroutines, lo cual nos permite tener nuestros servicios de forma asincrónica, logrando no tener bloqueos en nuestra aplicación en la carga de datos por parte de backend o lentitudes que puede tener el mismo. A si mismo como el Manejo de todos los errores de API en un solo lugar de una mejor manera y Crear interfaces para las clases donde sea necesario. Por ejemplo : la función getAlbums de la clase MainRepository es una función de suspensión y, por lo tanto, solo una vez que se completa la llamada de red (que se ejecuta en otro hilo, en este caso, el hilo de Dispatchers.IO) (éxito o error), la corrutina se reanuda emitiendo el valor respectivo que se obtiene de la llamada a la red.

#### Uso de Coroutine - Guardar album
![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/94886747/0e984774-e71c-4aee-907e-d4950cffb43a)

#### Uso de Coroutine - Guardar artista
![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/94886747/24def0e3-d14c-4632-9c35-731729d233ea)

#### Uso de Coroutine - Guardar premio
![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/94886747/7adb396e-4b9c-4e94-bf12-db3caad57a19)

#### Uso de AsyncTask - Obtener y recorrer album
![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/94886747/278ca37d-f24a-421a-8813-6eba69a14431)

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/94886747/8c259abc-ea32-47c4-957c-206007ab3ec2)

#### Uso de AsyncTask - Obtener y recorrer artistas
![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/94886747/fc190f42-d74d-46d4-8b59-7e76e7e35dbb)

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/94886747/e7c03440-bcb0-4614-b824-f6bcff9b5778)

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

### Descarga documento Plan de pruebas

[Plan_pruebas_final](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/files/11585373/Plan_pruebas_final.pdf)

[Pruebas Exploratorias](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/files/11587614/Pruebas.Exploratorias.tar.gz)



# Pruebas de reconocimiento con Monkey
* Prueba realizada con 500 iteraciones

<code>adb shell monkey -p com.andes.vinilos -v 500</code>


https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/eef5ca7a-cac3-4df9-915b-95037155b19f



* Prueba realizada con 800 iteraciones

<code>adb shell monkey -p com.andes.vinilos -v 800</code>

https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/87f55895-cd98-4575-a805-3bd9509912cb

* Prueba realizada con 1500 iteraciones

<code>adb shell monkey -p com.andes.vinilos -v 1500</code>

https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/dfbcc1dd-0884-4c5e-bfb3-8a7ab0fa19fe

* Prueba realizada con 2000 iteraciones

<code>adb shell monkey -p com.andes.vinilos -v 2000</code>

https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/b0f6dea5-45e6-4b9d-91c7-96c30d0ea935



* Prueba realizada con 3000 iteraciones

<code>adb shell monkey -p com.andes.vinilos -v 3000</code>

https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/593e0890-6193-4ee3-ae1f-a3733c567ce6


* Prueba realizada con 5000 iteraciones

<code>adb shell monkey -p com.andes.vinilos -v 5000</code>

https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/e35d21ca-6d6c-4b69-93ad-f65be78f2109




