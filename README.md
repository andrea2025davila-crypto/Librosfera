Librosfera es una plataforma integral diseñada para automatizar la administración de bibliotecas físicas. El sistema centraliza el control del inventario y la interacción entre usuarios mediante un portal de acceso obligatorio, garantizando la seguridad y el orden de la información en cada transacción.

Perfiles de Usuario y Accesos
-  Lector: Tras iniciar sesión, explora el catálogo, reserva ejemplares, gestiona su perfil y recibe notificaciones sobre su historial y plazos de entrega.
-  Bibliotecario: Gestiona la disponibilidad de los libros, procesa las solicitudes de reserva y formaliza el préstamo físico, vinculando cada ejemplar al usuario correspondiente.
-  Administrador: Supervisa la actividad global, gestiona roles y tiene acceso exclusivo a la bitácora de acciones, donde se registran todos los movimientos realizados por los usuarios para un control total.

Proceso de Préstamo y Penalizaciones
El sistema optimiza el flujo de los libros físicos de la siguiente manera:
-  Reserva: El lector aparta el libro desde el sistema y acude a recogerlo.
-  Registro: El bibliotecario marca el libro como prestado y establece una fecha límite de devolución.
-  Sanciones: Si se excede el plazo, o si el ejemplar se daña o se pierde, se asigna automáticamente una multa al perfil del usuario.
-  Devolución: El bibliotecario libera el libro para otros lectores y registra el pago de multas para mantener el historial del usuario al día.


Arquitectura y Metodología de Desarrollo
El proyecto está construido bajo el patrón de diseño Modelo-Vista-Controlador (MVC), utilizando una metodología de Programación Orientada a Objetos (POO) en PHP.
- Modelo: Localizado en la carpeta admin/clases/, donde cada entidad de la base de datos tiene una clase correspondiente (ej. clase_libro.php, clase_prestamo.php). Estas clases encapsulan la lógica de datos y la interacción con la BD.
- Vista: Compuesta por archivos en admin/frm/ (formularios dinámicos) y archivos CSS/JS que renderizan la interfaz para el usuario.
- Controlador: Centralizado en admin/frm/controlador.php, que actúa como intermediario procesando las peticiones del frontend y coordinando las respuestas del modelo.

Stack Tecnológico y Herramientas
- Backend: PHP (Versión 7+ sugerida por el uso de PDO).
- Frontend: HTML5, CSS3 (con estilos personalizados como signin.css) y JavaScript para dinamismo.
- Base de Datos: MySQL/MariaDB. Se observa el uso de PDO (PHP Data Objects) para una conexión segura, lo cual previene ataques de inyección SQL mediante consultas preparadas.

El sistema utiliza Sesiones de PHP (session_start()) para mantener la persistencia del usuario y proteger las rutas. Las contraseñas se manejan con cifrado MD5 (según se observa en la clase de conexión) para comparar credenciales en la tabla Usuario.

Bitácora de Auditoría (Exclusivo Admin)
Es una de las funciones más robustas. Cada vez que se crea, edita o elimina una categoría, libro, persona o devolución, el sistema dispara una función de inserción en la tabla bitacora.
