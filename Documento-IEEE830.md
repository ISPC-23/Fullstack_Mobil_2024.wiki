# Especificación de requisitos de software

Proyecto: Sitio de E-commerce para bicicletería "Tienda Full"

2024

***

## Ficha del documento

|  Fecha  | Revisión | Autor | Verificado dep. Calidad |
|---------|----------|-------|-------------------------| 
| 16/04/24 |  1.0.0   | Barletta, Blasiche, Cabrera, Caminos, Castillo, Krenn, Liendo, Gillini | ✔️ | 

## 1. Introducción

Este documento es una Especificación de Requisitos de Software (ERS) para el Sistema de información para la gestión de stock y ventas de un ecommerce (TIenda Full). Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998.

### 1.1 Propósito

El presente documento tiene como propósito definir las especificaciones funcionales para el desarrollo de un sistema web e-commerce que permitirá al administrador tener conocimiento de cuales son los pedidos, acceder al historial de ventas, dar de alta productos, editarlos o borrarlos. A su vez permitirá al usuario registrarse en el sitio, navegar por un catálogo, seleccionar productos para realizar el pedido y elegir la forma de pago.

### 1.2 Alcance

**Inclusiones en el Alcance**:

1. **Gestión de Stock**:
   - El sistema permitirá a los administradores agregar nuevos productos al catálogo.
   - Los administradores podrán editar la información de productos existentes, como nombre, descripción, precio y cantidad en stock.
   - Se proporcionará una interfaz para eliminar productos del catálogo si es necesario.

2. **Gestión de compras**:
   - El sistema registrará y mostrará un historial de compras para el usuario, incluyendo detalles de productos vendidos y fechas de transacción.

3. **Gestión de Pedidos**:
   - Los usuarios podrán navegar por el catálogo de productos y agregar productos a su carrito de compras.
   - Los usuarios podrán realizar pedidos seleccionando productos del carrito y proporcionando información de envío.
   - Se implementará un sistema de seguimiento de pedidos para que los usuarios puedan rastrear el estado de sus compras.

4. **Gestión de Usuarios**:
   - Los usuarios podrán registrarse en el sitio proporcionando información básica.
   - Se permitirá a los usuarios iniciar sesión en sus cuentas.
   - La plataforma mantendrá perfiles de usuario para personalizar la experiencia de compra.

**Exclusiones del Alcance**:

1. **Funcionalidades no relacionadas con E-commerce**:
   - El proyecto no incluirá funcionalidades que no estén directamente relacionadas con la gestión de stock, ventas y pedidos de la bicicletería "Tienda Full". Esto incluye características como foros de discusión o funciones de redes sociales que no estén relacionadas con la tienda.

2. **Integración de terceros**:
   - La integración de sistemas externos o pasarelas de pago de terceros no está incluida en esta fase del proyecto.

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
      <td>Caminos Diego</td>
      <td>Desarrollador</td>
      <td>Estudiante</td>
      <td>Diseño y programación</td>
      <td>diegocaminos2008@gmail.com</td>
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

Este documento se divide en varias secciones para proporcionar una comprensión completa de la Especificación de Requisitos de Software (ERS) para el proyecto del "Sitio de E-commerce para bicicletería 'Tienda Full'". A continuación, se presenta un resumen breve de las secciones principales:

- **Sección 1: Introducción**: Esta sección proporciona una visión general del proyecto y su propósito. También se establecen las bases y la estructura del documento en conformidad con el estándar IEEE 830.

- **Sección 2: Descripción General del Sistema**: En esta sección, se detallan aspectos como la perspectiva del producto, las características de los usuarios, restricciones, supuestos y dependencias que afectan al desarrollo. Aunque no se profundiza en excesivos detalles técnicos, se brinda una visión completa del entorno del proyecto.

- **Sección 3: Requisitos Específicos**: Aquí se definen los requisitos específicos que el sistema debe satisfacer. Esto incluye detalles de historias de usuarios (US) y requisitos específicos para diferentes fases o iteraciones del proyecto.

## 2. Descripción general

### 2.1 Perspectiva del producto

El sistema "Tienda Full" será un producto diseñado para operar en entornos web, lo que garantizará su acceso y utilización de manera rápida y eficaz a través de navegadores web convencionales. Esto permite a los administradores y usuarios acceder a las funcionalidades del sistema desde cualquier lugar con conexión a Internet, sin necesidad de instalar software adicional en sus dispositivos.

### 2.2 Características de los usuarios

|  Tipo de usuario  | Formación | Actividades | 
|-------------------|-----------|-------------| 
| Administrador     | Manejo de herramientas informáticas | Administración del sistema, CRUD de productos |
| Cliente           | MUso de entornos web | Visualización del catálogo, elección de productos, comprar de los mismos, revisar compras, etc. |

### 2.3 Restricciones

- Lenguajes y tecnologías en uso: Angular, Bootstrap, TypeScript, Python, Django y MySQL.

- El sistema se diseñará según el modelo cliente/servidor.

- Optimizado para funcionar en navegadores web modernos como Google Chrome, Mozilla Firefox, Safari y Microsoft Edge. La compatibilidad con versiones antiguas de estos navegadores puede estar limitada.

-  La utilización efectiva del sistema requiere una conexión a Internet estable. La falta de conexión puede afectar la capacidad de los usuarios para acceder y utilizar las funcionalidades del sistema.

## 3. Requisitos específicos

### 3.1 Product Backlog

[Acceso al product backlog + historias de usuario](
https://docs.google.com/spreadsheets/d/1hYe_4MCet5VZSsePLaZaCriaig4JzFWn/edit?usp=sharing&ouid=101591137978457647779&rtpof=true&sd=true
)

### 3.2 Sprints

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
      <td>Cierre semana 28/4</td>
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
      <td><a href="https://docs.google.com/spreadsheets/d/1F94oPeTyEoYGrL-SKh3XlzLIwx738sZD/edit?usp=sharing&ouid=101591137978457647779&rtpof=true&sd=true" target="_blank">Acceso al sprint backlog</a></td>
    </tr>
    <tr>
      <td>Responsabilidades </td>
      <td>-</td>
    </tr>
    <tr>
      <td>Calendario</td>
      <td>Cierre semana 13/5</td>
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
      <td><a href="https://docs.google.com/spreadsheets/d/1aK4WVwiQlGjV2cPHMDdrkwTy5AwSZGXX/edit?usp=sharing&ouid=101591137978457647779&rtpof=true&sd=true" target="_blank">Acceso al sprint backlog</a></td>
    </tr>
    <tr>
      <td>Responsabilidades </td>
      <td>-</td>
    </tr>
    <tr>
      <td>Calendario</td>
      <td>Cierre semana 3/6</td>
    </tr>
    <tr>
      <td>Inconvenientes: </td>
      <td>-</td>
    </tr>
  </tbody>
<table>