Para este spŕint sew mejoro diferentes warning que se presentaron en el codigo

1. Missing content description atribute on image

![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/f5f82873-ec30-4c68-bf6f-25408194ada3)

Para solucionar este warning se agregó en cada uno de los warning el label que indica la descripción <code>android:contentDescription="Cover image"</code>

2. Unused import
![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/4482e77c-11d9-4678-9248-f55ccf5d1744)

Para solucionar esto reportado se procedió a eliminar todas las importaciones que no han sido utilizadas

3. Button should be borderless
![image](https://github.com/CBarreiro22/TSDC_Vinilos_DesarrolloMobile_Uniandes/assets/111206402/dc0c8582-ecd1-4aaf-bf5b-f52911ad0d68)


Esto fue solucionado agregando <code> style="?android:attr/buttonBarButtonStyle"</code> a cada uno de los botones