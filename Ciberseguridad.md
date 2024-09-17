# Plan de Seguridad / Justificación JWT

1. Políticas de Autenticación y Control de Acceso
Política: Implementación de Autenticación JWT con Autenticación Multifactor (MFA)
Descripción: Utilizar JSON Web Tokens (JWT) para la autenticación de usuarios junto con MFA. Los JWT permiten una autenticación sin estado, ideal para aplicaciones móviles. El usuario recibe un token firmado por el servidor al iniciar sesión correctamente, que se usa para autenticar futuras solicitudes. Adicionalmente, MFA se implementa para agregar una capa de seguridad, como un código enviado al correo electrónico o un autenticador móvil.
Vulnerabilidades Previstas:
Phishing: Los tokens JWT son difíciles de falsificar gracias a su firma criptográfica. Combinado con MFA, incluso si se compromete la contraseña, un atacante necesitaría el segundo factor para acceder.
Acceso no autorizado: La vida útil corta de los JWT y la necesidad de MFA reducen significativamente el riesgo de que un atacante use un token robado.
Justificación de JWT: Los JWT son livianos y no requieren almacenamiento de estado en el servidor, lo que mejora el rendimiento y la escalabilidad en aplicaciones móviles. Además, los JWT permiten incorporar información adicional (claims), como roles y permisos, facilitando el control de acceso.
Política: Requisitos Estrictos para Contraseñas.
Descripción: Asegurar que los usuarios creen contraseñas complejas y únicas, con un mínimo de 12 caracteres que incluyan letras, números y símbolos. Las contraseñas se almacenarán en el servidor utilizando hashing seguro (e.g., bcrypt).
Vulnerabilidades Previstas:
Ataques de fuerza bruta: Contraseñas complejas reducen la posibilidad de que los atacantes las adivinen.
Reutilización de contraseñas: Se recomienda el uso de administradores de contraseñas y se educa a los usuarios para no reutilizar contraseñas.

2. Políticas de Seguridad en la Comunicación
Política: Uso Obligatorio de HTTPS
Descripción: Toda la comunicación entre la aplicación y el servidor debe ser a través de HTTPS con TLS 1.2 o superior para cifrar los datos en tránsito.
Vulnerabilidades Previstas:
Intercepción de datos: HTTPS previene ataques de tipo "man-in-the-middle".
Falsificación de identidad del servidor: Los certificados TLS aseguran que los usuarios se conecten al servidor legítimo.
Política: Validación y Sanitización de Entradas
Descripción: Validar y limpiar todas las entradas de usuario tanto en el lado del cliente como del servidor para prevenir inyecciones SQL, XSS y otros ataques.
Vulnerabilidades Previstas:
Inyección SQL y XSS: Las entradas validadas y saneadas reducen el riesgo de inyección de código malicioso.
Errores en la manipulación de datos: Prevenir errores y comportamiento inesperado al procesar datos no válidos.

3. Políticas de Manejo de Sesiones
Política: Gestión Segura de Sesiones con JWT.
Descripción: JWT se utiliza para manejar las sesiones de usuario, con una duración corta del token de acceso (e.g., 15 minutos) y un token de actualización (refresh token) para renovar la sesión. El token se revoca en el servidor al cerrar sesión o cuando se detecta actividad sospechosa.
Vulnerabilidades Previstas:
Secuestro de sesión: La corta vida útil de los JWT y la implementación de MFA mitigan el riesgo de secuestro de sesiones.
Persistencia indebida de datos sensibles: El token se almacena de forma segura en almacenamiento móvil (e.g., Secure Storage en iOS, EncryptedSharedPreferences en Android).

4. Políticas sobre Manejo y Almacenamiento de Datos
Política: Cifrado de Datos Sensibles
Descripción: Cifrar toda la información sensible almacenada en el dispositivo y en el servidor, utilizando AES-256. Los JWT también deben estar cifrados cuando se almacenan en el dispositivo.
Vulnerabilidades Previstas:
Filtraciones de datos: Protege la información sensible en caso de brechas.
Exposición accidental: Asegura la protección de los datos durante la transferencia y el almacenamiento.
Política: Política de Privacidad Clara.
Descripción: Informar a los usuarios sobre la recolección y uso de sus datos, en cumplimiento con regulaciones como GDPR.
Vulnerabilidades Previstas:
Incumplimiento normativo: Garantiza el cumplimiento legal y fomenta la confianza del usuario.

5. Políticas sobre Respuesta a Incidentes
Política: Planificación y Ejecución de Respuesta a Incidentes
Descripción: Establecer un plan de respuesta a incidentes que incluya la detección, contención, erradicación, recuperación, y comunicación a los usuarios afectados.
Vulnerabilidades Previstas:
Demora en la respuesta: Una respuesta rápida mitiga daños y permite la recuperación eficiente.
Falta de comunicación: Notificar rápidamente a los usuarios afectados mantiene la confianza en la plataforma.
