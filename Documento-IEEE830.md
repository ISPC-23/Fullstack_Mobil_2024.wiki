# Especificación de requisitos de software

Proyecto: Aplicación mobile de E-commerce para bicicletería "Tienda Full"

2024

***

## Ficha del documento

|  Fecha  | Revisión | Autor | Verificado dep. Calidad |
|---------|----------|-------|-------------------------| 
| 27/08/24 |  1.0.0   | Barletta, Blasiche, Beltramone, Cabrera, Castillo, Krenn, Liendo, Gillini | ✔️ | 

## 1. Introducción

Este documento es una Especificación de Requisitos de Software (ERS) para el Sistema de información para la app mobile de un ecommerce de bicicletas (Tienda Full). Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998.

### 1.1 Propósito

El presente documento tiene como propósito definir las especificaciones funcionales para el desarrollo de un sistema web e-commerce que permitirá al usuario registrarse en el sitio, navegar por un catálogo, seleccionar productos para realizar el pedido.

### 1.2 Alcance

**Inclusiones en el Alcance**:

1. **Gestión de Pedidos**:
   - Los usuarios podrán navegar por el catálogo de productos y agregar productos a su carrito de compras.
   - Los usuarios podrán generar pedidos seleccionando productos del carrito.
   - Una vez seleccionados todos los artículos, el usuario podrá generar la compra

2. **Gestión de Usuarios**:
   - Los usuarios podrán registrarse en el sitio proporcionando información básica.
   - Se permitirá a los usuarios iniciar sesión en sus cuentas.

**Exclusiones del Alcance**:

1. **Funcionalidades no relacionadas con E-commerce**:
   - El proyecto no incluirá funcionalidades que no estén directamente relacionadas con la gestión de stock, ventas y pedidos de la bicicletería "Tienda Full". Esto incluye características como foros de discusión o funciones de redes sociales que no estén relacionadas con la tienda.

2. **Integración de terceros**:
   - La integración de sistemas externos o pasarelas de pago de terceros no está incluida en esta fase del proyecto.

3. **Gestión de stock**
   - La app será un catálogo vía app para que el usuario pueda realizar compra, no se incluye un módulo para administrar. 
   - Esta gestión se realizará desde otra aplicación web (desarrollada el cuatrimestre pasado) donde el admin podrá a través de un panel hacer el ABM

### 1.3 Personal involucrado

<table>
  <thead>
    <tr>
      <th>Nombre</th>
      <th>Rol</th>
      <th>Categoría profesional</th>
      <th>Responsabilidad</th>
      <th>Información de contacto</th>
    <tr>
  </thead>
  <tbody>
    <tr>
      <td>Barletta Fernando</td>
      <td>Desarrollador</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>ferbarletta@gmail.com</td>
    </tr>
<tr>
      <td>Beltramone Mateo</td>
      <td>Desarrollador</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>mateobeltramone2000@gmail.com</td>
    </tr>
    <tr>
      <td>Blasiche Andrés</td>
      <td>Desarrollador</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>andresblasiche@gmail.com</td>
    </tr>
    <tr>
      <td>Cabrera Veronica Soledad</td>
      <td>Desarrolladora</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>verosolc.30@gmail.com</td>
    </tr>
    <tr>
      <td>Castillo Fernanda</td>
      <td>Desarrolladora</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>fernandaaracelicastillo@gmail.com</td>
    </tr>
    <tr>
      <td>Krenn Federico</td>
      <td>Desarrollador / Scrum Master</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>fedekrenn@gmail.com</td>
    </tr>
    <tr>
      <td>Liendo Germán</td>
      <td>Desarrollador</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>g3rm6n@gmail.com</td>
    </tr>
    <tr>
      <td>Gillini Emiliano</td>
      <td>Desarrollador</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>emigillini@hotmail.com</td>
    </tr>
  </tbody>
<table>

### 1.4 Definiciones, acrónimos y abreviaturas

<table>
  <thead>
    <tr>
      <th>Nombre</th>
      <th>Descripción</th>
    <tr>
  </thead>
  <tbody>
    <tr>
      <td>Cliente</td>
      <td>Persona que utilizará el sistema para compras</td>
    </tr>
    <tr>
      <td>Administrador</td>
      <td>Persona que utilizará el sistema para gestionar altas, bajas y edición de productos</td>
    </tr>
    <tr>
      <td>ERS</td>
      <td>Especificación de Requisitos de Software</td>
    </tr>
    <tr>
      <td>RF</td>
      <td>Requerimiento Funcional</td>
    </tr>
    <tr>
      <td>RNF</td>
      <td>Requerimiento No Funcional</td>
    </tr>
    <tr>
      <td>Artículos</td>
      <td>Productos que se venden</td>
    </tr>
    <tr>
      <td>FTP</td>
      <td>Protocolo de Transferencia de Archivos</td>
    </tr>
  </tbody>
<table>

### 1.5 Referencias

|  Título del documento  | Referencia | 
|------------------------|------------| 
| Standard IEEE 830 - 1998 |  IEEE    | 

### 1.6 Resumen

Este documento se divide en varias secciones para proporcionar una comprensión completa de la Especificación de Requisitos de Software (ERS) para el proyecto del "Aplicación móvil 'Tienda Full'". A continuación, se presenta un resumen breve de las secciones principales:

- **Sección 1: Introducción**: Esta sección proporciona una visión general del proyecto y su propósito. También se establecen las bases y la estructura del documento en conformidad con el estándar IEEE 830.

- **Sección 2: Descripción General del Sistema**: En esta sección, se detallan aspectos como la perspectiva del producto, las características de los usuarios, restricciones, supuestos y dependencias que afectan al desarrollo. Aunque no se profundiza en excesivos detalles técnicos, se brinda una visión completa del entorno del proyecto.

- **Sección 3: Requisitos Específicos**: Aquí se definen los requisitos específicos que el sistema debe satisfacer. Esto incluye detalles de historias de usuarios (US) y requisitos específicos para diferentes fases o iteraciones del proyecto.

## 2. Descripción general

### 2.1 Perspectiva del producto

El sistema "Tienda Full" será un producto diseñado para operar entorno nativo/mobile, lo que garantizará su acceso y utilización de manera rápida y eficaz a través de una apk nativa para equipos que usen el SO Android en versiones 5.0 o superiores.

### 2.2 Características de los usuarios

|  Tipo de usuario  | Formación | Actividades | 
|-------------------|-----------|-------------| 
| Cliente           | Uso de apps | Visualización del catálogo, elección de productos, comprar de los mismos, etc. |

### 2.3 Restricciones

- **Lenguajes y tecnologías**:
  - Java
  - XML
  - Android Studio.

- **Versión de software**:
  - Optimizado para funcionar en dispositivos móviles que instalen la APK y cuenten con el sistema operativo **Android** en su versión 5.0 o superior.
  - La compatibilidad con versiones antiguas puede estar limitada.

- **Seguridad de la Información**:
  - La aplicación cumple con las mejores prácticas de seguridad para proteger los datos personales y de pago de los usuarios.
  - Implementa protocolos de encriptación para el almacenamiento y transmisión de datos sensibles.
  - Autenticación segura: Los usuarios podrán acceder a sus cuentas mediante credenciales seguras, como contraseñas fuertes y, opcionalmente, autenticación de dos factores (2FA).

- **Cumplimiento Legal**:
  - La aplicación cumple con las normativas locales de protección de datos, como la Ley de Protección de Datos Personales en Argentina.

- **Rendimiento**:
  - La aplicación puede manejar hasta 1000 usuarios concurrentes sin degradación del rendimiento.
  - Tiempo de carga de las páginas del catálogo y carrito de compras no superior a 3 segundos en una conexión promedio.

## 3. Requisitos específicos

### 3.1 Requisitos Funcionales

1. **Registro de Usuario**:
   - El sistema permitirá a los nuevos usuarios registrarse proporcionando información básica como nombre, correo electrónico y contraseña.
   - El sistema enviará un correo electrónico de confirmación al usuario después de completar el registro.

2. **Inicio de Sesión**:
   - Los usuarios registrados podrán iniciar sesión en la aplicación utilizando su correo electrónico y contraseña.
   - El sistema ofrecerá una opción para recuperar contraseñas en caso de que los usuarios las olviden.

3. **Navegación por el Catálogo**:
   - Los usuarios podrán navegar por el catálogo de productos, que incluirá bicicletas y accesorios.
   - El catálogo deberá incluir filtros para buscar productos por categoría, precio y popularidad.

4. **Visualización de Detalles del Producto**:
   - Al seleccionar un producto, los usuarios podrán ver detalles completos, incluyendo fotos, descripciones, precios y especificaciones.

5. **Gestión del Carrito de Compras**:
   - Los usuarios podrán agregar productos al carrito de compras y ver el total acumulado de su carrito.
   - Los usuarios podrán eliminar productos de su carrito antes de finalizar la compra.

6. **Generación de Pedidos**:
   - Los usuarios podrán finalizar la compra generando un pedido a partir de los productos en su carrito.
   - El sistema proporcionará una confirmación del pedido, incluyendo un número de seguimiento y un resumen de la compra.

7. **Gestión de Pedidos**:
   - Los usuarios podrán ver un historial de pedidos realizados y el estado actual de cada uno (por ejemplo, pendiente, enviado, entregado).
   - Los usuarios recibirán notificaciones sobre el estado de sus pedidos a través de la aplicación y por correo electrónico.

8. **Seguridad**:
   - El sistema implementará autenticación de dos factores (2FA) para aumentar la seguridad en el inicio de sesión de los usuarios.
   - Todos los datos sensibles se transmitirán de forma segura utilizando HTTPS.

9. **Interfaz de Usuario**:
   - La aplicación deberá ofrecer una interfaz intuitiva que facilite la navegación y la compra de productos.
   - El diseño debe ser responsivo, adaptándose a diferentes tamaños de pantalla y resoluciones.

10. **Soporte Multilenguaje**:
    - El sistema ofrecerá soporte para múltiples idiomas (por ejemplo, español e inglés), permitiendo a los usuarios elegir su idioma preferido al registrarse.

### 3.2 Requisitos No Funcionales

1. **Rendimiento**:
   - **Capacidad de respuesta**: El sistema debe responder a cualquier interacción del usuario en menos de 2 segundos.
   - **Escalabilidad**: El sistema debe ser capaz de escalar horizontalmente para soportar incrementos en la carga de usuarios.

2. **Seguridad**:
   - **Autenticación**: Los usuarios deberán autenticarse mediante un sistema seguro y eficiente, con soporte para recuperación de contraseñas.
   - **Autorización**: Solo los usuarios autenticados podrán realizar compras.
   - **Protección contra ataques**: El sistema debe ser resistente a ataques comunes como inyecciones SQL, XSS (Cross-Site Scripting), y CSRF (Cross-Site Request Forgery).

3. **Usabilidad**:
   - **Interfaz intuitiva**: La interfaz de usuario debe ser intuitiva y fácil de usar, con un diseño adaptado a dispositivos móviles.
   - **Accesibilidad**: La aplicación debe cumplir con las pautas de accesibilidad para garantizar su uso por personas con discapacidades.

4. **Compatibilidad**:
   - **Sistemas Operativos**: La aplicación es compatible con Android versión 5.0 y superiores.

5. **Mantenimiento**:
   - **Documentación**: El código del sistema debe estar bien documentado para facilitar el mantenimiento y futuras actualizaciones.
   - **Modularidad**: El diseño del sistema debe permitir la adición de nuevas funcionalidades con un mínimo impacto en el código existente.

### 3.3 Product Backlog

[Acceso al product backlog + historias de usuario](
https://docs.google.com/spreadsheets/d/1eZyrNyid9IYC4XNdslFosN1I9vQATA-b/edit?usp=sharing&ouid=101591137978457647779&rtpof=true&sd=true
)

### 3.4 Sprints

<table>
  <tbody>
    <tr>
      <td>N° de sprint</td>
      <td>0</td>
    </tr>
    <tr>
      <td>Sprint Backlog</td>
      <td>N/A</td>
    </tr>
    <tr>
      <td>Responsabilidades </td>
      <td>-</td>
    </tr>
    <tr>
      <td>Calendario</td>
      <td>Cierre semana 29/8</td>
    </tr>
    <tr>
      <td>Inconvenientes: </td>
      <td>-</td>
    </tr>
  </tbody>
<table>

<table>
  <tbody>
    <tr>
      <td>N° de sprint</td>
      <td>1</td>
    </tr>
    <tr>
      <td>Sprint Backlog</td>
      <td><a href="https://docs.google.com/spreadsheets/d/14bRMG2Ettj0OMCbdOU2EpTfc3blpsShU/edit?usp=sharing&ouid=101591137978457647779&rtpof=true&sd=true" target="_blank">Acceso al sprint backlog</a></td>
    </tr>
    <tr>
      <td>Responsabilidades </td>
      <td>-</td>
    </tr>
    <tr>
      <td>Calendario</td>
      <td>Cierre semana 18/09</td>
    </tr>
    <tr>
      <td>Inconvenientes: </td>
      <td>-</td>
    </tr>
  </tbody>
<table>

<table>
  <tbody>
    <tr>
      <td>N° de sprint</td>
      <td>2</td>
    </tr>
    <tr>
      <td>Sprint Backlog</td>
      <td><a href="https://docs.google.com/spreadsheets/d/1HL2zmvWxrFWz5F3-oNMM-JK1yyR_lcYs/edit?usp=sharing&ouid=101591137978457647779&rtpof=true&sd=true" target="_blank">Acceso al sprint backlog</a></td>
    </tr>
    <tr>
      <td>Responsabilidades </td>
      <td>-</td>
    </tr>
    <tr>
      <td>Calendario</td>
      <td>Cierre semana 23/10</td>
    </tr>
    <tr>
      <td>Inconvenientes: </td>
      <td>-</td>
    </tr>
  </tbody>
<table>

***

# Uso de la aplicación

## Video con la navegabilidad

![navegabilidad](https://github.com/user-attachments/assets/a015d503-896d-4abe-bda9-24800407577b)

## Screens de activities

<img src="https://github.com/user-attachments/assets/75e15b88-0d10-4d77-bcda-8243eeb60a74" alt="Productos" width="200"/>

<img src="https://github.com/user-attachments/assets/6c40253b-9cc5-498a-ab7e-5d2dc934c1bd" alt="Detalle_Producto" width="200"/>

<img src="https://github.com/user-attachments/assets/efd5cc19-9f99-401c-a6a6-421d4ecee653" alt="Login" width="200"/>

<img src="https://github.com/user-attachments/assets/835db773-dd41-4414-88e0-3916270ae50d" alt="Registrate" width="200"/>

<img src="https://github.com/user-attachments/assets/87677745-a2cf-4cf7-8ae6-989d296eb728" alt="Contacto" width="200"/>
