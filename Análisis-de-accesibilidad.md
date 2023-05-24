En esta sección se va a detallar el análisis de accesibilidad en la aplicación.

Para realizar el análisis de accesibilidad utilizamos la aplicación descargada en google Store Accesibility Scanner

<div align="center">

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/2ce3062c-e82f-4396-915b-eff4d4c51b0b)

</div>

Para poder utilizar esta opción se procedió a ir accebility y habilitar dicha funcionalidad

<div align="center">

![Accesibility](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/7a7bae63-c9d6-4951-908e-65d327dec918)

</div>


Ahora implementando Accesibilidad en lo que se tiene:

Al validar en la sección de lista de Álbumes evidenciamos las siguientes indicaciones de accesibilidad

<div align="center">

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/d84aff7d-b548-4b7b-86e6-30775fae745a)

</div>

<hr>

Al revisar el tirulo de álbum se tiene:

<div align="center">

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/0378360d-579c-4040-8562-6b06acefa2f5)

</div>

Donde nos indica:
* **Text contrast:** Solicita actualizar el constraste radio de 3.74:1 a 4.50:1
* **Item Description** MUltiples item tienen la misma descripción

### Soluciuon
Para solucionarlo se procedio a cambiar los colores de contraste logrando un contraste de 6.58
![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/cc120850-2a23-478a-9adc-302d22d3d07a)

Para el segundo punto de item description se procedió a cambiar el label, esto con el motivo de que el string utilizado en ese label estaba siendo utilizado en los iconos de abajo. El cambio quedo de la siguiente forma:

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/93d38683-50bd-4628-890a-b375771309ae)

<hr>

Ahora, analizando en la parte inferior donde se encuentran los iconos, nos encontramos que hay problemas de accesibilidad por contraste, como se muestra a continuación:

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/d5bee6eb-d2e8-48fa-a8d6-8bc0059c2539)

### Solución

Para solucionar se procedió a dejar los colores de la siguiente forma, donde al realizarlo nuevamente por la aplicación ya no marca la advertencia

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/cbe65265-62e4-4120-97d1-d9e18878d012)

<hr>

Ahora mirando el boton se tiene:

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/a5c3f3f6-6517-48bb-8a42-1cdce3801e90)

### Solución

Para proceder a solucionar esto, se procedió a cambiar el color del botón con tal de cumplir con el contraste

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/0da6dceb-c035-4f12-8463-517d61f46b4b)

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/be87c8ce-9709-4675-b057-604f9615699e)

