**DOCUMENTACIÓN DE TEST DE ACCESIBILIDAD**

**Alcance del test**

El test se realizo desde un celular, conectado a modo desarrollador. La aplicación utilizada para este test fue la aplicación de andorid que se descargo desde Play Store (Prueba de Accesibilidad).
Se realizo la prueba en las pantallas de:
    * Inicio de sesión
    * Nuestros productos
    * Detalle del producto
    * Items del Menú
    * Contacto
    * Carrito de compras
    * Cierre de sesión

**Criterios de Accesibilidad**

De acuerdo a la WCAG 2.1 nuestra app cumple con los siguientes estandares:
    * Perceptible: El contenido puede percibirse claramente
    * Comprensible: El contenido es legible y claro para todas las personas
    * Operable: Los usuarios pueden operar el contenido por teclado o por voz, ya que el contenido es claro. 

**Resultados**

En la primera prueba realizada nos arrojo 97 sugerencias a mejorar, siguiendo dichas sugerencias borramos themes dark para que se solucionara el contraste de los colores de la aplicación, cambiamos toolbar y algunos botones.
Volvimos a tirar la prueba, obteniendo como resultado, esta vez, 61 sugerencias. La mayoría de ellas tienen que ver con contraste en el color de fondo y de primer plano del texto de este elemento.
Otras con modificar los LayoutParams para permitir que el texto se amplíe. También, comprobar que la etiqueta de accesibilidad de este elemento incluya su texto de forma visible.
Para este sprint no llegamos a corregir todas las sugerencias brindadas pero consideramos que nuestra aplicación cumple con los criterios estándar. 

ADJUNTO LINK CON REPORTES Y CAPTURAS DE PANTALLA DE LA ÚLTIMA PRUEBA REALIZADA

https://drive.google.com/drive/folders/12xsgZWLmScLrbnRJd_4m_ms3ho48yBqD?usp=drive_link
