# **Plan de Seguridad / Política de Autenticación y Control de Acceso**

## 1. Plan de Seguridad

### **1.1 Objetivo:**
Establecer medidas y procedimientos de seguridad para proteger los datos de los usuarios y prevenir vulnerabilidades, en cumplimiento con la Ley de Protección de Datos Personales nro. 25.326.

### **1.2 Políticas de Seguridad**

- **Cifrado de Datos (HTTPS):**  
  Todo tráfico entre la aplicación y el servidor debe realizarse a través de HTTPS para prevenir ataques de **Man-in-the-Middle (MITM)**. Esto asegura que los datos sensibles, como credenciales de usuario, se transmitan de manera segura.

- **Almacenamiento Seguro de Contraseñas (Hashing):**  
  Las contraseñas se almacenarán en la base de datos utilizando un algoritmo de hash seguro proporcionado por **Django Rest Framework** a través del método `create` de su serializer, lo que dificulta el robo de credenciales incluso si se compromete la base de datos.

- **Política de Contraseñas Fuertes:**  
  Se requerirá una contraseña con un mínimo de 8 caracteres, incluyendo mayúsculas, minúsculas, números y símbolos. Esto previene ataques de **fuerza bruta** y **diccionario**.

- **Protección contra Ataques de Inyección (SQLi/XSS):**  
  Validar y sanear todas las entradas de usuario, especialmente en campos que puedan ser utilizados en consultas SQL o renderizados en el frontend, para evitar vulnerabilidades de **inyección SQL** o **cross-site scripting (XSS)**.

- **Gestión de Sesiones Segura:**  
  Implementar sesiones con tiempos de expiración definidos y regeneración de tokens al autenticarse. Esto previene el **hijacking** de sesiones y reduce la ventana de oportunidad de un atacante.

- **Botón de Arrepentimiento:**  
  En Tienda Full, estamos comprometidos con brindar la mejor experiencia de compra a nuestros clientes. Es por ello que hemos implementado el botón de arrepentimiento en nuestra aplicación. Este mecanismo no solo cumple con la normativa vigente, sino que también: Fortalece la confianza del cliente, al otorgar un plazo para reconsiderar la compra, demostramos transparencia y respeto por las decisiones de nuestros usuarios. Consideramos que un cliente satisfecho es más propenso a realizar futuras compras. Al facilitar el proceso de devolución, evitamos situaciones de insatisfacción que podrían llevar a la pérdida de clientes. Evitamos además, las compras fraudulentas (Generadas por estafas virtuales). Estamos convencidos de que el botón de arrepentimiento es una herramienta valiosa que beneficia tanto a nuestros clientes como a nuestro negocio.

### **1.3 Acceso a Datos Personales y Medidas de Seguridad**

- **Acceso:**  
  Los usuarios podrán acceder a sus datos personales y solicitar su rectificación o eliminación enviando un correo electrónico a nuestra empresa, solicitando la baja de la app.

- **Seguridad:**  
  Se implementará la **Autenticación Multifactor (MFA)** para reforzar la seguridad de los usuarios.  
  - Al iniciar sesión desde un nuevo dispositivo o tras un período de inactividad, se requerirá un código de verificación enviado por correo electrónico o generado por una app de autenticación como **Google Authenticator**.  
  - Esta medida proporciona una capa adicional de seguridad y dificulta los ataques de **fuerza bruta**.

### **1.4 Prevención de Vulnerabilidades y Ataques**

Cada política mencionada está orientada a prevenir vulnerabilidades específicas:

- **HTTPS:** Previene ataques de MITM y protege la confidencialidad e integridad de los datos en tránsito.
- **Hashing de Contraseñas:** Protege contra brechas de datos, ya que incluso si las credenciales son comprometidas, las contraseñas no serán legibles.
- **Contraseñas Fuertes:** Dificulta los intentos de fuerza bruta.
- **Protección SQLi/XSS:** Minimiza el riesgo de inyecciones que comprometan la base de datos o el frontend.

### **1.5 Encargados del Tratamiento de Datos**

En **Tienda Full**, no se contratarán terceros para el tratamiento de los datos personales. Todo el proceso de gestión y protección de datos será llevado a cabo internamente para garantizar la máxima confianza y seguridad a nuestros clientes.

### **1.6 Auditorías y Revisión de Políticas**

El plan de seguridad será revisado periódicamente para adaptarse a nuevas amenazas y cumplir con cambios regulatorios, garantizando así que siempre esté en línea con las normativas vigentes.

---

## 2. Diseño de Autenticación

### **2.1 Elección de Autenticación: JWT vs. Auth0**

**Autenticación con JWT (JSON Web Token):**  
Se ha optado por **JWT** debido a su capacidad para proporcionar autenticación ligera y escalable, especialmente en aplicaciones móviles y distribuidas. Los tokens contienen toda la información necesaria (payload) para verificar la identidad del usuario, eliminando la necesidad de mantener el estado del servidor.

  **Ventajas de JWT:**
  - Escalabilidad en aplicaciones distribuidas (API, microservicios).
  - Almacena el estado en el cliente, lo que reduce la carga en el servidor.
  - Fácil implementación en entornos modernos de desarrollo (compatibilidad con frameworks).

  **Vulnerabilidades prevenidas:**
  - Los **JWT firmados digitalmente** previenen la manipulación de tokens por parte de atacantes.
  - Configurado con un tiempo de expiración adecuado, reduce la exposición al **hijacking** de tokens.

### **2.2 Fundamentación de la Elección**

Se selecciona **JWT** debido a la flexibilidad y control que ofrece en aplicaciones móviles como Tienda Full. La capacidad de integrarlo fácilmente con la **API de Django** y manejar la autenticación del lado del cliente permite mantener el proyecto bajo control interno. 

En el futuro, si se requiere una solución más robusta de gestión de usuarios sin inversión en infraestructura interna, **Auth0** se considerará una alternativa viable, especialmente por su facilidad de integración con **MFA** y otros servicios de autenticación.

---

Este documento será revisado y actualizado periódicamente para garantizar su adecuación a la normativa vigente en cuanto a la protección de datos y la seguridad de la información.

## 3. A continuación detallamos las posibles vulnerabilidades en las políticas de seguridad implementadas en la app de tienda de bicicletas online y cómo solucionarlas:

### **3.1 Cifrado de Datos (HTTPS)
Vulnerabilidad: Aunque el uso de HTTPS protege contra ataques de Man-in-the-Middle (MITM), si no se implementa correctamente (por ejemplo, con certificados caducados o mal configurados), los datos podrían quedar expuestos.

Solución:
Utiliza certificados SSL/TLS válidos emitidos por autoridades de confianza.
Configura el servidor para usar solo versiones seguras de TLS (TLS 1.2 o superior).
Habilita HTTP Strict Transport Security (HSTS) para asegurar que las conexiones sean siempre a través de HTTPS.

Responsable: Barletta Fernando, Cabrera Veronica Soledad

Frecuencia: Implementación inicial, luego cada 3-6 meses

### **3.2. Almacenamiento Seguro de Contraseñas (Hashing)
Vulnerabilidad: El hashing de contraseñas es efectivo, pero si el algoritmo de hashing es débil o no se utilizan sal (salt) y funciones de derivación de clave adecuadas, las contraseñas pueden ser vulnerables a ataques de fuerza bruta o de rainbow tables.

Solución:
Utiliza algoritmos de hashing seguros como bcrypt, Argon2 o PBKDF2, con sal y rondas de hash suficientes.
Implementa una política para actualizar los hashes de las contraseñas si cambian las mejores prácticas (re-hashing).

Responsable: Krenn Federico, Liendo Germán

Frecuencia: Implementación inicial (Configurar hashing seguro en el desarrollo de la aplicación), y luego cada 12 meses.

### **3.3. Política de Contraseñas Fuertes
Vulnerabilidad: La política de contraseñas fuertes puede no ser suficiente si los usuarios reutilizan contraseñas o si las contraseñas aún son vulnerables a ataques offline.

Solución:
Implementa autenticación multifactor (MFA) para agregar una capa adicional de seguridad.
Realiza auditorías periódicas de las contraseñas para detectar aquellas que puedan haber sido comprometidas en otras plataformas.
Limita los intentos de inicio de sesión para prevenir ataques de fuerza bruta.

Responsable: Castillo Fernanda, Blasiche Andrés

Frecuencia: Monitoreo continuo con reportes automáticos diarios de intentos de inicio de sesión sospechosos

### **3.4. Protección contra Ataques de Inyección (SQLi/XSS)
Vulnerabilidad: Si se permite el ingreso de datos no validados, tu app sigue siendo vulnerable a ataques de inyección SQL y cross-site scripting (XSS).

Solución:
SQLi: Utiliza siempre consultas preparadas o el ORM de Django para evitar la inyección SQL.
XSS: Escapa correctamente las entradas de usuario al mostrarlas en el frontend y utiliza cabeceras de seguridad como Content Security Policy (CSP) para prevenir la ejecución de scripts maliciosos.

Responsable: Castillo Fernanda, Krenn Federico

Frecuencia: Cada 6-12 meses o tras cambios significativos en el código.

### **3.5. Gestión de Sesiones Segura
Vulnerabilidad: Las sesiones pueden ser vulnerables a ataques como el hijacking si los tokens no son suficientemente seguros o no se invalidan adecuadamente tras el cierre de sesión.

Solución:
Usa tokens de sesión que sean difíciles de adivinar (como JWT con cifrado y firmas seguras).
Regenera los tokens de sesión después de cada autenticación.
Asegura que las cookies de sesión tengan las flags HttpOnly y Secure, y que las sesiones expiren tras un período de inactividad.

Responsable: Liendo Germán, Beltramone Mateo

Frecuencia: Revisiones de seguridad de tokens y cookies cada 6 meses.

### **3.6. Botón de Arrepentimiento
Vulnerabilidad: Si este mecanismo no está adecuadamente protegido, podría ser objeto de abuso por parte de usuarios malintencionados para realizar devoluciones fraudulentas o repetidas.

Solución:
Limita el uso del botón de arrepentimiento a un período específico y a ciertos criterios claramente definidos.
Implementa un sistema de verificación antes de permitir la cancelación o devolución, como el uso de token de confirmación o validaciones adicionales de identidad.
Lleva un registro detallado de todas las solicitudes de devolución y evalúa patrones sospechosos.
Estas soluciones, combinadas con auditorías regulares de seguridad y prácticas de desarrollo seguras, te ayudarán a minimizar el riesgo de vulnerabilidades en tu aplicación.

Responsable: Barletta Fernando, Gillini Emiliano

Frecuencia: Auditoría de uso del botón de arrepentimiento cada 3-6 meses.

## 4. Video Demostracion Autenticacion y Autorizacion
En el siguiente link se muestra un breve video de nuestra politica de Autenticacion, Autorizacion y Ciberseguridad

https://youtu.be/exmNKSVsaRw
